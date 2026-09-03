<html><head></head><body><h1>CCTV2 Inner Parallelization — Step-by-Step POC Design</h1><h2>1. Objective</h2><p>The objective is to convert the current <strong>sequential G64x processing model</strong> into a <strong>parallel processing model</strong>.</p><h3>Current Model</h3><pre><code class="language-text">G64x
  |
  +--&gt; G64-1 --&gt; CCTV2
  |
  +--&gt; G64-2 --&gt; CCTV2
  |
  +--&gt; G64-3 --&gt; CCTV2
  |
  +--&gt; ...
  |
  +--&gt; G64-N --&gt; CCTV2

Processing happens sequentially.
</code></pre><h3>Proposed Model</h3><pre><code class="language-text">                    G64x
                      |
                      v
               1. Discover Children
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        G64-1       G64-2       G64-3
          |           |           |
          v           v           v
       CCTV2       CCTV2       CCTV2
       Worker       Worker       Worker
          |           |           |
          +-----------+-----------+
                      |
                      v
               2. Fan-In / Aggregate
                      |
                      v
                Parent G64x Result
</code></pre><p>The fundamental idea is:</p><blockquote><p><strong>Split the G64x into individual G64 children, process those children concurrently, track every child against the parent, and complete the parent only after the required children have completed.</strong></p></blockquote><p>The existing CCTV repository already provides a natural split point through <code inline="">FindUniqueSourcesWithData()</code>, while CCTV2 is already a standalone process. Therefore, the primary architectural change is expected to be in <strong>orchestration</strong>, rather than inside CCTV2 itself.</p><h1>2. Architectural Ownership</h1><p>The ownership should remain clearly separated.</p>
Component | Responsibility
-- | --
CCTV | CCTV2 processing, decoding and G64 processing
MediaService | Media-processing integration and execution
MediaWorkflowService | Workflow/orchestration, fan-out/fan-in and state management
Worker | Execute individual CCTV2 processing jobs
Persistence | Store parent/child processing state
Queue | Distribute child processing work when required
Monitoring | Metrics, logs, tracing and alerts

<p>The key principle is:</p><blockquote><p><strong>Do not optimize only for maximum parallelism. Optimize for maximum safe throughput.</strong></p></blockquote><h1>26. Required for POC vs Production</h1><h2>Required for POC</h2><pre><code class="language-text">✓ G64x child discovery
✓ Parent/child relationship
✓ Parallel CCTV2 execution
✓ Configurable concurrency
✓ Child status
✓ Fan-in
✓ Parent completion
✓ Basic retry
✓ Idempotency
✓ Basic logging
✓ Performance comparison
</code></pre><h2>Recommended for Production</h2><pre><code class="language-text">✓ Durable queue
✓ Backpressure
✓ DLQ
✓ Distributed tracing
✓ Correlation IDs
✓ Circuit breaker
✓ Config-driven concurrency
✓ Horizontal worker scaling
✓ Priority queues
✓ Cancellation
✓ Graceful shutdown
✓ Versioning
✓ Feature flags
✓ Automated reconciliation
✓ Advanced monitoring
</code></pre><p>These production improvements align with the original design's recommended areas.</p><h1>27. Major Risks</h1><h2>Risk 1 — CPU Saturation</h2><p>Running many CCTV2 processes may saturate CPU.</p><pre><code class="language-text">More workers
     ↓
More CPU contention
     ↓
Lower throughput
</code></pre><h2>Risk 2 — Memory Pressure</h2><p>Each CCTV2 process may consume significant memory.</p><h2>Risk 3 — Storage/IO Bottleneck</h2><p>Multiple children reading/writing simultaneously may overload storage.</p><h2>Risk 4 — Network Bottleneck</h2><p>Parallel media operations may increase network bandwidth requirements.</p><h2>Risk 5 — Lost Completion</h2><p>A child may finish but its completion event may not reach the orchestrator.</p><h2>Risk 6 — Duplicate Processing</h2><p>Retries or duplicate messages may trigger the same child twice.</p><h2>Risk 7 — Parent/Child Inconsistency</h2><p>Parent state may become inconsistent with child state.</p><h2>Risk 8 — Excessive Concurrency</h2><p>Unlimited parallelism can make the system slower rather than faster.</p><h1>28. Success Criteria</h1><p>The POC is successful if it demonstrates:</p><pre><code class="language-text">✓ Multiple G64 children processed concurrently

✓ Parent → Child relationship maintained

✓ Every child is independently traceable

✓ Fan-in correctly determines completion

✓ Failed children can be retried independently

✓ Duplicate processing is prevented

✓ Parent completion is reliable

✓ Processing time improves over sequential processing

✓ Worker utilization improves

✓ No unacceptable increase in failure rate
</code></pre><p>These criteria directly reflect the definition of done for the proposed POC.</p><h1>29. Final Architecture Recommendation</h1><h3>Recommended POC</h3><pre><code class="language-text">                         +-------------+
                         |    G64x     |
                         +------+------+
                                |
                                v
                    +----------------------+
                    | Child Discovery      |
                    | FindUniqueSources... |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    | Parent/Child State   |
                    +----------+-----------+
                               |
                               v
                    +----------------------+
                    | Bounded Parallel     |
                    | Orchestrator         |
                    +----------+-----------+
                               |
                 +-------------+-------------+
                 |             |             |
                 v             v             v
              Worker-1      Worker-2      Worker-N
                 |             |             |
                 v             v             v
              CCTV2          CCTV2         CCTV2
                 |             |             |
                 +-------------+-------------+
                               |
                               v
                       +---------------+
                       |    Fan-In     |
                       +-------+-------+
                               |
                               v
                       +---------------+
                       | Parent Result |
                       +---------------+
</code></pre><h3>Components to Reuse</h3><p><strong>CCTV</strong></p><pre><code class="language-text">G64XContainer
FindUniqueSourcesWithData()
UniqueSource
CCTV2
ICommands
ICommandLineInterpreter
</code></pre><p>These are identified as existing repository capabilities.</p><p><strong>MediaService / MediaWorkflowService</strong></p><pre><code class="language-text">Existing process invocation
Existing worker infrastructure
Existing workflow infrastructure
Existing persistence
Existing retry mechanisms
</code></pre><p>These must be verified against the actual repositories before being classified as existing.</p><h3>Components to Add Only If Required</h3><pre><code class="language-text">ParentJob tracking
ChildJob tracking
Bounded concurrency
Fan-In coordinator
Idempotency enforcement
Reconciliation
</code></pre><h3>Architectural Decision</h3><p>The recommended direction is:</p><blockquote><p><strong>Keep CCTV2 unchanged as the media-processing engine. Reuse the existing G64x child-discovery capability. Introduce bounded parallel execution and explicit parent/child tracking in the orchestration layer. Start with the simplest POC possible, measure the real bottleneck, and only then decide whether a durable queue or workflow engine is justified.</strong></p></blockquote><p>This minimizes architectural disruption while preserving a clear path from a small POC to a production-scale distributed worker architecture.</p><h1>30. Architecture Review Board — Final Answers</h1><h3>1. Is Fan-Out/Fan-In the correct pattern?</h3><p><strong>Answer: CONDITIONALLY.</strong></p><p>For independent G64 children with parent-level completion, Fan-Out/Fan-In is conceptually correct.</p><p>However, for the initial POC, a <strong>bounded parallel loop</strong> may be simpler.</p><p>For large-scale production workloads, a <strong>queue/worker model</strong> may be more appropriate.</p><h3>2. Who should own orchestration?</h3><p><strong>Answer: MediaService / MediaWorkflowService, not CCTV.</strong></p><p>The exact owner between MediaService and MediaWorkflowService must be decided after inspecting both repositories.</p><h3>3. Should CCTV2 commands remain unchanged?</h3><p><strong>Recommended: YES.</strong></p><p>Treat CCTV2 as the processing unit and move parallelization into orchestration unless repository evidence shows otherwise.</p><h3>4. Where should G64x splitting happen?</h3><p>The existing CCTV capability already exposes:</p><pre><code class="language-text">FindUniqueSourcesWithData()
</code></pre><p>Therefore, reuse the existing split capability rather than inventing another mechanism.</p><h3>5. Is a queue required?</h3><p><strong>Not necessarily for the POC.</strong></p><p>A bounded parallel implementation should be evaluated first.</p><p>A queue becomes more valuable when:</p><pre><code class="language-text">Workload increases
      +
Workers become distributed
      +
Backpressure is required
      +
Durability is required
</code></pre><h3>6. What happens at hundreds/thousands of children?</h3><p>Do not process unlimited children simultaneously.</p><p>Use:</p><pre><code class="language-text">Concurrency Limit
       +
Backpressure
       +
Queue
       +
Horizontal Workers
</code></pre><p>The safe concurrency level must be established through performance testing.</p><h3>7. Are there ordering problems?</h3><p>If children are independently processable, strict processing order may not be necessary.</p><p>However, <strong>parent completion ordering must be deterministic</strong>.</p><h3>8. What if a completion event is lost?</h3><p>Use persistent child state plus reconciliation/timeout logic rather than relying exclusively on completion events.</p><h3>9. What happens after service restart?</h3><p>Parent/child state should be persisted so the orchestrator can recover and continue processing.</p><h3>10. What is the simplest production-ready architecture?</h3><pre><code class="language-text">G64x
 ↓
Child Discovery
 ↓
Persistent Parent/Child State
 ↓
Durable Queue
 ↓
Bounded Worker Pool
 ↓
CCTV2
 ↓
Child Status
 ↓
Fan-In
 ↓
Parent Completion
</code></pre><p>This provides a balance between <strong>simplicity, reliability, scalability and traceability</strong>.</p><hr><h2>One-Line Architecture Principle</h2><blockquote><p><strong>CCTV processes the media; the orchestration layer distributes the work; persistence tracks the parent/children; workers execute CCTV2; fan-in determines when the parent is complete.</strong></p></blockquote></body></html>