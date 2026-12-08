# Fictional example: generating a downloadable report

This example demonstrates the method's decisions, not a required technology stack or fixed journey length. It is independent of any deployed product. All numbers below are practice assumptions.

## Journey and requirements

An account member asks for a usage report, sees that the request was accepted, and can leave the page while the report is generated. Returning later shows the current status and, when ready, an authorized download. The result matters because the member needs a usable report, not merely a successful API acknowledgment.

Functional scope: request a report, inspect status, and download a ready result. Exclude recurring schedules, shared public links, and interactive editing. Practice targets: acceptance p95 under 500 ms; 99% of reports ready within five minutes when dependencies are healthy; protect reports from access by another account. Targets are proposed, not verified.

Assume 20,000 jobs/day: approximately 0.23 requests/second average. An illustrative 4-times peak is about 0.93/second. At an assumed 30 seconds of processing per job, roughly 28 concurrent workers would be busy at that sustained peak before headroom, retries, and resource limits. Revisit this if report sizes vary significantly. These estimates concern report creation; polling and download traffic require separate assumptions if they influence capacity.

## Matching architecture interactions

1. The browser sends `POST /reports` with report parameters and an idempotency key to the report API. Authorization limits access to the requester's account. The API commits the job and an outbox event together in a relational store.
2. After commit, the API returns `202` with `reportId`; the browser displays Queued. This guarantees durable acceptance, not a completed report.
3. A relay publishes committed job IDs to a durable queue. A worker loads the job, builds the report, writes the output to object storage, and records Ready with the output reference. Queue redelivery and repeated publication are expected; a lease and stable job identity coordinate work, and completion updates must tolerate repeats.
4. The member can check `GET /reports/{reportId}` at any time after acceptance. Queued and Running remain valid responses while work continues. When Ready, an authorized download operation returns a short-lived URL for that account's report. Retention and expiry must be defined before promising permanent access.

A complete board would draw these paths with explicit browser, API, relay, queue, worker, relational store, and object store connections, plus the data and contracts below. This text is a compact reference, not a substitute for the requested visual artifact. A sequence view could clarify upload and completion ordering; a deployment view would matter when discussing fault boundaries.

## Contracts, state, and failure

`POST /reports` takes account-scoped report parameters and returns `reportId` plus state. Repeating an idempotency key with the same parameters returns the same job within the declared retention window; conflicting parameters are rejected. `GET /reports/{reportId}` returns state and relevant timestamps after authorization. A download request verifies ownership and Ready state before issuing access.

High-level records: Report has `reportId`, `accountId`, parameters, state, timestamps, and output reference; Outbox has publication identity and job reference. Primary access is by report ID within an account. A list-by-account index is needed only if listing is in scope. The queue carries work and is not the status authority.

If the store cannot commit, return a failure; a caller with a lost response retries the same idempotency key. If the relay fails, resume from committed outbox work. If a worker crashes after uploading output but before recording Ready, retry or reconcile a deterministic output reference and safely handle orphaned objects. A report must not appear Ready before the downloadable object is available. Bound retry attempts and job age, expose a meaningful failure status, and provide a controlled replay path when warranted.

Limit admission and worker concurrency to protect report-generation dependencies. Observe acceptance errors, oldest pending-job age, processing duration, retries, and download failures. Consider a database-backed job queue if the expected workload does not justify a separate broker and relay; explain the database contention and operational trade-off. These are alternatives to assess, not components to add automatically.
