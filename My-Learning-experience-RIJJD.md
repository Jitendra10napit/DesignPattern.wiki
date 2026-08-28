========================================================================
KNOWLEDGE BASE: ExacqVision Format — Reverse Engineering & MP4 Conversion
Repo: CCTV (VINNIE.sln)
Key code: Libraries/ExacqVisionLib/*, Libraries/FallbackDecoders/ExacqVisionDecoder.cs
Manifest: Apps/CCTV2/DecoderManifests/Penfold.ExacqVision.json
Decoder name: "Penfold.ExacqVision"  Family: Fallback (Penfold, C#)
Driver: VINNIE.Driver.Fallback.FallbackDriver
========================================================================

1. WHAT AN EXACQVISION EXPORT ACTUALLY IS
------------------------------------------------------------------------
An ExacqVision export is delivered as a self-extracting Windows .exe
(PE32, i386, GUI subsystem). Unlike a "real" self-extractor, the actual
payload data is NOT inside PE resources or an embedded zip — it is raw
proprietary binary appended immediately AFTER the last PE section, i.e.

    [ DOS header ] [ PE header + section table ] [ section bodies... ]
    [ ExacqDataHeader ] [ Index section ] [ Cam58/data section incl.
      MPEG Program Stream ] [ XML metadata section ]

The exe "wrapper" is a red herring for parsing purposes — the interesting
data starts at:  offsetToExacqData = lastSection.PointerToRawData +
                                     lastSection.SizeOfRawData

2. REVERSE-ENGINEERED BINARY STRUCTURE (byte-for-byte)
------------------------------------------------------------------------

STEP 0 — DOS / PE validation (defensive, cheap sniff)
  - Bytes 0-1: "MZ" (0x5A4D)               -> DOS_SIGNATURE
  - DOS header gives OffsetToPE
  - At OffsetToPE: "PE\0\0" (0x00004550)   -> PEHeader_SIGNATURE
  - COFF Machine must be 0x014C (i386)
  - Optional header PE32 magic must be 0x010B
  - Subsystem must be 0x0002 (Windows GUI)
  - Section table (NumberOfSections entries) is read to find the LAST
    section's (PointerToRawData + SizeOfRawData) -> this is where Exacq's
    own data begins.
  These checks alone are enough for a "sniffer" to reject non-Exacq .exe
  files cheaply before doing expensive parsing.

STEP 1 — ExacqDataHeader (proprietary, right after PE sections)
  - 10 x SectionRef entries (8 bytes each: offset/size pairs), of which
    the ones actually used are:
      Section0_Index          -> index header + per-channel index records
      Section1_Cam58sAndData  -> the "cam58" table + MPEG-like media data
      Section2_XML            -> embedded <eDVR> XML metadata block
  - Every offset is defensively bounds-checked against file length before
    seeking (ExtractData returns null on any structural failure rather
    than throwing — decoder treats "can't parse" as "not our format").

STEP 2 — Index section (Section0_Index)
  - IndexHeader: sentinel value "One" == 1 (INDEX_HEADER_SENTINEL) used to
    detect a misaligned/corrupt index. Also carries FrameCount, and
    Start/End Date+Time fields (used later for wall-clock timestamps).
  - Immediately followed by exactly 32 ChannelIndexRecord entries (fixed-
    size table — one slot per possible camera channel 0-31).
  - Then FrameCount FrameIndexRecord entries. Each frame record carries:
      ChannelID, Timestamp, AbsoluteOffset (into Section1), Size, TypeID
    TypeID == 28 is the empirically-observed marker for AUDIO frames;
    other TypeIDs are video. This TypeID evidence is the PRIMARY signal
    used later to classify streams (PSM PES-ID ranges are only a
    fallback — TypeID is more reliable and was reverse-engineered from
    sample captures).

STEP 3 — Cam58 block + MPEG Program Stream Map (Section1_Cam58sAndData)
  - First 58 x 32 = 1856 bytes ("Cam58Block") — a fixed per-channel
    metadata table (constant Cam58BlockBytes), followed by a small
    Cam58ExtraOffset (122 bytes) fixed pad.
  - Then a standard MPEG-1/2 Pack header: start code 0x000001BA
    (MPEG_PACK_START_CODE).
  - The scanner (ProgramStreamMapScanner) then seeks forward to find the
    MPEG Program Stream Map (PSM) start code 0x000001BC.
  - PSM layout (ProgramStreamMapParser), fully reverse engineered:
      uint32 BE  startCode         (must be 0x000001BC)
      uint16 BE  Length
      2 bytes    reserved bitfields (skipped)
      uint16 BE  psmInfoLength     (skip that many bytes if >0)
      uint16 BE  EsMapLength       -> entryCount = EsMapLength / 58
      Then entryCount x 58-byte ProgramStreamMapEntry:
          byte    Type
          byte    PesIdentifier
          uint16 BE EsInfoLength
          byte    DescriptorID
          byte    SizeMaybe
          20 bytes  Unknown (never decoded — vendor-private)
          32 bytes  Name (ASCII, trimmed of NUL/space) -> camera name!
  - So camera names are recovered directly from the PSM descriptor block,
    cross-referenced against channel IDs seen in the frame index
    (ChannelCameraNameResolver.Resolve) to build a ChannelID -> CameraName
    map used later for naming extracted files and populating stream
    metadata.

STEP 4 — Frame payloads
  - Frames are NOT contiguous per channel; they are interleaved across
    the recording. Each raw frame is prefixed with a fixed 32-byte
    FrameHeaderBytes header (undocumented/vendor-private structure) then
    the actual elementary-stream payload (H.264/H.265 NALs, or PCM
    mu-law/G.711 audio, or occasionally MP2 audio — MP2 is explicitly
    UNSUPPORTED by this decoder per its own doc comment).
  - Frame.Size <= 32 (i.e. header-only, empty payload) is treated as
    garbage/invalid and skipped (or throws in "strict" mode).

STEP 5 — XML metadata block (Section2_XML)
  - Starts with literal tag "<eDVR" (XML_OPEN_TAG).
  - Contains an <OSD> element carrying GMTOffset (integer, minutes-ish
    numeric offset — NOT a named Windows timezone) and ObservesDST
    ("1"/"0").
  - ExacqXmlParser deliberately returns TimezoneOffset/DaylightOffset
    with Timezone == null, because Exacq XML has no named zone — setting
    both would violate the Model's Validate() contract (named zone and
    numeric offset are mutually exclusive).

3. STEP-BY-STEP CONVERSION PIPELINE (CCTV2 convert --input file.exe)
------------------------------------------------------------------------

  [A] Sniff/selection
      The manifest Penfold.ExacqVision.json advertises FileExtensions
      "exe", CapabilitiesFlags [time_ElapsedOnly, handlesSingleFiles].
      SnifferManager only proposes this decoder as a CANDIDATE for .exe
      files; actual acceptance happens by successfully parsing the
      structure below (ProbeStaticMetadata returning non-null).

  [B] ProbeStaticMetadata(policy)  — "can I handle this file, and what's
      in it?"
      1. Validate file exists.
      2. _dataExtractor.ExtractData(filePath) — runs the FULL binary
         parse described in section 2 (DOS/PE -> ExacqDataHeader ->
         Index -> 32 channel records -> N frame records -> MPEG pack
         header -> PSM -> camera name resolution -> raw XML block).
         Returns null (decoder declines the file) on ANY structural
         failure — this null-propagation is the primary "is this really
         an Exacq file" gate.
      3. Re-validate DOS.IsValid / PE.IsValid explicitly (belt-and-braces
         after extraction).
      4. Parse timezone from the raw XML (_exacqXmlParser.ParseTimezone).
      5. Create a temp output dir: exacq_probe_<guid>.
      6. _rawExtractor.ExtractProgramStreamAndWavPerChannel(...) —
         DEMULTIPLEXES the interleaved frame stream:
           - Groups all FrameIndexRecords by ChannelID.
           - For each channel, opens a ProgramStreamWriter (.ps file,
             MPEG Program Stream container, one per channel) and/or a
             WavWriter (.wav, one per channel) depending on whether that
             channel carries video and/or audio frames.
           - Classifies each frame's stream type using TypeID evidence
             first (28 == audio), falling back to PSM PES-identifier
             ranges only when TypeID is ambiguous.
           - Computes an "elapsed" timestamp per frame (monotonic per
             channel; guarantees strictly increasing time via a
             1ms minimum step) — this is why the decoder capability flag
             is Time_ElapsedOnly: Exacq gives you elapsed/relative timing
             per-channel, not frame-accurate wall-clock per-frame.
           - Frames with Size <= 32 bytes (no payload beyond the fixed
             frame header) are skipped as invalid.
           - Output files are named "{channelId}_{cameraName}.ps" /
             ".wav" using the channel->camera map built in step B.2.
      7. The extracted .ps/.wav files are indexed and each is probed
         (via the shared FFProbe-based combiner) to build per-element
         stream metadata (codec, resolution, sample rate, etc.) that
         feeds the returned FFProbeOutput. This FFProbeOutput becomes
         policy.Probe for the ConvertData stage, AND the resourceDir
         (extracted files directory) is stashed in
         probe.format.fallbackex_resources so ConvertData doesn't have
         to re-parse/re-extract the .exe.

  [C] ConvertData(policy)  — "now actually produce the MP4"
      1. Guard: exactly one input file (policy.Inputs.Count == 1),
         must exist on disk.
      2. If the input's extension is NOT ".exe" (i.e. we're being asked
         to convert an already-extracted .ps/.wav — this happens for
         waveform-only requests), skip all Exacq-specific logic and
         delegate straight to FFMpegConverter.ConvertUsingFFmpeg.
      3. Otherwise, reuse the resourceDir stashed during probing
         (policy.Probe.format.fallbackex_resources) rather than
         re-extracting — BuildExtractedIndex(resourceDir) re-discovers
         the per-channel .ps/.wav set.
      4. Validate that the requested conversion (video/audio flags) is
         actually satisfiable from what was extracted (e.g. if video was
         requested but no .ps files exist, fail with a clear log/return
         null).
      5. Select the correct per-channel token/stream according to
         NthVideoStream (captured BEFORE reset, see the "Bug #290177"
         comment: originalNthVideoStream is preserved from the ORIGINAL
         multi-stream probe because the extracted single-channel file's
         own probe resets that index to 0 — using the wrong index here
         would silently pick the wrong channel's remux eligibility).
      6. Apply DecoderSettings overrides (EnableTranscode,
         PermittedVideoCodecsForRemux/Transcode) from the job spec, if
         supplied.
      7. Remux-vs-transcode decision:
           If video is wanted AND RemuxIfPossible AND
           RemuxHelpers.IsVideoDataSuitableForRemux(...) says the codec
           in the .ps stream is already H.264/H.265 (a "permitted remux
           codec") -> set OutputVideoCodecName = "copy", ExportOperation
           = Remux, clear filters/CRF. This means: DON'T re-encode, just
           re-container the existing H.264/H.265 bitstream into MP4
           (fast, lossless).
           Otherwise -> fall through to a full FFmpeg transcode.
      8. _ffConverter.Convert(this, policy) — hands off to the shared
         FFmpeg-based converter (FFConverter/FFMpegConverter), which
         either:
             a) remuxes the extracted .ps H.264/H.265 elementary stream
                (+ .wav PCM mu-law/G.711 audio) directly into MP4
                container (stream copy), or
             b) transcodes non-remuxable codecs (or when transcode is
                forced) to H.264 + AAC/PCM in MP4 via ffmpeg.
      9. Temp extracted files (the per-probe/convert resource dirs) are
         cleaned up via a disposable "deleteFiles" guard once conversion
         completes.

  [D] Output
      Final artifact: standard H.264 MP4 (per VINNIE architecture
      convention), one file per requested camera channel, plus metadata
      (elapsed timing per channel; TimezoneOffset/DaylightOffset when the
      embedded <eDVR> XML provided GMTOffset).

4. KEY REVERSE-ENGINEERING TAKEAWAYS / GOTCHAS
------------------------------------------------------------------------
  - The file is a red herring "exe": parse it as a PE container ONLY to
    locate where the real proprietary data begins (end of last section).
  - No embedded resource/zip is used — Exacq data is raw-appended bytes.
  - Ten SectionRef slots exist in ExacqDataHeader; only 3 are consumed
    today (Index=0, Cam58+Data=1, XML=2). The other seven are unused/
    unknown — a good target for further reverse engineering if new
    Exacq export variants appear.
  - The 20-byte "Unknown" field in each 58-byte PSM entry has never been
    decoded — treat any future need to interpret it as new RE work, not
    an existing convention.
  - Camera identity is NOT in the frame/index records directly — it must
    be cross-referenced from the PSM entries' 32-byte ASCII Name field
    via ChannelCameraNameResolver.
  - Audio classification prefers empirical FrameIndexRecord.TypeID == 28
    over PSM PES-ID ranges because PSM classification alone was found to
    misclassify some captures (see ExacqRawExtractor.DetectAudioChannel).
  - Only elapsed (relative) timing is available reliably per frame;
    wall-clock start/end is only available at the IndexHeader level
    (whole-file StartDate/StartTime/EndDate/EndTime), not per-frame.
  - No named timezone is ever available — only a raw UTC offset (minutes)
    plus a DST boolean. Do not attempt to synthesize a Windows timezone
    ID from this data; the Model intentionally forbids setting both.
  - mp2 audio streams are explicitly NOT supported by this decoder
    (per the DecoderInfo doc-comment block) — if you rev-eng a new file
    with mp2 audio, that is a known gap, not a bug to silently patch
    around without a decision.
  - Extraction/parsing is written to be maximally defensive: EVERY
    offset read from the proprietary header is bounds-checked against
    file length before seeking, and any failure returns null rather than
    throwing, so a malformed/foreign .exe simply falls through to the
    next sniffer/decoder in VINNIE's ordering (Penfold -> CCTVClassic ->
    FFmpeg) instead of crashing the pipeline.

5. WHERE TO LOOK IN THE CODE (quick index)
------------------------------------------------------------------------
  Libraries/ExacqVisionLib/
    ExacqVisionConstants.cs        - all magic numbers/signatures
    ExacqVisionDataExtractor.cs    - DOS/PE parse, ExacqDataHeader, index,
                                      orchestrates PSM scan/parse + camera
                                      name resolution + XML block read
    ExacqRawExtractor.cs           - demuxes frames into per-channel
                                      .ps/.wav, elapsed-time computation,
                                      audio/video classification
    ProgramStreamMapScanner.cs     - seeks to PSM start code 0x000001BC
    ProgramStreamMapParser.cs      - byte-exact PSM + 58-byte entry parser
    ChannelCameraNameResolver.cs   - maps ChannelID -> camera name
    ExacqXmlParser.cs              - <eDVR>/<OSD> GMTOffset/ObservesDST
    StreamBinaryReader.cs          - low-level big/little-endian reader

  Libraries/FallbackDecoders/
    ExacqVisionDecoder.cs          - IDecoder implementation:
                                      GetInfo(), ProbeStaticMetadata(),
                                      ConvertData() (remux vs transcode
                                      decision, FFmpeg handoff)

  Apps/CCTV2/DecoderManifests/
    Penfold.ExacqVision.json       - manifest: extensions, capability
                                      flags, driver, GUIDs

  Libraries/FallbackDecoders.Tests/
    ExacqVisionDecoderTests.cs
    ExacqVisionDecoder_MultiCameraTests.cs
                                    - best "executable spec" of expected
                                      behavior; read these for concrete
                                      input/output examples of remux vs
                                      transcode decisions and multi-camera
                                      handling.