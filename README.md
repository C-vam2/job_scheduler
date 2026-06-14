A service where:

 1. A client submits a job over an API (e.g. "send email", "resize image" — the work
itself can be faked with a time.Sleep ; the plumbing is the point).
 2. The service queues it and
persists it in a database.
 3. A pool of worker goroutines picks up jobs and processes them
concurrently.
 4. Failed jobs retry with backoff; permanently failed jobs are marked dead.
 5. Theclient can check job status at any time.
 6. On shutdown, in-flight jobs finish gracefully instead
of being killed mid-work.


Architecture you'll end up with:

Client ──HTTP──> API handler ──> enqueue ──> [ Queue ] ──> Worker Pool (N goroutines)
 │ │ │
 └──── status reads ──────────┴── state in ──────┴──> PostgreSQL