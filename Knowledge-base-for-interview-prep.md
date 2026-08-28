CCTV2 "convert" Command — End-to-End Architecture

WHAT IT DOES (one line)
"cctv convert --input <file|folder|zip>" takes an arbitrary proprietary CCTV
export, identifies the format (sniff), routes it to the best decoder/driver,
transcodes it to H.264 MP4, and returns per-file results + metadata to the
caller (MediaService).
<img width="743" height="727" alt="image" src="https://github.com/user-attachments/assets/0008e0a9-d412-4cf7-8a61-7f34287497fb" />

BLOCK DIAGRAM

                          +------------------------------------------------+
   CLI: cctv convert      |                 CCTV2.exe (host)                |
   --input X ------------>|  Program.Main -> CommandLineInterpreter         |
                          |        -> CCTVCommands.Convert()                |  Apps/CCTV2
                          +------------------+-------------------------------+
                                             | ConvertArguments -> ProcessingOptions
                                             | (+ InputPrep: is dir? file? .zip->Unzip)
                                             v
                          +------------------------------------------------+
                          |            VINNIE.Convert()                     |  VINNIE.Library
                          |  Orchestrator: iterate files->sniff->claim->run |
                          +--------+-------------------------+---------------+
                                   |                          |
                    (1) ENUMERATE  |          (2) SNIFF        |  (3) DECODE/RUN
                                   v                          v
        +-----------------------------+   +--------------------------------------+
        |  GetTargetFiles(searchRoot) |   |        SnifferManager                 |
        |  -> TaggedItem<string>[]    |   |  ISniffer collection inspects bytes   |
        +-----------------------------+   |  -> Claims (file -> DecoderInfo)      |
                                          |   ordered by preference               |
                                          +--------------------+------------------+
                                                                | claim.DecoderInfo.Driver
                                                                v
                          +------------------------------------------------+
                          |              IToolDriver.ProcessFile()          |
                          |   resolves driver -> runs decoder -> validates  |
                          +--------+----------------+-----------------+------+
                                   v                v                 v
                         +---------------+ +--------------+ +--------------+
                         | Fallback      | | CCTVClassic  | | FFmpeg       |
                         | (Penfold, C#) | | (C++ binary) | | (generic)    |
                         | PREFERRED     | | if Penfold   | | last resort  |
                         |               | | fails        | |              |
                         +------+--------+ +------+-------+ +------+-------+
                                +----------------+---------------+
                                                 v
                          +------------------------------------------------+
                          |      H.264 MP4 output + ConvertResult/           |
                          |      SniffResult/CCTVResult (metadata JSON)      |
                          +------------------------------------------------+

STAGE-BY-STAGE DESCRIPTION

1. Host & argument binding — Apps/CCTV2
   CommandLineInterpreter parses the "convert" verb into ConvertArguments,
   then CCTVCommands.Convert() runs. It normalizes the input:
   - directory -> used directly as searchRoot
   - single file -> treated as a keyFile (no sibling scan)
   - .zip -> extracted via Unzipper.Unzip into a temp working dir, which
     becomes the searchRoot
   It then builds ProcessingOptions + SnifferOptions, runs strict validation
   (ProcessingOptionsValidator / RuleChecker), initializes decoder config,
   and calls vinnie.Convert(...).

2. Orchestration — VINNIE.Convert() (VINNIE.Library)
   This is the engine. It:
   - enumerates candidate files (GetTargetFiles) into TaggedItem<string>
     (tags mark files as consumed/excluded)
   - optionally narrows to a single manually selected decoder (--decoder),
     failing fast if not found
   - filters the sniffer/decoder/driver collections for the run
     (FilterAndTagCollections)
   - runs an iterative loop: sniff remaining untagged files -> get claims ->
     attempt decode -> tag consumed files -> repeat until no untagged files
     remain. An Attempts ledger records failed (decoder, file) pairs so work
     is never retried.

3. Sniffing — SnifferManager + ISniffer
   Each sniffer inspects file bytes/structure and emits claims (SniffResult):
   "this file (and its LinkedFiles) can be handled by decoder D." Claims are
   grouped into claim-sets and ordered by preference. This is the
   format-detection brain — decoders are proposed here, not run.

4. Decoding — IToolDriver.ProcessFile()
   For each claim, VINNIE resolves the DecoderInfo.Driver, creates a unique
   per-claim working directory, and calls driver.ProcessFile(primaryFile,
   opts) — "this is where the work gets done." Result handling:
   - DriverResultCode.OK -> mark input files as claimed (CaptureSuccesses),
     move on
   - failure -> record in Attempts, fall through to the next claim
     (next decoder/driver)
   - ToolSettingNotSupplied -> the whole claim-set is "doomed," abort it
   Output is validated (processResult.Validate(ruler)) and mapped to a
   ConvertResult.

5. Driver tiers (the "fallback" ordering) — per SnifferManager.Sniff() /
   repo architecture:
   1. Penfold / Fallback (C# decoders, FallbackDriver) — preferred first
      choice (name is historical)
   2. CCTVClassic (pre-built C++ binaries, CCTVDriver) — used when Penfold
      can't handle it
   3. FFmpeg (FFmpegDecoder) — generic last resort, only if the others fail

6. Results
   ConvertResult + SniffResult are packed into CCTVResult (with unzip/
   convert/sniff sessions). ApplyExitCodePolicy() produces the process exit
   code, and the H.264 MP4 plus metadata are returned/stored for
   MediaService.

KEY DESIGN PROPERTIES (staff-eng view)
- Separation of concerns: detection (sniffers) is decoupled from execution
  (drivers); adding a format = add a sniffer + decoder manifest, no
  orchestrator change.
- Manifest-driven: DecoderManifests/*.json declaratively map
  decoders->drivers, so the engine is data-configured, not hard-coded.
- Idempotent, resumable loop: tag-based file tracking + Attempts ledger
  guarantee each file is processed once and failed combos aren't retried —
  important for multi-file/multi-camera exports.
- Graceful degradation: the Penfold -> CCTVClassic -> FFmpeg tiering
  maximizes fidelity first, coverage last.
- Testability: IToolDriver/ISniffer/IFileSystem abstractions (note
  System.IO.Abstractions) let the whole pipeline run against fakes
  (FakeFallback, integration tests driving the real CCTV2.exe).