<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is a <strong>simpler, more structured, and easy-to-explain version</strong>. I’ve kept the technical meaning and terminology, but made it sound like something you can confidently explain in a design discussion or KT session.</p><h1>VINNIE ↔ Penfold: How Sniffing, Probing, and Converting Work Together</h1><p>The easiest way to understand VINNIE and Penfold is to think of the process as a <strong>staged handshake</strong>.</p><p>VINNIE does not simply call Penfold once and ask it to convert a file.</p><p>Instead, the request goes through multiple stages:</p><pre><code class="language-text">File
  ↓
Sniffing
  ↓
"Which decoder could handle this?"
  ↓
Static Probe
  ↓
"Can this decoder actually parse the file?"
  ↓
Timed Probe / Metadata
  ↓
"Give me frame/sample timing if required"
  ↓
Conversion
  ↓
"Now create the final MP4"</code></pre><p>The important idea is:</p><blockquote><p><strong>Each stage has a different responsibility, and each stage has a different failure behavior.</strong></p></blockquote><hr><h2>1. The Three-Phase Decoder Contract</h2><p>Every <code inline="">IDecoder</code> implements three main operations:</p><pre><code class="language-text">1. ProbeStaticMetadata()
2. ProbeTimedMetadata()
3. ConvertData()</code></pre><p>Think of them like this:</p>
Phase | Simple meaning | Failure
-- | -- | --
ProbeStaticMetadata | Can I handle this file, and what does it contain? | null
ProbeTimedMetadata | Give me frame/sample timing | false
ConvertData | Actually create the output | null

<h3>Phase 1 — ProbeStaticMetadata</h3><p>This is the <strong>most important acceptance stage</strong>.</p><p>The decoder answers:</p><blockquote><p><strong>"Can I actually understand and handle this file?"</strong></p></blockquote><p>It checks the file structure and extracts information such as:</p><ul><li><p>Video streams</p></li><li><p>Audio streams</p></li><li><p>Camera/channel information</p></li><li><p>Codec information</p></li><li><p>Metadata</p></li><li><p>Other format-specific information</p></li></ul><p>If the decoder cannot understand the file, it returns:</p><pre><code class="language-text">null</code></pre><p>That means:</p><blockquote><p><strong>"I cannot handle this file. Let another decoder try."</strong></p></blockquote><p>If it successfully returns a result, VINNIE considers that decoder to be the accepted decoder for that claim.</p><p>For ExacqVision, this is where the decoder performs the expensive structural parsing of the EXE, index, PSM, XML, etc.</p><p><strong>Important:</strong> this phase may create extracted resources such as temporary <code inline="">.ps</code> and <code inline="">.wav</code> files. Those resources are then reused by the conversion phase.</p><hr><h1>2. Phase 2 — ProbeTimedMetadata</h1><p>This phase is about <strong>timing information</strong>.</p><p>The decoder can be asked to provide:</p><ul><li><p>Frame timestamps</p></li><li><p>Sample timestamps</p></li><li><p>Other per-frame/per-sample timing information</p></li></ul><p>Instead of returning a large result, it uses a <strong>callback/delegate</strong> to send timing information back.</p><p>The important contract is:</p><blockquote><p><strong>This phase must be safe to interrupt.</strong></p></blockquote><p>It should not reserve persistent resources because the caller may terminate the operation while it is running.</p><p>Also, the interface does <strong>not guarantee that this phase always runs before <code inline="">ConvertData()</code></strong>.</p><p>So decoder implementations should not assume:</p><pre><code class="language-text">ProbeStaticMetadata
       ↓
ProbeTimedMetadata
       ↓
ConvertData</code></pre><p>is always the execution order.</p><p>The only safe assumption is that <code inline="">ProbeStaticMetadata</code> must succeed before conversion.</p><hr><h1>3. Phase 3 — ConvertData</h1><p>This is where the decoder says:</p><blockquote><p><strong>"Now actually convert the media and produce the output."</strong></p></blockquote><p>For ExacqVision, the conversion phase does <strong>not need to parse and extract the EXE again</strong>.</p><p>Instead, it reuses the resources created during <code inline="">ProbeStaticMetadata</code>.</p><p>For example:</p><pre><code class="language-text">ProbeStaticMetadata
       ↓
Extract EXE
       ↓
Camera1.ps
Camera2.ps
Camera1.wav
       ↓
ConvertData
       ↓
Reuse those files
       ↓
MP4</code></pre><p>This is important because otherwise the application would unnecessarily parse and extract the same EXE twice.</p><hr><h1>4. Where Does Sniffing Come In?</h1><p>This is one of the most important concepts.</p><p><strong>Sniffing and probing are not the same thing.</strong></p><p>They are two different levels of validation.</p><h3>Sniffing = Cheap Candidate Selection</h3><p>VINNIE's sniffer asks:</p><blockquote><p><strong>"Does this file look like something this decoder might understand?"</strong></p></blockquote><p>It can use things like:</p><ul><li><p>File extension</p></li><li><p>Magic/signature bytes</p></li><li><p>File structure</p></li><li><p>Directory structure</p></li><li><p>Other lightweight checks</p></li></ul><p>The sniffer does <strong>not necessarily fully parse the format</strong>.</p><p>Instead, it creates a <code inline="">SniffResult</code> saying:</p><blockquote><p>"Decoder X should try File Y."</p></blockquote><p>So sniffing is basically a <strong>candidate selection mechanism</strong>.</p><hr><h1>5. Probing = Real Validation</h1><p>After sniffing identifies a candidate, the actual decoder gets a chance to inspect the file.</p><p>The decoder asks:</p><blockquote><p><strong>"Can I really parse this file successfully?"</strong></p></blockquote><p>For ExacqVision, this means doing the full parsing:</p><pre><code class="language-text">EXE / PE
   ↓
ExacqDataHeader
   ↓
Index
   ↓
Camera information
   ↓
MPEG / PSM
   ↓
XML
   ↓
Extracted media</code></pre><p>If parsing succeeds:</p><pre><code class="language-text">ProbeStaticMetadata() → result</code></pre><p>If parsing fails:</p><pre><code class="language-text">ProbeStaticMetadata() → null</code></pre><p>So the easiest way to remember the difference is:</p><blockquote><p><strong>Sniffer = "It looks like my format."</strong><br><strong>Decoder Probe = "I successfully parsed your format."</strong></p></blockquote><hr><h1>6. Why Do We Need Both Sniffing and Probing?</h1><p>Because VINNIE may support <strong>many different decoders</strong>.</p><p>Imagine we have:</p><pre><code class="language-text">                    Input File
                        │
                        ▼
                  ┌───────────┐
                  │  Sniffing │
                  └─────┬─────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
       Penfold      CCTVClassic     FFmpeg
       Candidate      Candidate     Candidate
          │
          ▼
       Penfold Probe
          │
      ┌───┴───┐
      │       │
    Pass    Fail
      │       │
      ▼       ▼
   Convert   Try next</code></pre><p>Without sniffing, VINNIE might have to fully parse the file with every decoder.</p><p>That would be expensive.</p><p>Instead:</p><h3>Sniffing narrows the search.</h3><h3>Probing confirms the answer.</h3><p>This gives us a <strong>two-tier selection mechanism</strong>:</p><pre><code class="language-text">Sniffing
Cheap + heuristic
       ↓
Probing
Expensive + authoritative</code></pre><hr><h1>7. How VINNIE Actually Drives Penfold</h1><p>The flow can be understood in four steps.</p><h3>Step 1 — VINNIE performs sniffing</h3><p>VINNIE's <code inline="">SnifferManager</code> runs the available sniffers.</p><p>The sniffer creates claims such as:</p><pre><code class="language-text">"Penfold.ExacqVision should try this file."</code></pre><p>The claim also contains the files that should be passed to that decoder.</p><p>For a single-file decoder, that normally means one file per claim.</p><p>For a multi-file decoder, the claim can contain linked files.</p><hr><h3>Step 2 — VINNIE sends the claim to the Fallback Driver</h3><p>The <code inline="">FallbackDriver</code> is the bridge between VINNIE and Penfold.</p><p>Conceptually:</p><pre><code class="language-text">VINNIE
   ↓
FallbackDriver
   ↓
Penfold
   ↓
Selected Decoder</code></pre><p>The driver also handles things such as:</p><ul><li><p>Initialization</p></li><li><p>Decoder selection</p></li><li><p>Decoder-specific settings</p></li><li><p>Calling the Penfold process/API</p></li></ul><hr><h3>Step 3 — Penfold resolves the decoder</h3><p>Penfold receives the decoder ID/GUID.</p><p>It finds the actual <code inline="">IDecoder</code> implementation.</p><p>For example:</p><pre><code class="language-text">Decoder ID
    ↓
Penfold
    ↓
ExacqVisionDecoder</code></pre><p>Then it calls:</p><pre><code class="language-text">ProbeStaticMetadata(policy)</code></pre><hr><h3>Step 4 — The decoder accepts or rejects the file</h3><p>If the decoder returns <code inline="">null</code>:</p><pre><code class="language-text">ExacqVisionDecoder
        ↓
      null
        ↓
"Not my format"
        ↓
VINNIE tries next candidate</code></pre><p>If the decoder returns a valid <code inline="">FFProbeOutput</code>:</p><pre><code class="language-text">ExacqVisionDecoder
        ↓
FFProbeOutput
        ↓
"Accepted"
        ↓
Conversion can continue</code></pre><p>VINNIE also records which decoder successfully handled the file. This is why the resulting metadata can identify the specific Penfold decoder rather than simply saying generic FFmpeg was used.</p><hr><h1>8. What Happens When the Probe Fails?</h1><p>This is an important architectural feature.</p><p>Suppose the sniffer says:</p><pre><code class="language-text">"This might be ExacqVision."</code></pre><p>But the actual Exacq decoder tries to parse it and discovers that the structure is invalid.</p><p>Then:</p><pre><code class="language-text">ProbeStaticMetadata()
        ↓
       null
        ↓
Exacq decoder rejects file
        ↓
VINNIE tries next candidate</code></pre><p>For example:</p><pre><code class="language-text">Penfold / ExacqVision
        ↓
      Failed
        ↓
CCTVClassic
        ↓
      Failed
        ↓
FFmpeg
        ↓
    Try conversion</code></pre><p>Therefore, <strong>one incorrect candidate does not cause the entire conversion to fail immediately.</strong></p><hr><h1>9. Why Does <code inline="">null</code> Matter So Much?</h1><p>The decoder uses <strong>return values for normal rejection</strong>, rather than throwing exceptions.</p><p>For example:</p><pre><code class="language-text">ProbeStaticMetadata()
        ↓
      null</code></pre><p>means:</p><blockquote><p>"I am not responsible for this file."</p></blockquote><p>This is different from:</p><blockquote><p>"The application crashed."</p></blockquote><p>This design allows VINNIE to continue trying other decoders.</p><p>So:</p><pre><code class="language-text">null / false
      ↓
Normal decoder rejection
      ↓
Try another candidate</code></pre><p>rather than:</p><pre><code class="language-text">Exception
      ↓
Entire pipeline fails</code></pre><p>This is a key reason the fallback architecture works cleanly across many decoders.</p><hr><h1>10. Why the Three-Phase Design Is Important</h1><p>There are several architectural benefits.</p><h3>1. Cheap rejection happens early</h3><p>We don't want to start FFmpeg conversion for a file that isn't even supported.</p><p>The process is:</p><pre><code class="language-text">Cheap sniff
    ↓
Moderate-cost probe
    ↓
Expensive conversion</code></pre><p>So expensive processing happens only after the decoder has accepted the file.</p><hr><h3>2. Resources are created only during static probing</h3><p>For ExacqVision, static probing can create:</p><pre><code class="language-text">.ps
.wav</code></pre><p>files.</p><p>Those resources are then reused during conversion.</p><p>Therefore:</p><pre><code class="language-text">Probe
  ↓
Create resources
  ↓
Store resource location
  ↓
Convert
  ↓
Reuse resources
  ↓
Cleanup</code></pre><p>This avoids doing the same extraction work twice.</p><hr><h3>3. Timed probing must remain interruptible</h3><p><code inline="">ProbeTimedMetadata</code> is different because it may process a large amount of frame-level information.</p><p>Therefore, it should not hold onto persistent resources.</p><p>This allows CCTV2 to terminate the operation safely if required.</p><hr><h3>4. Phase 2 and Phase 3 are independent</h3><p>The interface does not guarantee:</p><pre><code class="language-text">ProbeTimedMetadata()</code></pre><p>will always happen before:</p><pre><code class="language-text">ConvertData()</code></pre><p>Therefore, decoder implementations must not depend on that ordering.</p><p>The important dependency is:</p><pre><code class="language-text">ProbeStaticMetadata()
        ↓
must succeed
        ↓
ConvertData()</code></pre><hr><h1>11. Complete VINNIE → Penfold Flow</h1><p>Here is the easiest architecture diagram to remember:</p><pre><code class="language-text">                     INPUT FILE
                         │
                         ▼
                ┌────────────────┐
                │    VINNIE      │
                │   Sniffing     │
                └───────┬────────┘
                        │
                 Candidate Claims
                        │
                        ▼
              ┌──────────────────┐
              │  FallbackDriver  │
              └────────┬─────────┘
                       │
                       ▼
                 ┌───────────┐
                 │  Penfold  │
                 └─────┬─────┘
                       │
                       ▼
            ┌──────────────────────┐
            │ Selected IDecoder    │
            │ ExacqVisionDecoder   │
            └──────────┬───────────┘
                       │
                       ▼
             ProbeStaticMetadata
                       │
                ┌──────┴──────┐
                │             │
              Fail           Pass
                │             │
                ▼             ▼
          Return null      FFProbeOutput
                │             │
                ▼             ├───────────────┐
        Try next decoder      │               │
                              ▼               ▼
                    ProbeTimedMetadata   ConvertData
                         (if needed)          │
                                              ▼
                                        Remux / Transcode
                                              │
                                              ▼
                                            MP4</code></pre><hr><h1>12. Simple Interview / KT Explanation</h1><p>If someone asks you:</p><p><strong>"How do VINNIE and Penfold interact?"</strong></p><p>You can explain it like this:</p><blockquote><p><strong>"VINNIE and Penfold work together through a staged decoder architecture. First, VINNIE uses sniffers to cheaply identify which decoders are possible candidates. The sniffer doesn't fully validate the format; it only says which decoder should try the file.</strong></p><p><strong>Then the selected Penfold decoder performs <code inline="">ProbeStaticMetadata</code>, which is the authoritative validation. For example, the ExacqVision decoder actually parses the EXE structure, index, PSM, XML, and media information. If it returns null, VINNIE considers that decoder unsuccessful and tries the next candidate.</strong></p><p><strong>If the probe succeeds, Penfold has enough information to continue. <code inline="">ProbeTimedMetadata</code> can provide frame-level timing when required, while <code inline="">ConvertData</code> performs the actual conversion. For ExacqVision, the conversion reuses the resources created during the static probe rather than extracting the EXE again.</strong></p><p><strong>So the overall philosophy is: sniffing is cheap and heuristic, probing is more expensive and authoritative, and conversion is the final expensive operation. This staged approach prevents unnecessary work and allows VINNIE to fall back cleanly between multiple decoders."</strong></p></blockquote><hr><h2>The 5 things to remember</h2><p>If you remember only five things, remember these:</p><p><strong>1. Sniffing → "Which decoder might handle this?"</strong></p><p><strong>2. Static Probe → "Can this decoder actually handle it?"</strong></p><p><strong>3. Timed Probe → "Give me frame/sample timing."</strong></p><p><strong>4. Convert → "Now actually produce the output."</strong></p><p><strong>5. <code inline="">null</code>/<code inline="">false</code> → "This decoder cannot handle it; try another one."</strong></p><p>And the most important architectural distinction is:</p><blockquote><p><strong>VINNIE decides which decoder should try. Penfold's decoder decides whether it can actually handle the file.</strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html>