# Checks selected by change risk

## Authorization and sensitive data

Check authorization at the resource and tenant boundary, not only at login.
Validate untrusted inputs and own-property registry lookups. Bound expensive
queries and external calls using existing contracts. Use environment variables
or the approved secret store; redact credentials and personal data from output.
Do not export private source material to another processing service without
appropriate authorization. A read-only database connection is not write access.

## CI and dependencies

Use least-privilege workflow permissions and approved secret injection. Never
print credentials or sensitive data, dump the environment, or rely on masking
alone; check failure paths, shell tracing, job outputs, logs and artifacts with
synthetic values. Treat PR-controlled strings as untrusted data, not shell code;
never expose protected credentials to untrusted PR code. Pin third-party actions
to reviewed full commit SHAs. Prefer the existing dependency set; review exact
locked versions, provenance, licenses, install scripts and available approved
vulnerability audit results for added or changed dependencies. Do not weaken
required gates just to obtain a passing build.

## UI and accessibility

Exercise keyboard navigation, focus, labels, disabled controls, error states,
mobile layouts, and the changed business flow. A snapshot or green CI alone
cannot establish accessibility. For React/Next.js, consider reviewed Vercel
React best practices and web design guidelines when installed; repository
conventions and user instructions govern conflicts. Use the existing signed-in
browser when a flow depends on the user's session; an isolated profile cannot
prove that flow works. Before using it, confirm that the signed-in account,
tenant and environment are the ones the task covers, and change no data without
authorization. Use a test account when it can show the same behavior.

## Service and data integration

Trace request, authorization, API, persistence, and response. Check error
handling, timeout behavior, retries, idempotency, and duplicate processing where
relevant. For pipelines, test source identifiers, re-ingestion, corrections,
backfills, schema drift, and reconciliation as applicable. Do not infer a
universal bronze/silver/gold schema or row limit from an old meeting note.

## Performance and operability

Trace changed queries and external calls for N+1 behavior, unbounded work,
resource lifetime, timeouts, concurrency, indexes and pagination. Measure
representative inputs for performance-sensitive changes where practical.
Provide actionable error reporting and appropriate redacted logs, metrics and
alerts using existing instrumentation; demonstrate the failure is observable
without printing sensitive data. Keep observability proportional to operational
risk; do not add a monitoring framework for a local change.

## Infrastructure and releases

Read the current repository runbook, workflows, and environment mapping. Keep
staging and production distinct and changes independently reviewable. Inspect
plans, IAM scope, cost impact, deployment prerequisites, health checks, rollout
ordering, and recovery options where applicable. Document rollback or forward
recovery for irreversible steps, and check old/new version compatibility. Do not
apply a plan or run release scripts as part of a coding quality gate. Server
writes require specific authorization, a backup, a configuration check, and a
rollback. Do not treat a merged PR as evidence of deployment.
