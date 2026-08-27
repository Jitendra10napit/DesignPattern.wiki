Retention & Archive Service — Full Flow
1. What it does (one line)
On a schedule, it finds evidence/uploads/media that match agency-defined retention rules and then deletes, archives, unshares, or updates them — safely, in batches, per tenant, with a dry-run preview before any destructive wet run.
 
2. The building blocks
Component	Repo project	Role
Control Panel (UI + API)	...RetentionAndArchiveService.ControlPanel	Authoring rules, cron schedules, dry-run/wet-run, import/export
Hangfire	(Control Panel + Rules Processor)	The scheduler — recurring jobs per rule (cron)
HangfireJobDispatcher	Rules Processor	Entry point invoked by Hangfire when a rule fires
RulesEngineProcessor	...RulesProcessor	Loads the rule, picks the right query handler
Query handlers (per RuleType)	...RulesProcessor/<domain>	Execute the rule's ES query + the retention action
Elasticsearch query executors	e.g. EvidenceMediaElasticsearchQueryExecutor	Page through ES matches in batches, enforce limits
Storage providers	...RulesProcessor/Storage	Delete/read blobs across tenant storage accounts
SQL (per-tenant)	DataAccess	Rule definitions, contents, versions, run result counts
3. The rule model
A RuleDefinition has:
 
RuleName, RuleType (the dispatch key), RecurringSchedule (cron), MaxRecordCount
One or more RuleContents (versioned) — each holds a serialized query expression (the ES filter: "evidence older than N days, in state X, not on legal hold…")
RuleType selects the handler via a dictionary in RulesEngineProcessor:
 
RuleType	Action
EvidenceItem	Delete evidence items
EvidenceMedia	Delete the media (keep the record)
EvidenceMediaArchive	Archive media to cold storage
EvidenceVariantDeletion	Delete transcoded variants
UploadDeletion / UploadVariantDeletion	Delete caseless uploads/variants
UploadMediaArchive	Archive upload media
CommunityPortalMedia	Community portal media cleanup
ShareViaLink	Unshare expired share-via-link
ConsumptionStatus	Update consumption status
CaseDeletion	Delete whole cases
4. The end-to-end flow
 
flowchart TD    CP["Control Panel<br/>author rule + cron"] --> HF["Hangfire recurring job<br/>(one per rule, per tenant)"]    HF -->|cron fires| DISP["HangfireJobDispatcher"]    DISP --> REP["RulesEngineProcessor.PerformRun<br/>(tenantId, ruleName, version, maxRecordCount)"]    REP --> LOAD["Load RuleDefinition + active RuleContent<br/>(SQL, per-tenant DbContext)"]    LOAD --> PICK["GetQueryHandler(RuleType)"]    PICK --> EXEC["handler.ExecuteAsync(activeRule, ...)"]    EXEC --> ES["Elasticsearch query executor<br/>page through matches in batches"]    ES --> ACT{"Action per RuleType"}    ACT -->|delete| DEL["Storage provider: delete blobs<br/>+ update index/record"]    ACT -->|archive| ARC["Copy to archive tier<br/>+ set archived claims"]    ACT -->|unshare| UNS["Revoke share-via-link"]    ACT -->|update| UPDs["Update claims/status"]    DEL --> CNT["Return processed count"]    ARC --> CNT    UNS --> CNT    UPDs --> CNT    CNT --> SAVE["UpdateWetRunResultCount(rule, version, count)"]
Step by step
Author a rule in the Control Panel: query + cron schedule + MaxRecordCount. Saving registers a Hangfire recurring job (AddOrUpdate<HangfireJobDispatcher>(ruleName, tenantId, cron)).
When the cron fires, Hangfire invokes HangfireJobDispatcher with the tenant + rule.
It calls RulesEngineProcessor.PerformRun, which:
Creates a per-tenant DB context, loads the RuleDefinition and its active RuleContent (latest version).
If no rule/contents → logs and exits.
Deserializes the query expression, picks the handler by RuleType.
Calls handler.ExecuteAsync(...) with WetRuleParameters (RuleType, version, effective maxRecordCount = override or the rule's own MaxRecordCount).
The handler runs the ES query executor to find matches and performs the action (delete/archive/unshare/update) via storage providers and downstream services.
Returns the processed count, persisted via UpdateWetRunResultCountAsync.
5. Dry run vs wet run (the safety model)
Mode	What it does
Dry run	Executes the same query but doesn't delete/archive — writes a preview (counts + sample of what would be affected). Used to validate a rule before enabling it.
Wet run	The real destructive execution (PerformRun above).
Both DryRunHandler and WetRunHandler note that recurring execution is driven by updating the cron schedule via UpdateRuleHandler — enabling a rule = giving it a live schedule.
 
6. Batching & the "why 12,000 when max was 10,000" behaviour
This is the important operational nuance (and the one you asked about earlier). The ES executors process matches a full page at a time, then check the limit after adding the page:
 
 
protected override bool ProcessRetentionRuleMatches(...){    matchingItems.AddRange(ruleMatches);          // add the WHOLE page first    return matchingItems.Count >= MaximumNumberOfMatchesToProcess;  // THEN check}
MaximumNumberOfMatchesToProcess = the rule's max (e.g. 10,000), or the dry-run maxRecordCount override.
The page/child batch size (RetentionRuleEvidenceBatchSize, e.g. 4,000) means it accumulates 4,000 + 4,000 + 4,000 = 12,000 before the check trips.
➡️ So the max is a soft, batch-boundary limit, not a hard cap. It stops at the first page boundary ≥ the max, which is why a 10,000 limit can process 12,000. The Upload executors log a matching warning: "N were processed before the {max} item limit was exceeded."
 
7. Actions in detail
Action	Mechanics
Delete media	Resolve StorageFileIds, delete blobs via the tenant's storage provider, update the evidence record/index (media gone, record kept)
Delete evidence/upload	Remove the item + media, raise events, re-index
Archive	Copy media to an archive tier, set archived claims (so retrieval-from-archive is possible later)
Unshare (ShareViaLink)	Revoke expired public share links
Case deletion	Cascade delete an entire case and its evidence
Consumption status	Bulk-update a status claim
Deletions/archives run under timeout/retry (Polly) policies and progress logging (IProgress<Queue<string>>) streamed back to the Control Panel UI.
 
8. Dependencies & failure modes
Dependency	Role	Failure impact
Hangfire + its SQL store	Scheduling	🔴 Rules never fire (silent — nothing gets retained/deleted)
Per-tenant SQL	Rule definitions/contents	🔴 Rule can't load → run aborts
Elasticsearch	Finding matches	🔴 No matches found → nothing processed (or partial)
Storage providers	Blob delete/archive	🟠 Partial deletes; retries mask transient faults
CaseAndEvidence / MediaService	Record/index updates	🟠 Media deleted but index stale, or vice-versa (consistency risk)
Cron correctness	Schedule	🟠 Wrong cron → runs too often/rarely
Senior-engineer risk callouts:
 
Soft batch limit → capacity planning must assume up to max + batchSize - 1 per run.
Dry-run-first discipline is the main guardrail against mass accidental deletion — enforce it in process.
Cross-store consistency (blob vs ES vs SQL) is eventually-consistent; a failure mid-run can leave media deleted but index showing it (or archived-claims unset).
Per-tenant isolation everywhere (DbContext, storage) — a noisy tenant's large rule shouldn't starve others, but Hangfire worker capacity is shared → watch for scheduling contention.