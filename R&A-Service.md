Retention & Archive is a policy-driven, multi-tenant lifecycle management system that periodically evaluates Elasticsearch projections, identifies data eligible for a lifecycle action, and asynchronously performs controlled deletion, archival, unsharing, or state updates against the authoritative storage systems.

The interesting architecture is not the deletion itself. It is policy evaluation + scheduling + batching + distributed execution + safety + consistency + tenant isolation.

1. Start with the architecture in one picture

Keep this mental model:

                    ┌───────────────────────┐
                    │    Control Panel      │
                    │                       │
                    │ Rule + Query + Cron   │
                    │ MaxRecordCount        │
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │       Hangfire        │
                    │    Scheduler          │
                    └───────────┬───────────┘
                                │ cron fires
                                ▼
                    ┌───────────────────────┐
                    │ HangfireJobDispatcher │
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │ RulesEngineProcessor  │
                    │                       │
                    │ Load Rule              │
                    │ Select Handler         │
                    └───────────┬───────────┘
                                │
                         RuleType
                                │
                                ▼
                    ┌───────────────────────┐
                    │   Query Handler       │
                    │                       │
                    │ Build/execute ES query│
                    └───────────┬───────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │    Elasticsearch      │
                    │ Find eligible records │
                    └───────────┬───────────┘
                                │
                         Matching records
                                │
                                ▼
                    ┌───────────────────────┐
                    │ Lifecycle Action      │
                    ├───────────────────────┤
                    │ Delete                │
                    │ Archive               │
                    │ Unshare               │
                    │ Update status         │
                    └───────────┬───────────┘
                                │
                ┌───────────────┼────────────────┐
                ▼               ▼                ▼
              SQL           Blob Storage    Other Services
                │               │                │
                └───────────────┼────────────────┘
                                ▼
                         Processed Count
                                │
                                ▼
                         Run Result in SQL

Now let's walk through it as an architect.

2. First principle: Retention is policy-driven

The system shouldn't contain hard-coded logic like:

if evidence is older than 7 years:
    delete it

Instead, the agency defines a policy/rule.

Conceptually:

Rule
 ├── Name
 ├── Type
 ├── Schedule
 ├── MaxRecordCount
 └── RuleContent
       └── Query

For example:

RuleName:
    DeleteOldEvidence

RuleType:
    EvidenceItem

Schedule:
    Every Sunday at 2 AM

MaxRecordCount:
    10,000

Query:
    Evidence older than 7 years
    AND not on legal hold
    AND status = eligible

So the architecture separates:

WHAT should happen?
        ↓
Policy / Rule

WHEN should it happen?
        ↓
Cron

HOW should it happen?
        ↓
RuleType Handler

That's a very good separation of concerns.

3. Multi-tenancy is fundamental

This isn't one global retention policy.

It is:

Tenant A
 ├── Rules
 ├── Storage
 └── Data

Tenant B
 ├── Rules
 ├── Storage
 └── Data

Tenant C
 ├── Rules
 ├── Storage
 └── Data

Therefore every execution needs tenant context.

Think:

TenantId
   │
   ├── SQL DbContext
   ├── Elasticsearch query
   ├── Storage account
   └── downstream operations

The biggest security requirement is:

A retention job for Tenant A must never read or mutate Tenant B's data.

This is stronger than just passing tenantId around.

The tenant must influence every data-access boundary.

4. Step 1 — Administrator creates a rule

The lifecycle starts in the Control Panel.

The administrator defines:

RuleName
RuleType
RuleContent
Schedule
MaxRecordCount

For example:

Delete evidence older than 7 years

The rule contains the actual Elasticsearch filter.

Conceptually:

Age > 7 years
AND
LegalHold = false
AND
Status = Closed

This is the business policy.

5. RuleContent is versioned

This is an important design feature.

You don't just overwrite:

Rule = DeleteOldEvidence

You have versions:

Rule
 ├── Version 1
 ├── Version 2
 └── Version 3 ← active

Why?

Because retention is destructive.

You need to know:

Which exact policy caused these records to be deleted?

For audit and troubleshooting, versioning is extremely valuable.

6. Why versioning matters

Imagine:

Monday:
Rule Version 3
"Delete after 7 years"

Tuesday:
Rule changed

Version 4
"Delete after 5 years"

Later somebody asks:

"Why was Evidence #123 deleted?"

You want to establish:

Evidence #123
      ↓
Rule DeleteOldEvidence
      ↓
Version 3
      ↓
Query criteria
      ↓
Run

That's why the execution carries:

ruleName
version
tenantId
7. Step 2 — Schedule is registered with Hangfire

When the rule is saved/enabled, the system registers a recurring Hangfire job.

Conceptually:

Rule
 │
 ├── Tenant = ABC
 ├── Name = DeleteOldEvidence
 └── Cron = 0 2 * * 0
             │
             ▼
          Hangfire

Hangfire answers one question:

When should this rule execute?

It does not decide what records should be deleted.

That's important separation.

8. Hangfire is the scheduler, not the retention engine

Think:

Hangfire
    =
WHEN?

RulesEngineProcessor
    =
WHAT?

Query Handler
    =
HOW?

This separation allows retention logic to remain independent of scheduling technology.

9. Step 3 — Cron fires

At the scheduled time:

Cron
 ↓
Hangfire
 ↓
HangfireJobDispatcher

The dispatcher receives context such as:

TenantId
RuleName
Version
MaxRecordCount

Then it delegates:

HangfireJobDispatcher
       ↓
RulesEngineProcessor.PerformRun()

The dispatcher is therefore a thin execution boundary.

10. Step 4 — Create tenant-specific database context

The processor establishes a per-tenant SQL context.

Conceptually:

TenantId = ABC
     ↓
ABC database/context
     ↓
Load retention rule

This is critical for tenant isolation.

The processor then loads:

RuleDefinition
+
Active RuleContent
11. Step 5 — Load the active rule

The system asks:

Does this rule exist?
Does it have content?
Which version is active?

If nothing is available:

Rule missing
     ↓
Log
     ↓
Stop

You don't want:

No rule
   ↓
Guess what to delete
12. Step 6 — RuleType becomes the dispatch mechanism

This is one of the cleaner patterns in the architecture.

Suppose:

RuleType = EvidenceMedia

The processor doesn't contain:

if EvidenceMedia
else if Upload
else if CaseDeletion

Instead, it can conceptually use:

Dictionary<RuleType, IQueryHandler>

For example:

EvidenceItem
       ↓
EvidenceItemQueryHandler

EvidenceMedia
       ↓
EvidenceMediaQueryHandler

EvidenceMediaArchive
       ↓
EvidenceMediaArchiveQueryHandler

CaseDeletion
       ↓
CaseDeletionQueryHandler

This is essentially a Strategy / Command dispatch pattern.

13. Why this is architecturally good

Without this design:

RulesEngineProcessor
       │
       ├── if EvidenceItem
       ├── else if EvidenceMedia
       ├── else if Upload
       ├── else if Case
       └── ...

the processor becomes a huge conditional block.

With handler dispatch:

RulesEngineProcessor
       │
       ▼
GetQueryHandler(RuleType)
       │
       ▼
Specific handler

You can add a new retention capability without heavily modifying the orchestration layer.

That's Open/Closed Principle in practice.

14. Step 7 — Deserialize the query

The RuleContent contains a serialized query expression.

Conceptually:

RuleContent
    ↓
Serialized query
    ↓
Deserialize
    ↓
Query object
    ↓
Elasticsearch

For example:

Age > 7 years
AND
Status = Closed
AND
LegalHold != true

becomes an executable search/filter.

15. Step 8 — Query Elasticsearch

The handler invokes its Elasticsearch query executor.

The job now changes from:

"What is the policy?"

to:

"Which records currently satisfy the policy?"

This distinction is important.

Policy
  ↓
Query
  ↓
Current data
  ↓
Matching records
16. Why Elasticsearch?

Retention rules often operate over large data sets.

For example:

Find all evidence older than 7 years

could involve millions of records.

Elasticsearch is optimized for this kind of filtering/search.

So it acts as the candidate discovery mechanism.

The executor pages through matches instead of loading everything into memory.

17. Batching is critical

Imagine:

1,000,000 matching records

You don't want:

ES
 ↓
Load 1,000,000 records into memory
 ↓
Process

Instead:

ES
 ↓
4,000 records
 ↓
process
 ↓
4,000
 ↓
process
 ↓
4,000
...

This controls:

memory
network payload
transaction size
downstream load
failure scope
18. The subtle 10,000 → 12,000 behavior

This is a great interview-level implementation detail.

Suppose:

MaximumNumberOfMatchesToProcess = 10,000

BatchSize = 4,000

You might expect:

4,000
8,000
10,000

But that's not what the implementation does.

It effectively does:

matchingItems.AddRange(ruleMatches)

if matchingItems.Count >= Maximum:
    stop

Therefore:

Batch 1 = 4,000
Total   = 4,000

Batch 2 = 4,000
Total   = 8,000

Batch 3 = 4,000
Total   = 12,000

12,000 >= 10,000
STOP

Therefore:

The maximum is a batch-boundary soft limit, not a strict per-record cap.

19. The capacity-planning formula

This gives you a useful architectural formula:

Maximum actual processing
≈ configured max + batch size - 1

So if:

Max = 10,000
Batch = 4,000

worst-case processing can approach:

13,999

although with the specific full-page example it's 12,000.

The general architectural point is:

The overshoot is bounded by the batch size.

This matters for:

storage deletion capacity
API throttling
downstream load
execution time
safety limits
20. Why not enforce a hard limit?

A hard limit requires the executor to stop processing individual records once the threshold is reached.

The current implementation is optimized around page/batch processing.

That is a trade-off:

Simpler/high-throughput batching
        vs
Exact record-level limit

For destructive operations, though, I would flag this as a design consideration.

21. Step 9 — Perform the lifecycle action

Now the RuleType determines the actual operation.

There are four broad categories:

DELETE
ARCHIVE
UNSHARE
UPDATE
22. Delete evidence

For:

EvidenceItem

the operation can conceptually be:

Find eligible evidence
       ↓
Delete evidence/media
       ↓
Update domain state
       ↓
Raise events
       ↓
Re-index

This is the strongest destructive action.

23. Delete media but retain evidence

For:

EvidenceMedia

the system may keep:

Evidence record

but remove:

Actual media blob

So:

Evidence
 ├── Metadata ✓
 ├── Claims ✓
 └── Media ✗

This distinction is useful because metadata may need to remain for audit/history while expensive media storage is removed.

24. Archive instead of delete

Archive is different:

Active Storage
       │
       ▼
Cold / Archive Storage
       │
       ▼
Archived claim

The logical evidence remains.

But the physical media moves to an archive tier.

Conceptually:

Before:

Evidence
   ↓
Hot storage

After:

Evidence
   ↓
Archive storage

The record needs metadata indicating:

Archived = true

so retrieval logic knows where the media lives.

25. Why archive is useful

Retention isn't always:

Keep
OR
Delete

There is a third option:

Keep but reduce storage cost

Hence:

Hot storage
      ↓
Cold storage

This is a classic data lifecycle architecture.

26. Variant deletion

Media systems often have:

Original
 ├── 1080p
 ├── 720p
 ├── mobile
 └── preview

After a retention period, you might want:

Original ✓
Variants ✗

That's why:

EvidenceVariantDeletion
UploadVariantDeletion

exist separately.

It lets retention policies operate at different granularity.

27. Upload deletion

Uploads can exist without being attached to cases.

Therefore:

Upload Item
   ↓
Retention rule
   ↓
Delete upload/media

This is the other side of the earlier Upload Item vs Evidence design.

28. Share-via-link cleanup

Another rule:

ShareViaLink

doesn't delete evidence.

Instead:

Expired public link
       ↓
Revoke link

So retention isn't purely storage deletion.

It is really:

Data lifecycle enforcement.

29. Consumption status

Another action simply changes state:

ConsumptionStatus
       ↓
Find matching objects
       ↓
Update status claim

No physical deletion is required.

This reinforces the idea that the service is a lifecycle engine, not just a cleanup engine.

30. Case deletion

This is the most dangerous operation.

Conceptually:

Case
 │
 ├── Evidence
 │    ├── Media
 │    └── Variants
 │
 ├── Metadata
 └── Related objects

A CaseDeletion rule potentially cascades through that graph.

This should receive the strongest safeguards because one rule can affect a very large object graph.

31. Dry run is the primary safety mechanism

Before executing:

DELETE

the administrator can run:

DRY RUN

Dry run uses essentially the same matching logic:

Rule
 ↓
Query
 ↓
Matching records

but stops before destructive actions.

Conceptually:

              RULE
                │
                ▼
             QUERY
                │
                ▼
          Matching records
                │
        ┌───────┴────────┐
        ▼                ▼
     DRY RUN           WET RUN
        │                │
        ▼                ▼
   Preview/count      ACTUALLY MODIFY
32. Why dry-run must use the same query

This is extremely important.

Bad design:

Dry Run query ≠ Wet Run query

Then your preview isn't trustworthy.

Better:

Same policy
Same query
Same matching logic
Different execution mode

Therefore:

Dry run should be treated as a safety validation of the exact production selection logic.

33. Wet run

Wet run means:

Find
 ↓
Process
 ↓
Delete/archive/unshare/update

The dangerous part is that the selection is based on the current state of the indexed data.

Therefore the system should be designed with the understanding that:

There can be a gap between dry-run time and wet-run time.

Data may change between the two.

This is an important distributed-systems consideration.

34. A subtle safety question: legal hold

Your example rule mentions:

not on legal hold

This is exactly the type of condition a Staff Engineer should pay attention to.

For destructive retention:

Eligible =
Age condition
AND
Closed
AND
NOT LegalHold

The architecture depends on the indexed representation being correct.

If Elasticsearch has stale legal-hold information, the retention query could select the wrong records.

Therefore:

Retention correctness depends not only on the rule engine but also on the freshness and completeness of the indexed attributes.

That's an important architectural dependency.

35. Cross-store consistency is the biggest technical risk

You have multiple systems:

             Elasticsearch
                  │
                  │ find
                  ▼
              Candidate
                  │
       ┌──────────┼──────────┐
       ▼          ▼          ▼
      SQL        Blob      Services

Suppose:

Blob deletion succeeds
SQL update fails

You could end up with:

Blob = deleted
SQL = still says media exists

Or:

SQL updated
Blob deletion failed

Now the logical state says one thing and physical storage says another.

36. Therefore retention is inherently distributed

This is not one transaction.

You generally cannot do:

BEGIN TRANSACTION

SQL
+
Elasticsearch
+
Blob Storage
+
Service

COMMIT

as one ACID transaction.

Instead, you need:

Retries
Idempotency
Compensation
Reconciliation
Audit

This is where the architecture gets interesting.

37. Polly and retries

The implementation uses timeout/retry policies around deletion/archive operations.

Conceptually:

Delete blob
   ↓
Timeout
   ↓
Retry
   ↓
Success

This protects against transient failures.

But as a Staff Engineer, you should immediately ask:

"What happens if the operation is not idempotent?"

For example:

Archive
   ↓
copy succeeds
   ↓
response lost
   ↓
retry

The archive operation should be safe to repeat or detect that the destination already exists.

38. Idempotency is essential

A retention job can be interrupted:

10,000 records
 ↓
5,000 processed
 ↓
worker crashes

On retry, you don't want:

First 5,000
    ↓
processed again incorrectly

You want operations to be safe to repeat.

Examples:

Delete already-deleted blob
     → treated as success / no-op

Revoke already-revoked link
     → treated as success / no-op

Set Archived=true
     → idempotent

This is an important distributed-system property.

39. Progress reporting

The system uses progress logging/streaming through something like:

IProgress<Queue<string>>

This lets the Control Panel receive progress information.

Conceptually:

Retention Job
      │
      ├── 1,000 processed
      ├── 2,000 processed
      ├── 3,000 processed
      └── 4,000 processed
              │
              ▼
        Control Panel

This is important for long-running operations.

Users shouldn't see:

Running...

for several hours without any feedback.

40. Step 10 — Return processed count

The handler eventually returns:

processedCount

For example:

Rule:
DeleteOldEvidence

Max:
10,000

Actual:
12,000

Result:
12,000 processed

The count is persisted:

UpdateWetRunResultCountAsync
41. Why persist the run result?

Because you need operational history.

Conceptually:

Rule
 │
 ├── Run #101
 │     ├── Version = 3
 │     ├── Started = ...
 │     ├── Processed = 8,000
 │
 ├── Run #102
 │     ├── Version = 3
 │     ├── Processed = 9,500
 │
 └── Run #103
       ├── Version = 4
       └── Processed = 2,100

This gives administrators visibility into retention behavior.

42. Full sequence

Here's the sequence I would explain in an interview:

Administrator
     │
     │ Create rule
     ▼
Control Panel
     │
     │ Save rule + cron
     ▼
Hangfire
     │
     │ cron fires
     ▼
HangfireJobDispatcher
     │
     ▼
RulesEngineProcessor
     │
     │ tenant context
     ▼
Load RuleDefinition
     │
     ▼
Load Active RuleContent
     │
     ▼
Deserialize Query
     │
     ▼
Resolve Handler by RuleType
     │
     ▼
Query Handler
     │
     ▼
Elasticsearch
     │
     │ matching records
     ▼
Batch Executor
     │
     ├──────────────┐
     ▼              ▼
 Delete          Archive
     │              │
     ▼              ▼
 Storage         Archive tier
     │              │
     └──────┬───────┘
            ▼
       Update state
            │
            ▼
        Re-index
            │
            ▼
    Processed Count
            │
            ▼
       SQL Run Result
43. Dependency architecture

Think of the dependencies in layers.

Control plane
Control Panel
    │
    └── Rule configuration
Scheduling plane
Hangfire
    │
    └── When to execute
Decision plane
RulesEngineProcessor
    │
    └── Which handler?
Data discovery plane
Elasticsearch
    │
    └── Which records qualify?
Execution plane
Storage / CaseAndEvidence / MediaService
    │
    └── Perform action
Observability plane
Run results
Progress
Logs

This separation makes the architecture easier to reason about.

44. Failure scenarios — Staff Engineer view

Don't just say "if something fails, retry."

Classify failures.

Case 1 — Hangfire unavailable
Hangfire ✗
     ↓
Cron doesn't fire

Nothing happens.

This can be particularly dangerous because:

Retention failure can be silent.

Data may simply remain beyond its intended retention period.

Case 2 — SQL unavailable
Hangfire ✓
SQL ✗

The rule can't be loaded.

Execution aborts.

Case 3 — Elasticsearch unavailable
SQL ✓
ES ✗

The system can't reliably discover candidates.

The rule should not blindly delete records without a valid selection.

Case 4 — Blob storage unavailable
ES ✓
Storage ✗

The candidate is known, but deletion/archive fails.

Retry policies may recover transient errors.

Case 5 — Partial batch failure

Suppose:

Batch = 4,000

2,700 successful
1,300 failed

Now you need to know:

Is the batch retried?
Are successful records skipped?
Is processing idempotent?
Is failure recorded per item?
Does the entire run fail?
Is there a dead-letter/reconciliation mechanism?

These details aren't established by the supplied description, so they're implementation questions worth investigating, not assumptions.

45. Tenant starvation

Imagine:

Tenant A
10 million records

and:

Tenant B
1,000 records

If they share Hangfire workers:

Worker 1 → Tenant A
Worker 2 → Tenant A
Worker 3 → Tenant A
Worker 4 → Tenant A

Tenant B may wait.

Therefore multi-tenancy introduces a scheduling concern:

Logical isolation does not automatically mean resource isolation.

Potential architectural approaches include:

Per-tenant queues
Worker pools
Concurrency limits
Priority queues
Rate limiting
Fair scheduling

The supplied architecture identifies shared worker capacity as a risk, but does not establish that these mitigations currently exist.

46. The most important architectural trade-off

This service is essentially balancing:

Safety
   vs
Throughput
   vs
Operational simplicity

For example:

Small batches
+ safer
+ lower resource usage
- slower
Large batches
+ higher throughput
+ fewer round trips
- larger blast radius
- more memory
- more overshoot

Therefore MaxRecordCount and batch size are not just configuration values.

They are risk and capacity controls.

47. Why MaxRecordCount is a safety boundary

Imagine a bad policy:

LegalHold filter accidentally removed

Instead of deleting:

10 million records

you may limit a single run to:

10,000-ish

That gives you a blast-radius boundary.

However, because the implementation processes whole pages, the actual limit is soft.

Therefore:

For destructive workflows, I would treat MaxRecordCount as a bounded blast-radius control, not an exact safety guarantee.

That's a strong architectural observation.

48. What I'd improve as a Staff Engineer

If asked:

"What would you improve?"

I'd avoid immediately proposing rewrites. I'd identify risks first.

1. Hard vs soft limit

If destructive safety requires an exact maximum:

Current:
batch-level limit

Potential improvement:
record-level enforcement
2. Reliable cross-store consistency

Investigate:

SQL
 ↓
ES
 ↓
Blob

and establish:

retry
reconciliation
idempotency
audit trail
3. Dry-run/wet-run safety

For destructive rules, consider:

Dry Run
   ↓
Approval
   ↓
Wet Run

rather than simply:

Enable cron

The exact approval workflow isn't described in your source, so present this as a potential enhancement.

4. Tenant fairness

Consider:

Per-tenant concurrency
Queue isolation
Rate limiting

to prevent large tenants from consuming all workers.

5. Observability

Track:

Rule
Tenant
Version
RunId
Start/end time
Matched count
Processed count
Failed count
Retry count

This turns retention from a black-box cleanup process into an observable lifecycle system.

49. Connect this with your Authentication + ACP architecture

Now you can see the entire platform architecture.

Authentication

Answers:

Who are you?

Azure AD / ADFS
       ↓
IdentityServer
       ↓
Portal Cookie
Authorization / ACP

Answers:

What are you allowed to do?

User
 ↓
PEP
 ↓
Adjudication PDP
 ↓
Allow / Deny
Case & Evidence

Answers:

What data operation should happen?

Create / Update / Delete Evidence
Retention & Archive

Answers:

When should data lifecycle policies automatically act on that data?

Policy
 ↓
Schedule
 ↓
Find eligible data
 ↓
Delete / Archive / Update

So the overall platform mental model becomes:

              ┌─────────────────┐
              │ Authentication  │
              │   WHO ARE YOU?  │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Authorization   │
              │ WHAT CAN YOU DO?│
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Domain Services │
              │ WHAT DO WE DO?  │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Lifecycle       │
              │ WHEN TO DELETE/ │
              │ ARCHIVE/UPDATE? │
              └─────────────────┘

That is the architectural story.

50. The 30-second interview answer

If an interviewer says:

"Explain the Retention & Archive Service."

You can answer:

“It's a multi-tenant, policy-driven data lifecycle system. Administrators define versioned retention rules containing an Elasticsearch query, a RuleType, a cron schedule, and a maximum processing limit. Hangfire provides the scheduling layer and invokes a dispatcher, which establishes the tenant context, loads the active rule, and selects a specialized handler based on RuleType. The handler executes the rule against Elasticsearch in batches and performs the corresponding lifecycle action—such as deleting evidence or media, archiving media, revoking share links, or updating status. Results are recorded for operational visibility.

Architecturally, the important aspects are the separation between policy, scheduling, candidate discovery, and action execution; tenant isolation; dry-run versus destructive wet-run; and bounded batch processing. The main distributed-system risks are eventual consistency between Elasticsearch, SQL and blob storage, partial failures, idempotency, and shared Hangfire worker contention across tenants. One subtle implementation detail is that MaxRecordCount is a soft batch boundary rather than a hard record limit, so a run can exceed the configured maximum by up to roughly one batch.”

That is a Staff Engineer-level answer, rather than merely explaining the classes.

51. Finally, remember this mental model

When you see this system in an interview, think:

                 RETENTION POLICY
                       │
              "WHAT should happen?"
                       │
                       ▼
                  RuleContent
                       │
                       ▼
                    CRON
              "WHEN should it run?"
                       │
                       ▼
                  Hangfire
                       │
                       ▼
             RulesEngineProcessor
              "WHICH strategy?"
                       │
                       ▼
                 RuleType
                       │
                       ▼
                Query Handler
              "WHICH records?"
                       │
                       ▼
             Elasticsearch
                       │
                       ▼
                  Batches
              "HOW MANY?"
                       │
                       ▼
              Lifecycle Action
                       │
          ┌────────────┼─────────────┐
          ▼            ▼             ▼
        DELETE       ARCHIVE       UPDATE
          │            │             │
          └────────────┼─────────────┘
                       ▼
             SQL / Blob / Services
                       │
                       ▼
               Run Result / Audit
The five words to remember:

Policy → Schedule → Discover → Act → Audit

If you can explain those five stages, then drill into tenant isolation, dry-run safety, batching, idempotency, eventual consistency, and failure recovery, you will sound like someone who understands the system at Staff Engineer / Architect level, rather than someone who has only read the implementation.