# Multi-Source LLM Agent on Google Cloud

## Project Overview

Build an internal LLM-powered agent that can answer questions across our codebase (GitHub), documentation (Notion), and internal documents (Google Docs & Sheets). The agent uses Google Cloud's native Vertex AI Agent Builder, grounded on a unified data store, with Gemini Flash as the underlying model.

### Key Decisions

| Decision | Choice |
|----------|--------|
| LLM Model | Gemini Flash (upgradeable to Pro later) |
| GCP Region | `europe-west2` (London) |
| GCP Project | `evident-data-dev` |
| Service Account | `cloud-run` (for Cloud Run jobs) |
| Data sync frequency | Hourly (testing), daily (production) |
| Access control | Open — all users see all sources |
| GitHub scope | READMEs first, expand to full codebase later |
| Testing interface | Agent Builder console (custom frontend deferred) |

---

## Architecture

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Google Docs  │  │    Notion    │  │    GitHub    │
│  & Sheets     │  │              │  │  (READMEs)   │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       ▼                 ▼                 ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Cloud Run   │  │  Cloud Run   │  │  Cloud Run   │
│  Job: GDocs  │  │  Job: Notion │  │  Job: GitHub │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       ▼                 ▼                 ▼
┌─────────────────────────────────────────────────┐
│         Cloud Storage (Staging Bucket)           │
│         evident-data-dev-staging                 │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│      Vertex AI Agent Builder Data Store          │
│      (Unstructured Documents)                    │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│      Vertex AI Agent (Gemini Flash)              │
│      Conversational App with Grounding           │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│      Agent Builder Console (Testing)             │
│      Custom Frontend (Future)                    │
└─────────────────────────────────────────────────┘
```

Cloud Scheduler triggers each ingestion job on a cron schedule.

---

## Phase 1 — GCP Foundation

**Status:** Complete

### What was done

- GCP project created: `evident-data-dev`
- APIs enabled: Vertex AI, Agent Builder, Cloud Run, Cloud Storage, Secret Manager, Cloud Scheduler
- Service account created: `cloud-run` (used by all Cloud Run jobs)

### Remaining setup tasks

1. **Create staging bucket**
   - Name: `evident-data-dev-staging`
   - Region: `europe-west2`
   - Used to stage exported documents before pushing to the data store
   ```bash
   gsutil mb -l europe-west2 gs://evident-data-dev-staging
   ```

2. **Store API credentials in Secret Manager**
   - `notion-api-key` — Notion integration token
   - `github-token` — GitHub personal access token (or GitHub App credentials)
   - Google Docs/Sheets uses the service account's own credentials (no extra secret needed if using Workspace domain-wide delegation or shared drives)
   ```bash
   echo -n "your-notion-key" | gcloud secrets create notion-api-key --data-file=-
   echo -n "your-github-token" | gcloud secrets create github-token --data-file=-
   ```

3. **Grant IAM roles to the `cloud-run` service account**
   - `roles/storage.objectAdmin` on the staging bucket
   - `roles/discoveryengine.editor` (to push documents to the data store)
   - `roles/secretmanager.secretAccessor` (to read API keys)
   ```bash
   SA=cloud-run@evident-data-dev.iam.gserviceaccount.com

   gcloud projects add-iam-policy-binding evident-data-dev \
     --member="serviceAccount:$SA" \
     --role="roles/discoveryengine.editor"

   gcloud projects add-iam-policy-binding evident-data-dev \
     --member="serviceAccount:$SA" \
     --role="roles/secretmanager.secretAccessor"

   gsutil iam ch serviceAccount:$SA:roles/storage.objectAdmin \
     gs://evident-data-dev-staging
   ```

---

## Phase 2 — Agent Builder Setup

### 2.1 Create the Data Store

1. Go to **Agent Builder → Data Stores → Create Data Store**
2. Select **Cloud Storage** as the source (we'll push documents here from our ingestion jobs)
3. Configuration:
   - Name: `internal-knowledge-store`
   - Type: Unstructured documents
   - Region: `europe-west2`
4. Note down the **Data Store ID** — needed by the ingestion pipelines

### 2.2 Create the Agent

1. Go to **Agent Builder → Apps → Create App**
2. Select **Chat** (conversational agent)
3. Configuration:
   - Name: `internal-assistant`
   - Region: `europe-west2`
   - Link to data store: `internal-knowledge-store`
   - Model: Gemini Flash
4. Set the system prompt:

> You are a technical assistant for the Evident Data team. Answer questions using the provided documentation, codebase, and internal documents.
>
> When answering:
> - Always cite which source document your answer comes from
> - If the answer spans multiple sources, reference each one
> - If you don't know the answer from the provided sources, say so clearly rather than guessing
> - For code-related questions, include relevant code snippets from the source when helpful
> - Be concise but thorough

5. Test the agent in the console (it will return empty results until we ingest data)
6. Note down the **Agent/App ID** — needed by the future frontend

### Deliverable

A working (but empty) agent accessible in the Agent Builder console. The console provides a built-in multi-turn chat interface for testing.

---

## Phase 3 — Data Ingestion Pipelines

Each data source gets its own Cloud Run job. All jobs follow the same pattern:

1. Fetch data from the source API
2. Convert to plain text or markdown
3. Upload to the staging bucket with metadata
4. Push documents into the Vertex AI data store via the Discovery Engine API

### 3.1 Google Docs & Sheets

**Source:** Google Drive API
**Cloud Run Job:** `ingest-google-docs`

#### Logic

1. Use the Drive API to list all files in specified shared drives or folders
2. For Google Docs: export as plain text (`text/plain`) or markdown
3. For Google Sheets: export as CSV, prepend a context header (sheet name, doc title) so the LLM understands what the data represents
4. Write each file to `gs://evident-data-dev-staging/google-docs/[file-id].txt`
5. Push to the data store with metadata (source: google-docs, title, last modified date, URL)

#### Prerequisites

- The `cloud-run` service account needs access to the relevant Google Drive files
- Option A: Share specific folders/drives with the service account email
- Option B: Set up domain-wide delegation if accessing files across the organisation

#### Key considerations

- Sheets need context — a raw CSV of numbers is useless to an LLM. Prepend the document title, sheet name, and column descriptions where possible
- Large Docs should be split if they exceed the data store's per-document size limit (check current limits in the docs, typically ~10MB)

### 3.2 Notion

**Source:** Notion API
**Cloud Run Job:** `ingest-notion`

#### Logic

1. Use the Notion API to search/list all pages the integration has access to
2. For each page, recursively fetch all blocks (Notion's API is block-based)
3. Convert blocks to markdown (use a library like `notion-to-md` for Node.js or `notion2md` for Python)
4. For Notion databases: export each entry as a structured markdown document with properties as a frontmatter-style header
5. Write each page to `gs://evident-data-dev-staging/notion/[page-id].md`
6. Push to the data store with metadata (source: notion, title, last modified date, URL)

#### Prerequisites

- Create a Notion integration at https://www.notion.so/my-integrations
- Share relevant Notion pages/databases with the integration
- Store the integration token in Secret Manager as `notion-api-key`

#### Key considerations

- Notion's API paginates blocks — ensure the job handles pagination correctly
- Nested pages (sub-pages) should be fetched recursively
- Database views can be exported as tables in markdown
- Notion's rate limit is ~3 requests/second — add appropriate throttling

### 3.3 GitHub

**Source:** GitHub REST API (or clone via git)
**Cloud Run Job:** `ingest-github`

#### Logic — Phase 1 (READMEs only)

1. Use the GitHub API to list all repositories in the organisation
2. For each repo, fetch the README file (usually `README.md` at the root)
3. Also fetch any files in a `/docs` directory if present
4. Write each file to `gs://evident-data-dev-staging/github/[repo-name]/README.md`
5. Push to the data store with metadata (source: github, repo name, file path, URL)

#### Logic — Phase 2 (Full codebase, future)

1. Clone each repo (or use the API to walk the file tree)
2. Index all code files, chunked per file
3. Consider excluding generated files, node_modules, build outputs, etc.
4. Add file path and repo context as metadata so the LLM knows where code lives

#### Prerequisites

- Create a GitHub personal access token (or GitHub App) with `repo` read access
- Store in Secret Manager as `github-token`

#### Key considerations

- For code files, include the full file path as context in the document (e.g., "File: `api/src/auth/middleware.ts` in repo `backend-api`")
- Binary files (images, compiled assets) should be skipped
- Consider a `.agentignore` file pattern to let teams exclude specific files or directories

### 3.4 Scheduling

Set up Cloud Scheduler to trigger each job independently.

```bash
# Hourly during testing
gcloud scheduler jobs create http ingest-google-docs-trigger \
  --location=europe-west2 \
  --schedule="0 * * * *" \
  --uri="https://europe-west2-run.googleapis.com/apis/run.googleapis.com/v1/namespaces/evident-data-dev/jobs/ingest-google-docs:run" \
  --http-method=POST \
  --oauth-service-account-email=cloud-run@evident-data-dev.iam.gserviceaccount.com

# Repeat for ingest-notion and ingest-github with same pattern
```

For production, change schedule to `"0 2 * * *"` (daily at 2am).

Each job is **idempotent** — it does a full re-sync every run, overwriting previous documents in the staging bucket. This is the simplest approach. If data volume becomes large, we can optimise to incremental syncs using last-modified timestamps.

### Deliverable

Three Cloud Run jobs that populate the Vertex AI data store. After running, the agent should be able to answer questions about the ingested content.

---

## Phase 4 — Testing & Refinement

### 4.1 Test queries

Test the agent in the Agent Builder console with questions that exercise each data source:

| Test type | Example question |
|-----------|-----------------|
| Single source (Docs) | "What is our onboarding process?" |
| Single source (Notion) | "What are the current sprint priorities?" |
| Single source (GitHub) | "What does the backend-api repo do?" |
| Cross-source | "How does the auth module work?" (should pull from code + docs) |
| Absent knowledge | "What's the weather today?" (should say it doesn't know) |
| Follow-up / multi-turn | "Tell me more about that" (should maintain context) |

### 4.2 Common issues and fixes

| Issue | Likely cause | Fix |
|-------|-------------|-----|
| Vague or generic answers | Chunks too large, LLM isn't finding specific info | Reduce chunk size in data store config |
| Wrong source cited | Metadata not clear enough | Improve document titles and metadata |
| Sheets data not understood | Raw CSV without context | Add descriptive headers to exported CSVs |
| Stale answers | Ingestion job not running or failing | Check Cloud Run job logs |
| "I don't know" for known topics | Documents not ingested properly | Check data store document count, verify staging bucket |

### 4.3 Iterate

- Adjust the system prompt based on answer quality
- Consider adding metadata filters (e.g., let users scope queries to "only code" or "only docs")
- Expand GitHub ingestion to full codebase when ready

---

## Phase 5 — Custom Frontend (Deferred)

When the agent is working well, build a simple web interface:

- **Frontend:** Static HTML/CSS/JS hosted in a GCS bucket, served via a load balancer or Cloud CDN
- **API layer:** Cloud Run function that proxies requests to the Agent Builder conversational API
- **Conversation handling:** The Agent Builder API returns a `conversationId` — the frontend stores this in memory and passes it with each subsequent message to maintain multi-turn context

This phase is intentionally deferred until we're confident in the agent's answer quality.

---

## Build Order & Timeline

| Step | Phase | Task | Dependencies | Estimated effort |
|------|-------|------|-------------|-----------------|
| 1 | 1 | Create staging bucket, secrets, IAM roles | GCP project (done) | 1 hour |
| 2 | 2 | Create data store + agent in Agent Builder | Step 1 | 1 hour |
| 3 | 3.1 | Build Google Docs/Sheets ingestion job | Steps 1 & 2 | 1–2 days |
| 4 | — | Test agent with Google data | Steps 2 & 3 | Half day |
| 5 | 3.2 | Build Notion ingestion job | Steps 1 & 2 | 1–2 days |
| 6 | 3.3 | Build GitHub ingestion job (READMEs) | Steps 1 & 2 | 1 day |
| 7 | 3.4 | Set up Cloud Scheduler | Steps 3, 5, 6 | 1 hour |
| 8 | 4 | Testing and refinement | All above | 2–3 days |
| 9 | 5 | Custom frontend (deferred) | Step 8 | 2–3 days |

Steps 3, 5, and 6 can be built in parallel by different team members.

**Estimated total: 1.5–2 weeks** (excluding the deferred frontend).

---

## Prerequisites Checklist

- [ ] GCP project `evident-data-dev` created and APIs enabled
- [ ] Service account `cloud-run` created
- [ ] Staging bucket created (`evident-data-dev-staging`)
- [ ] Notion integration created and shared with relevant pages
- [ ] Notion API key stored in Secret Manager
- [ ] GitHub token created with repo read access
- [ ] GitHub token stored in Secret Manager
- [ ] Google Drive folders/drives shared with the service account
- [ ] Agent Builder data store created
- [ ] Agent Builder conversational agent created

---

## Future Enhancements

- **Expand GitHub to full codebase** — index all code files, not just READMEs
- **Incremental sync** — only re-ingest changed documents (using last-modified timestamps)
- **Access control** — scope data visibility based on user identity
- **Slack integration** — let users query the agent directly from Slack
- **Custom frontend** — Phase 5 above
- **Upgrade to Gemini Pro** — if answer quality needs improvement on complex reasoning tasks
- **Feedback loop** — log questions and answers to identify gaps in coverage
