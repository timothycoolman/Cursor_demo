Agentic Feed Health Framework
=============================

Overview
--------
Purpose-built framework to monitor daily Infinium → Sitetracker file drops and ingest log health signals. It runs on a deterministic schedule, logs rich observability data for downstream dashboards, and escalates via e-mail with remediation guidance synthesized by a generative AI helper when anomalies appear.

Core Responsibilities
---------------------
- _Acquisition_: Mount or read-only connect to the network share that hosts the Infinium-delivered extracts, and pull the most recent feed metadata (filename, timestamp, checksum, record counts).
- _Validation_: Apply configurable rules per feed (timeliness, schema, row counts, checksum comparisons) and parse Sitetracker integration/process logs for errors or stalled jobs.
- _Decisioning_: Aggregate validations into a health score per feed run; if all checks pass, emit a structured success event; otherwise assemble issue context and invoke the AI explainer.
- _Notification & Logging_: Write every run result to a durable store (e.g., SQLite/MySQL/Postgres or cloud table) for dashboarding; automatically send an HTML e-mail for degraded runs.

Reference Architecture
----------------------
1. **Scheduler Layer**  
   - `APScheduler` inside a lightweight Python service or a managed orchestrator (e.g., Prefect, Airflow) to trigger the health job at configurable windows (default daily at 07:00).  
   - Supports manual re-runs via CLI trigger with custom date.
2. **IO Connectors**  
   - Network Drive Client: SMB/SFTP wrapper with credential rotation, able to list, stat, and download files.  
   - Log Reader: pluggable source (local file, cloud logging API) with regex/JSON parsing hooks.
3. **Validation Engine**  
   - Rule definitions in YAML/JSON to avoid code changes for new feeds.  
   - Built-in checks: expected filename pattern, delivery SLA, file size threshold, header/schema match, row-count deltas, log error detection.
4. **State & Observability**  
   - `run_results` table capturing timestamp, feed id, status, metrics, and blob field for raw findings.  
   - Optional metrics exporter (Prometheus/simple CSV) for future dashboard ingestion.
5. **AI Recommendation Module**  
   - When a run fails, assemble a structured prompt (feed metadata, validation failures, relevant log excerpts) and call an LLM endpoint (OpenAI/Azure/etc.) to propose triage steps / likely root causes.  
   - Responses stored alongside the run record and summarized into the alert email.
6. **Alerting**  
   - SMTP/Graph API mailer to send HTML/Markdown summary with attachments (log snippets).  
   - Success path only writes to the datastore; optional daily digest if desired.

Operational Flow
----------------
1. Scheduler triggers `feed_health_job(feed_config)` for each defined feed.  
2. Job mounts the network share, identifies the latest relevant file, and performs validation checks.  
3. Logs from Sitetracker integrations are fetched for the same window and parsed for critical keywords/error codes.  
4. Results aggregated; success path logs a `status=OK` record.  
5. Failure path builds context → AI recommender → alert email → store enriched payload.

Extensibility Hooks
-------------------
- New feeds: add config entry with paths, SLA window, expected schema, and log source.  
- Custom checks: drop a Python class implementing `BaseCheck` and reference it in config.  
- Alternate notification channels (Teams/Slack) wired through the same event payload.

Security & Compliance
---------------------
- Secrets managed via `.env` + Vault/Parameter Store; never persisted in logs.  
- Network share access over VPN / secure tunnel with read-only service account.  
- Audit logging for every file touch and AI prompt to satisfy data governance.

Open Questions / Needed Inputs
------------------------------
1. Network drive details: protocol (SMB/NFS/SFTP), mount path, credentials rotation policy.  
2. Feed catalog: list of files, naming convention, timing SLA, validation rules.  
3. Logging source: where Sitetracker exposes integration logs and retention window.  
4. Preferred datastore and e-mail provider.  
5. LLM provider constraints (allowed models, data handling requirements).
