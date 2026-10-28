<html>
<body>
<!--StartFragment--><ol data-start="146" data-end="376"><li data-section-id="njrkd3" data-start="146" data-end="183"><strong data-start="149" data-end="183">What problem the system solves</strong><span aria-hidden="true" class="PDq2pG_selectionAnchor"></span>
</li>
<li data-section-id="1ig70v8" data-start="184" data-end="227">
<strong data-start="187" data-end="227">What each service is responsible for</strong>
</li>
<li data-section-id="1eiplu9" data-start="228" data-end="250">
<strong data-start="231" data-end="250">End-to-end flow</strong>
</li>
<li data-section-id="1v8o2s1" data-start="251" data-end="276">
<strong data-start="254" data-end="276">A concrete example</strong>
</li>
<li data-section-id="3wnmcc" data-start="277" data-end="313">
<strong data-start="280" data-end="313">Why the Buffer Service exists</strong>
</li>
<li data-section-id="skil2o" data-start="314" data-end="376">
<strong data-start="317" data-end="376">Failure, cancellation, duplicate, and restart scenarios</strong>
</li>
</ol>
<p data-start="378" data-end="448">Based strictly on your uploaded content, I would explain it like this:</p>
<h3 data-section-id="qbtj26" data-start="450" data-end="485">1. What is the overall purpose?</h3>
<p data-start="487" data-end="634">The system implements an <strong data-start="512" data-end="559">automatic workflow for case-related actions</strong>, such as automatically sharing a case when a particular case event occurs.</p>
<p data-start="636" data-end="648">For example:</p>
<blockquote data-start="650" data-end="835">
<p data-start="652" data-end="835">When a case becomes <strong data-start="672" data-end="698">“Ready for Disclosure”</strong>, automatically create a share with the <strong data-start="738" data-end="761">Prosecutor's Office</strong>, but give the officer <strong data-start="784" data-end="834">10 minutes to cancel or execute it immediately</strong>.</p>
</blockquote>
<p data-start="837" data-end="965">The important point is that the system does <strong data-start="881" data-end="919">not immediately execute the action</strong>. Instead, it goes through three major stages:</p>
<p data-start="967" data-end="1012"><strong data-start="967" data-end="1012">Detect → Decide → Wait → Execute → Report</strong></p>
<p data-start="1014" data-end="1260">The source architecture shows four logical areas: <strong data-start="1064" data-end="1222">Case &amp; Evidence as the event source, RequestService.Workflow as the rules engine, Buffer Service as the delay engine, and Case &amp; Evidence as the executor.</strong> <span class="contents" data-content-reference-start="1223" data-content-reference-end="1254"></span></p>
<hr data-start="1262" data-end="1265">
<h2 data-section-id="1sgs42k" data-start="1267" data-end="1305">2. Responsibility of each component</h2>
<h3 data-section-id="g5neqq" data-start="1307" data-end="1341">Case &amp; Evidence — Event Source</h3>
<p data-start="1343" data-end="1394">Case &amp; Evidence is responsible for the actual case.</p>
<p data-start="1396" data-end="1441">When something important happens—for example:</p>
<blockquote data-start="1443" data-end="1516">
<p data-start="1445" data-end="1516">Case #4471 changed from its previous status to <strong data-start="1492" data-end="1516">Ready for Disclosure</strong></p>
</blockquote>
<p data-start="1518" data-end="1578">Case &amp; Evidence publishes an event to <strong data-start="1556" data-end="1577">Azure Service Bus</strong>.</p>
<p data-start="1580" data-end="1644">It does <strong data-start="1588" data-end="1595">not</strong> decide whether an automated workflow should run.</p>
<p data-start="1646" data-end="1668">Think of it as saying:</p>
<blockquote data-start="1670" data-end="1727">
<p data-start="1672" data-end="1727">“Something happened. I'm notifying interested systems.”</p>
</blockquote>
<p data-start="1729" data-end="1860">The source describes this as Case &amp; Evidence announcing the case-status change and moving on. <span class="contents" data-content-reference-start="1817" data-content-reference-end="1848"></span></p>
<hr data-start="1862" data-end="1865">
<h3 data-section-id="u9efv4" data-start="1867" data-end="1909">RequestService.Workflow — Rules Engine</h3>
<p data-start="1911" data-end="1953">This service is responsible for answering:</p>
<blockquote data-start="1955" data-end="2016">
<p data-start="1957" data-end="2016"><strong data-start="1957" data-end="2016">“Should we perform an automated action for this event?”</strong></p>
</blockquote>
<p data-start="2018" data-end="2074">It receives the event and performs a sequence of checks:</p>
<p data-start="2076" data-end="2099"><strong data-start="2076" data-end="2099">1. Unwrap the event</strong></p>
<p data-start="2101" data-end="2152">Extract the actual domain event and shared context.</p>
<p data-start="2154" data-end="2175"><strong data-start="2154" data-end="2175">2. Find the alias</strong></p>
<p data-start="2177" data-end="2252">Determine whether this event type is associated with an automation trigger.</p>
<p data-start="2254" data-end="2288"><strong data-start="2254" data-end="2288">3. Find the configured trigger</strong></p>
<p data-start="2290" data-end="2365">Check whether an administrator has configured an automation for this event.</p>
<p data-start="2367" data-end="2396"><strong data-start="2367" data-end="2396">4. Enrich the information</strong></p>
<p data-start="2398" data-end="2456">Load the required case, request, and evidence information.</p>
<p data-start="2458" data-end="2482"><strong data-start="2458" data-end="2482">5. Evaluate the rule</strong></p>
<p data-start="2484" data-end="2554">Check whether the particular case satisfies the configured conditions.</p>
<p data-start="2556" data-end="2579"><strong data-start="2556" data-end="2579">6. Build the action</strong></p>
<p data-start="2581" data-end="2627">If the rule matches, create a <code data-start="2611" data-end="2626">TriggerAction</code>.</p>
<p data-start="2629" data-end="2661"><strong data-start="2629" data-end="2661">7. Add buffering information</strong></p>
<p data-start="2663" data-end="2730">Wrap it in a <code data-start="2676" data-end="2697">BufferActionTrigger</code>, including the configured delay.</p>
<p data-start="2732" data-end="2764"><strong data-start="2732" data-end="2764">8. Send it to Buffer Service</strong></p>
<p data-start="2766" data-end="2872">At this point, RequestService.Workflow's responsibility is complete. <span class="contents" data-content-reference-start="2823" data-content-reference-end="2853"></span></p>
<p data-start="2874" data-end="2915">A useful way to remember this service is:</p>
<blockquote data-start="2917" data-end="3009">
<p data-start="2919" data-end="3009"><strong data-start="2919" data-end="3009">RequestService.Workflow decides WHAT should happen and WHEN it should become eligible.</strong></p>
</blockquote>
<p data-start="3011" data-end="3054">It does <strong data-start="3019" data-end="3053">not actually perform the share</strong>.</p>
<hr data-start="3056" data-end="3059">
<h1 data-section-id="rmjcnz" data-start="3061" data-end="3099">3. Buffer Service — The Waiting Room</h1>
<p data-start="3101" data-end="3147">This is the most important part to understand.</p>
<p data-start="3149" data-end="3242">The Buffer Service provides a <strong data-start="3179" data-end="3241">safe waiting period before an automated action is executed</strong>.</p>
<p data-start="3244" data-end="3256">For example:</p>
<pre class="overflow-visible! px-0!" data-start="3258" data-end="3504"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Automatic Share Requested
          │
          ▼
     Buffer Service
          │
      Wait 10 min
          │
    ┌─────┼─────┐
    ▼     ▼     ▼
 Cancel  Skip  Timer ends
    │     │     │
    ▼     ▼     ▼
   Stop  Execute Execute</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="3506" data-end="3563">When Buffer Service receives a <code data-start="3537" data-end="3558">BufferActionTrigger</code>, it:</p>
<ol data-start="3565" data-end="3825">
<li data-section-id="52uisp" data-start="3565" data-end="3590">
Validates the request.
</li>
<li data-section-id="2saoaq" data-start="3591" data-end="3638">
Ensures the minimum delay is <strong data-start="3623" data-end="3637">10 minutes</strong>.
</li>
<li data-section-id="117a74y" data-start="3639" data-end="3668">
Stores the pending action.
</li>
<li data-section-id="1fnhaa3" data-start="3669" data-end="3701">
Performs duplicate detection.
</li>
<li data-section-id="1xx91sc" data-start="3702" data-end="3728">
Starts a durable timer.
</li>
<li data-section-id="1pmxv35" data-start="3729" data-end="3825">
Waits for either:
<ul data-start="3753" data-end="3825">
<li data-section-id="141jw2b" data-start="3753" data-end="3768">
cancellation,
</li>
<li data-section-id="suaec4" data-start="3772" data-end="3802">
immediate execution/skip, or
</li>
<li data-section-id="1tkan1m" data-start="3806" data-end="3825">
timer expiration.
</li>
</ul>
</li>
</ol>
<p data-start="3827" data-end="4032">The source specifically describes storing <code data-start="3869" data-end="3885">BufferedAction</code>, deduplicating using the action/case trigger ID, and using Durable Functions for timer/cancel/skip behavior. <span class="contents" data-content-reference-start="3976" data-content-reference-end="4007"></span></p>
<h3 data-section-id="12alki2" data-start="4034" data-end="4058">Why do we need this?</h3>
<p data-start="4060" data-end="4097">Because automation can make mistakes.</p>
<p data-start="4099" data-end="4167">Suppose Sarah accidentally marks a case as <strong data-start="4142" data-end="4166">Ready for Disclosure</strong>.</p>
<p data-start="4169" data-end="4192">Without Buffer Service:</p>
<pre class="overflow-visible! px-0!" data-start="4194" data-end="4275"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Status changed
     ↓
Rule matched
     ↓
Share immediately created ❌</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4277" data-end="4297">With Buffer Service:</p>
<pre class="overflow-visible! px-0!" data-start="4299" data-end="4445"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Status changed
     ↓
Rule matched
     ↓
Share scheduled
     ↓
10-minute safety window
     ↓
Human can cancel
     ↓
Share executes</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="4447" data-end="4528">So the Buffer Service is effectively a <strong data-start="4486" data-end="4527">human safety window around automation</strong>.</p>
<hr data-start="4530" data-end="4533">
<h1 data-section-id="g1hxv3" data-start="4535" data-end="4567">4. The three possible outcomes</h1>
<p data-start="4569" data-end="4628">During the 10-minute window, there are three possibilities.</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Officer action | Result
-- | --
Does nothing | Action executes automatically after 10 minutes
Cancels | Action is abandoned
Clicks “Share Now” | Waiting period is skipped and action executes immediately

</div></div>
<p data-start="4852" data-end="4939">This is explicitly described in the example flow. <span class="contents" data-content-reference-start="4877" data-content-reference-end="4908"></span></p>
<hr data-start="4941" data-end="4944">
<h1 data-section-id="tbcsz5" data-start="4946" data-end="4984">5. Case &amp; Evidence — Action Executor</h1>
<p data-start="4986" data-end="5082">Once Buffer Service decides that the action can proceed, it publishes a <code data-start="5058" data-end="5081">BufferTriggeredAction</code>.</p>
<p data-start="5084" data-end="5175">Case &amp; Evidence receives it and becomes responsible for <strong data-start="5140" data-end="5174">actually performing the action</strong>.</p>
<p data-start="5177" data-end="5189">For example:</p>
<pre class="overflow-visible! px-0!" data-start="5191" data-end="5418"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>BufferTriggeredAction
        │
        ▼
BufferTriggeredActionHandler
        │
        ▼
Check ActionName
        │
        ├── ShareCreate → CreateShareAction
        │
        └── ShareUpdate → UpdateShareAction</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5420" data-end="5487">It then creates or updates the share and associated evidence items.</p>
<p data-start="5489" data-end="5552">After completion, it reports the result back to Buffer Service:</p>
<pre class="overflow-visible! px-0!" data-start="5554" data-end="5590"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Completed
Failed
Skipped</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5592" data-end="5724">The source architecture describes this executor flow and status update back to the Buffer API. <span class="contents" data-content-reference-start="5656" data-content-reference-end="5687"></span></p>
<hr data-start="5726" data-end="5729">
<h1 data-section-id="zast8e" data-start="5731" data-end="5760">6. Complete end-to-end flow</h1>
<p data-start="5762" data-end="5790">Putting everything together:</p>
<pre class="overflow-visible! px-0!" data-start="5792" data-end="7766"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>┌──────────────────────┐
│   CASE &amp; EVIDENCE    │
│                      │
│ Case status changes  │
└──────────┬───────────┘
           │
           │ Domain Event
           ▼
┌──────────────────────┐
│    SERVICE BUS       │
│ Investigate Events   │
└──────────┬───────────┘
           │
           ▼
┌────────────────────────────┐
│ REQUESTSERVICE.WORKFLOW    │
│                            │
│ Unwrap event               │
│      ↓                     │
│ Alias lookup               │
│      ↓                     │
│ Trigger lookup             │
│      ↓                     │
│ Enrich case/request/data   │
│      ↓                     │
│ Evaluate rule              │
│      ↓                     │
│ Build action               │
│      ↓                     │
│ Add delay                  │
└────────────┬───────────────┘
             │
             │ BufferActionTrigger
             ▼
┌────────────────────────────┐
│       BUFFER SERVICE       │
│                            │
│ Validate                   │
│      ↓                     │
│ Store pending action       │
│      ↓                     │
│ Check duplicates           │
│      ↓                     │
│ Start durable timer        │
│                            │
│  ┌────────┬──────────┐     │
│  │ Cancel │ Share Now│     │
│  └────────┴──────────┘     │
│          OR                │
│       Timer Ends           │
└────────────┬───────────────┘
             │
             │ BufferTriggeredAction
             ▼
┌────────────────────────────┐
│    CASE &amp; EVIDENCE         │
│       EXECUTOR             │
│                            │
│ Execute ShareCreate        │
│        or                  │
│ Execute ShareUpdate        │
└────────────┬───────────────┘
             │
             │ Completed / Failed / Skip
             ▼
┌────────────────────────────┐
│       BUFFER SERVICE       │
│                            │
│ Update final status        │
└────────────────────────────┘</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7768" data-end="7875">This matches the architecture and the detailed example in the source. <span class="contents" data-content-reference-start="7801" data-content-reference-end="7830"></span></p>
<hr data-start="7877" data-end="7880">
<h1 data-section-id="12ssuwr" data-start="7882" data-end="7915">7. Concrete example: Case #4471</h1>
<p data-start="7917" data-end="7956">Let's make the entire flow very simple.</p>
<h3 data-section-id="k34kmu" data-start="7958" data-end="7975">Configuration</h3>
<p data-start="7977" data-end="8016">An administrator previously configured:</p>
<blockquote data-start="8018" data-end="8162">
<p data-start="8020" data-end="8162"><strong data-start="8020" data-end="8029">When:</strong> Case becomes <code data-start="8043" data-end="8065">Ready for Disclosure</code><br data-start="8065" data-end="8068">
<strong data-start="8070" data-end="8081">Action:</strong> <code data-start="8082" data-end="8095">ShareCreate</code><br data-start="8095" data-end="8098">
<strong data-start="8100" data-end="8116">Destination:</strong> Prosecutor's Office<br data-start="8136" data-end="8139">
<strong data-start="8141" data-end="8151">Delay:</strong> 10 minutes</p>
</blockquote>
<p data-start="8164" data-end="8268">This configuration sits idle until the relevant case event occurs. <span class="contents" data-content-reference-start="8186" data-content-reference-end="8217"></span></p>
<h3 data-section-id="1m1sa8f" data-start="8270" data-end="8284">At runtime</h3>
<p data-start="8286" data-end="8311"><strong data-start="8286" data-end="8311">Step 1 — Event occurs</strong></p>
<p data-start="8313" data-end="8349">Detective Sarah marks Case #4471 as:</p>
<p data-start="8351" data-end="8373"><code data-start="8351" data-end="8373">Ready for Disclosure</code></p>
<p data-start="8375" data-end="8411">Case &amp; Evidence publishes the event.</p>
<p data-start="8413" data-end="8441"><strong data-start="8413" data-end="8441">Step 2 — Rule evaluation</strong></p>
<p data-start="8443" data-end="8501">RequestService.Workflow receives the event and determines:</p>
<pre class="overflow-visible! px-0!" data-start="8503" data-end="8631"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Is this an event I understand?     YES
Is there a rule for this event?    YES
Does Case #4471 satisfy the rule?  YES</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8633" data-end="8643">Therefore:</p>
<blockquote data-start="8645" data-end="8698">
<p data-start="8647" data-end="8698">Create a ShareCreate action with a 10-minute delay.</p>
</blockquote>
<p data-start="8700" data-end="8719"><strong data-start="8700" data-end="8719">Step 3 — Buffer</strong></p>
<p data-start="8721" data-end="8743">Buffer Service stores:</p>
<pre class="overflow-visible! px-0!" data-start="8745" data-end="8841"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Case:       #4471
Action:     ShareCreate
Status:     Pending
Delay:      10 minutes</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8843" data-end="8930">It also checks that another ShareCreate action for the same case isn't already waiting.</p>
<p data-start="8932" data-end="8959"><strong data-start="8932" data-end="8959">Step 4 — Waiting period</strong></p>
<p data-start="8961" data-end="8989">Sarah now has three choices:</p>
<pre class="overflow-visible! px-0!" data-start="8991" data-end="9124"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Cancel       → Nothing happens

Share Now    → Share executes immediately

Do nothing   → Share executes after 10 minutes</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9126" data-end="9148"><strong data-start="9126" data-end="9148">Step 5 — Execution</strong></p>
<p data-start="9150" data-end="9203">After 10 minutes, Buffer Service releases the action.</p>
<p data-start="9205" data-end="9230">Case &amp; Evidence executes:</p>
<p data-start="9232" data-end="9252"><code data-start="9232" data-end="9252">ShareCreate(#4471)</code></p>
<p data-start="9254" data-end="9382">The action is recorded as being performed by the <strong data-start="9303" data-end="9313">System</strong> user because it was automated. <span class="contents" data-content-reference-start="9294" data-content-reference-end="9325"></span></p>
<p data-start="9384" data-end="9407"><strong data-start="9384" data-end="9407">Step 6 — Completion</strong></p>
<p data-start="9409" data-end="9433">Case &amp; Evidence reports:</p>
<p data-start="9435" data-end="9460"><code data-start="9435" data-end="9460">ShareCreate → Completed</code></p>
<p data-start="9462" data-end="9534">Buffer Service updates the action's status and the workflow is complete.</p>
<hr data-start="9536" data-end="9539">
<h1 data-section-id="por45x" data-start="9541" data-end="9576">8. Why Buffer Service is valuable</h1>
<p data-start="9578" data-end="9630">The five main benefits can be explained very simply:</p>
<h3 data-section-id="1d0vhgp" data-start="9632" data-end="9646">🛡️ Safety</h3>
<p data-start="9647" data-end="9770">Automation doesn't immediately perform a potentially important action. A human gets a <strong data-start="9733" data-end="9769">10-minute opportunity to stop it</strong>.</p>
<h3 data-section-id="1fuagrv" data-start="9772" data-end="9799">🚫 No duplicate actions</h3>
<p data-start="9800" data-end="9906">The system checks whether the same action is already pending for the case, preventing duplicate execution.</p>
<h3 data-section-id="1llfv84" data-start="9908" data-end="9926">🔁 Consistency</h3>
<p data-start="9927" data-end="10002">The same configured rule is evaluated and executed consistently every time.</p>
<h3 data-section-id="kiyejp" data-start="10004" data-end="10025">📝 Accountability</h3>
<p data-start="10026" data-end="10131">Automated actions are recorded as performed by <strong data-start="10073" data-end="10083">System</strong>, making it clear that the action was automated.</p>
<h3 data-section-id="1kl9r7l" data-start="10133" data-end="10151">💪 Reliability</h3>
<p data-start="10152" data-end="10324">The pending action and timer are durable. Even if a server restarts during the waiting period, the pending workflow isn't simply lost. <span class="contents" data-content-reference-start="10225" data-content-reference-end="10256"></span></p>
<hr data-start="10326" data-end="10329">
<h2 data-section-id="1hf8ss4" data-start="10331" data-end="10414">9. The easiest way to explain the architecture in an interview/design discussion</h2>
<p data-start="10416" data-end="10471">I would summarize it in <strong data-start="10440" data-end="10470">one sentence per component</strong>:</p>
<blockquote data-start="10473" data-end="10517">
<p data-start="10475" data-end="10517"><strong data-start="10475" data-end="10495">Case &amp; Evidence:</strong> “Something happened.”</p>
</blockquote>
<blockquote data-start="10519" data-end="10589">
<p data-start="10521" data-end="10589"><strong data-start="10521" data-end="10549">RequestService.Workflow:</strong> “Should we do something because of it?”</p>
</blockquote>
<blockquote data-start="10591" data-end="10694">
<p data-start="10593" data-end="10694"><strong data-start="10593" data-end="10612">Buffer Service:</strong> “Let's wait before doing it, while allowing cancellation or immediate execution.”</p>
</blockquote>
<blockquote data-start="10696" data-end="10767">
<p data-start="10698" data-end="10767"><strong data-start="10698" data-end="10727">Case &amp; Evidence Executor:</strong> “Now I'll actually perform the action.”</p>
</blockquote>
<blockquote data-start="10769" data-end="10832">
<p data-start="10771" data-end="10832"><strong data-start="10771" data-end="10790">Buffer Service:</strong> “Tell me whether it succeeded or failed.”</p>
</blockquote>
<p data-start="10834" data-end="10860">So the overall pattern is:</p>
<p data-start="10862" data-end="10948"><strong data-start="10862" data-end="10948">Event → Rule Evaluation → Delayed Action → Human Intervention → Execution → Status</strong></p>
<p data-start="10950" data-end="11037" data-is-last-node="" data-is-only-node="">That is the core idea behind the entire design</p><!--EndFragment-->
</body>
</html>


###---------Interview Ready--------

Here is how you can explain Azure Durable Functions in your Buffer Service architecture during a Solution Architect or Senior .NET Engineer interview.

## 1. Interview-ready explanation

“ In our Buffer Service architecture, we used Azure Durable Functions to orchestrate delayed actions reliably. When a case-related event arrived, the workflow determined whether an action needed to be delayed before execution.

For example, if an action had a ten-minute buffer period, Durable Functions could start a durable timer rather than blocking a thread with `Task.Delay()`. During that period, the workflow could also respond to an external event, such as a cancellation request or a request to execute immediately.

Once the timer expired, or an authorized immediate-execution request arrived, the orchestration proceeded to execute the action. If cancellation was received, it could terminate the pending action according to the workflow rules.

The key benefit was that Durable Functions provided persisted orchestration state, durable timers, and recovery capabilities, making long-running workflows easier to manage than implementing the delay with an in-memory timer.”

## 2. How the workflow works

\#chatgpt-mermaid-\_r_14s\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_14s\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_14s\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_14s\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_14s\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_14s\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_14s\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_14s\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_14s\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_14s\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_14s\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_14s\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_14s\_ p{margin:0;}#chatgpt-mermaid-\_r_14s\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_14s\_ .label text,#chatgpt-mermaid-\_r_14s\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ .node rect,#chatgpt-mermaid-\_r_14s\_ .node circle,#chatgpt-mermaid-\_r_14s\_ .node ellipse,#chatgpt-mermaid-\_r_14s\_ .node polygon,#chatgpt-mermaid-\_r_14s\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ .rough-node .label text,#chatgpt-mermaid-\_r_14s\_ .node .label text,#chatgpt-mermaid-\_r_14s\_ .image-shape .label,#chatgpt-mermaid-\_r_14s\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_14s\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ .rough-node .label,#chatgpt-mermaid-\_r_14s\_ .node .label,#chatgpt-mermaid-\_r_14s\_ .image-shape .label,#chatgpt-mermaid-\_r_14s\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_14s\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_14s\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_14s\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_14s\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_14s\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_14s\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_14s\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_14s\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_14s\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_14s\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_14s\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_14s\_ .icon-shape,#chatgpt-mermaid-\_r_14s\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_14s\_ .icon-shape p,#chatgpt-mermaid-\_r_14s\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_14s\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_14s\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_14s\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_14s\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_14s\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_14s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_14s\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_14s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_14s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14s\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_14s\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_14s\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_14s\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_14s\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_14s\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_14s\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ .node rect,#chatgpt-mermaid-\_r_14s\_ .node circle,#chatgpt-mermaid-\_r_14s\_ .node ellipse,#chatgpt-mermaid-\_r_14s\_ .node polygon,#chatgpt-mermaid-\_r_14s\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_14s\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_14s\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_14s\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_14s\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_14s\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Case Event ReceivedStart Durable OrchestrationWait for Timer or ExternalEventExecute ActionTimer expiresExecute Now