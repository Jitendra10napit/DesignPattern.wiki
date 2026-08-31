Retention workflow — the real code path
Stage 1 — A rule fires on schedule (Retention & Archive Service)
Hangfire holds one recurring job per rule (a cron schedule set in the Control Panel). When the cron time arrives, Hangfire invokes the dispatcher, which calls RulesEngineProcessor.PerformRun(tenantId, ruleName, version, maxRecordCount, …).
PerformRun opens a per-tenant DB context, loads the RuleDefinition and its latest RuleContent (the serialized query). If there's no rule or no content, it logs and stops.
It picks a handler from the dictionary keyed by RuleType (GetQueryHandler), e.g. UploadDeletion → UploadDeletionQueryHandler, UploadMediaArchive → UploadMediaArchiveQueryHandler, EvidenceMediaArchive, CaseDeletion, ShareViaLink, etc.
It calls handler.ExecuteAsync(activeRule, ruleName, command, wetRuleParameters, …).
Stage 2 — Find the matching items (Elasticsearch)
Each handler runs its Elasticsearch query executor. This pages through matches in batches and stops at the first page boundary that reaches the rule's limit (this is the "soft limit" — why a 10,000 max can process 12,000: it adds a whole 4,000-item page, then checks count >= max).
The query yields a list of evidence/upload IDs (uploadIds / EvidenceIds) to act on.
Stage 3 — Resolve the physical files (call into CaE)
This is the first cross-service hop. The handler doesn't know where the bytes live — CaE does. It uses a typed HTTP client obtained via clientFactory.GetClient<…>(sharedContext):
 
StorageFileIdsHelper calls IMediaHelperService.GetEvidenceMediaDetailsAsync(...) on Case & Evidence for each evidence item to resolve the real StoredFileId, whether it's an external file, and its current storage status. (It skips external files and already-deleted files.)
Stage 4 — Perform the action (call into CaE)
Depending on activeRule.Action.Type, the handler calls the corresponding CaE endpoint, in inner batches with a Polly timeout policy (jobs abort after a configured number of hours):
 
Deletion (UploadDeletionQueryHandler, action ImmediateDeletion): runs ProcessMarkForDeletionActionAsync under timeoutPolicy, which sends deletion requests to Case & Evidence (via Investigate.CaseAndEvidence.Client deletion contracts) to mark the upload/evidence and its media for deletion. It can first verify the item is added to a case (VerifyAddedToCase) so it doesn't delete something still in use.
Archive / tier move (UploadMediaArchiveQueryHandler): batches the resolved StoredFileIds (250 evidence, 50 files at a time) and calls IStoredFileService.MoveStoredFilesStorageTierAsync(MoveStoredFilesStorageTierRequest{ StoredFileIds, StorageTier }) on CaE to move media to the archive tier, then updates evidence claims to reflect the archived state.
Unshare (ShareViaLink): calls ICaseAndEvidenceService to revoke expired share-via-link.
CaE is the system of record — it performs the actual delete/move against storage, updates the evidence record and its claims, and re-indexes.
 
Stage 5 — Record the outcome
The handler returns a processed count; PerformRun calls UpdateWetRunResultCountAsync so the Control Panel shows how many items the run affected. Success/failure telemetry is tracked per run.
Where Request Service fits
For retention, Request Service is not in the live delete/archive path — the flow is R&A → Case & Evidence only. Request Service is on the creation side (responses becoming evidence, stamping a RequestId). So a retention rule can later delete/archive evidence that originally came from a request, but the retention run itself talks only to CaE. I've deliberately left Request Service out of the runtime path because it isn't part of it.
 
The whole path in one line
Hangfire cron → RulesEngineProcessor.PerformRun → load rule (SQL) → pick handler by RuleType → ES query finds IDs → IMediaHelperService.GetEvidenceMediaDetails resolves StoredFileId on CaE → action call to CaE (MoveStoredFilesStorageTier for archive, deletion contract for delete, unshare for share-via-link) in Polly-timed batches → CaE deletes/moves/updates + re-indexes → UpdateWetRunResultCount.
 
Want me to trace one handler line-by-line end to end (e.g. EvidenceMediaArchiveQueryHandler — the exact ES query → GetStorageFileIds → MoveStoredFilesStorageTier → claim update), or save this as a wiki page?