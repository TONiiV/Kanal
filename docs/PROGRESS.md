# Kanal — progress, plan & design changes

Living log. Update in the same PR as the work it describes. Newest section on top.

---

## 2026-12-14

### Transcription benchmark: Trelis Streaming Transcription 1 and R2T2

**Decision: keep Nemotron 560 ms. Do not add R2T2. Trelis stays a candidate, with three open items (below).**

Both models stream and both use the Qwen3-ASR architecture. Trelis is
`Trelis/streaming-transcription-1` (Apache-2.0, 2.35B parameters). R2T2 is Confucius4-R2T2.
ADR 0061 applies: only the auto-language scores choose a model. The forced room is a diagnostic.

**Setup.** Mac mini, Apple M4, 24 GB. All engines read the same 225 clips, 25 per set and language.
The scorer of `tests/Kanal.AsrBenchmark` scores all texts. Each clip is its own session.

| Engine | Runtime | Precision | Chunk |
|---|---|---|---|
| Trelis | own MLX code, GPU | BF16 | 480 ms |
| R2T2 | audio.cpp, Metal GPU | Q8_0 | 320 ms |
| Nemotron 560 ms (`NemotronAsrProvider`) | sherpa-onnx, CPU, 4 threads | int8 | 560 ms |

**Result, auto language.** Error rate in %, raw: CER for zh, WER for the others. The brackets hold the
95 % interval of the difference to Nemotron (paired bootstrap over clips). Bold: the interval excludes 0.

| Set | Lang | Nemotron | Trelis | R2T2 | Trelis − Nemotron | R2T2 − Nemotron |
|---|---|---:|---:|---:|---|---|
| fleurs | zh | 22.4 | 22.6 | 17.5 | +0.2 [-6.4, 7.7] | -4.8 [-17.6, 14.9] |
| fleurs | de | 14.5 | 12.4 | 6.1 | -2.1 [-6.6, 3.1] | **-8.4** [-13.2, -3.3] |
| fleurs | pl | 20.8 | 24.7 | 22.7 | +3.9 [-4.8, 14.2] | +2.0 [-7.4, 14.5] |
| fleurs | en | 17.7 | 8.7 | 4.2 | **-9.0** [-16.2, -4.0] | **-13.5** [-20.7, -7.9] |
| voxpopuli | de | 13.9 | 10.9 | 63.7 | -2.9 [-6.2, 0.2] | **+49.8** [29.2, 67.8] |
| voxpopuli | pl | 32.7 | 18.4 | 113.4 | **-14.3** [-22.9, -7.2] | **+80.7** [63.2, 95.8] |
| voxpopuli | en | 11.0 | 9.9 | 7.7 | -1.1 [-3.3, 1.3] | **-3.3** [-5.4, -1.0] |
| ami | en | 21.3 | 17.5 | 15.7 | -3.8 [-7.4, 0.2] | **-5.5** [-9.0, -2.3] |
| aishell4 | zh | 32.9 | 21.2 | 12.0 | **-11.7** [-18.4, -6.2] | **-21.0** [-30.1, -13.8] |

**Speed and memory.** RTF is compute time divided by audio time. The runtimes differ, so the gap
between two engines is not only the model.

| Engine | RTF | Memory after load |
|---|---|---:|
| Nemotron 560 ms | 0.10 (mean) | 1.6 GB |
| Trelis BF16 | 0.22–0.35 (range over the sets) | 4.1 GB |
| Trelis 8-bit | 0.14–0.22 | 2.5 GB |
| R2T2 Q8_0 | 0.99–1.14 | not measured |

The Nemotron memory is the whole process. The Trelis memory is the MLX active memory only.

Findings:

1. **R2T2 translates into English in the auto room.** It wrote English for 22 of 25 VoxPopuli pl clips
   and for 13 of 25 de clips. A transcript in the wrong language is not usable in a zh/de/pl meeting.
   On 5 other sets it is better than Nemotron.
2. **R2T2 has no speed margin** on this Mac with this runtime. Single clips run at about real time.
   A mixed session of 3 minutes took 7.1 minutes (RTF 2.4), and all its text was English.
3. **R2T2 has its best zh, de and pl scores with a forced language** (diagnostic only). AISHELL-4 zh is
   10.8, FLEURS zh 9.2, de 4.7 and pl 15.4. ADR 0061 does not permit a forced language.
4. **Trelis is better than Nemotron on 3 of 9 sets and measurably worse on none.** The 3 sets are
   FLEURS en, VoxPopuli pl and AISHELL-4 zh.
5. **Trelis drops whole Chinese characters.** On the 25 + 25 zh clips of the auto room it lost 11.0 %
   of the characters and misheard 8.6 %. On 100 other FLEURS clips in the forced room it lost 12.6 %
   and misheard 3.6 %. At one checked gap, the model gave 0.98 probability to "wait for the next
   audio". The cause is thus probably the model, not the decoding code. Chinese output has almost no
   punctuation.
6. **Trelis fails in a long mixed session without a reset.** The test plays zh, de, pl and en clips in
   turn. From about 1.3 minutes, some pl clips gave unrelated German text. After about 2.2 minutes,
   32 of the 41 remaining clips gave no text. One session per clip does not show this silence. But a
   wrong language also occurs there: at least 5 of 225 clips have all or part of the text in one.
   A German session of 10.7 minutes gave text to the end. Its FLEURS error fell from 12.4 to 10.3, and
   its VoxPopuli error rose from 10.9 to 18.0. The p95 compute time of a chunk rose from 257 ms to
   436 ms, near the 480 ms limit.
7. **8-bit Trelis keeps the accuracy** (within 0.4 points of BF16). The 4-bit version does not: FLEURS
   de rises to 15.2 and pl to 29.6.

Open items before Trelis can replace Nemotron:

- Test a continuous mixed meeting that resets the Trelis session at each pause. Check for silence and
  for text in a wrong language.
- Test Trelis on Windows. This run used MLX on Apple hardware only.
- Decide if the dropped Chinese characters are acceptable.

Limits:

- Trelis publishes weights and no local streaming code. The MLX code follows the model card. On 100
  FLEURS clips per language in the forced room it gives zh 21.3, de 10.5, en 6.2 and pl 28.4. The
  author gives 20.99, 11.25, 5.57 and 24.21. The clips and the text normalisation can differ. The cause
  of the pl gap is not known.
- Each set has 25 clips. A gap of a few points is not reliable.
- The author reports 11.23 % for conversational zh on internal data. Nobody outside can repeat that test.
- The ASCEND code-switching set, Voxtral, the hosted Trelis API, Windows and a long Nemotron session
  are not in this run.

The Trelis weights are at revision `5877b44b1217f7ec982df4780bd64cd96a9dbead`. R2T2 ran on audio.cpp
at commit `4a6b20c`. The scripts, the per-clip texts and the report are outside the repository, in
`~/kanal-bench/trelis` on the Mac mini. The forced-room report of R2T2 is in `~/kanal-bench/r2t2`.

---

## 2026-10-26

### Release 1.0.0 preparation

The update check (#312) and the Worker manifest (#313) are on `main`. Nothing in code blocks the `v1.0.0` tag now.

- **This PR.** The `## 1.0.0` heading in `CHANGELOG.md` gets the date 2026-10-26. The README no longer says that live meetings need cloud transcription or that installers do not exist.
- **Maintainer steps, in this order:**
  1. Run `npx wrangler deploy` in `gateway/`. The live Worker dates from 2026-08-04, so this deploy also ships the later gateway changes.
  2. Open `https://kanal-relay.toniiv.workers.dev/?action=update`. It must return `latest` 1.0.0 and `minimumSupported` 0.0.0.
  3. On the Releases page, create the tag `v1.0.0` on the merge commit of this PR and click Publish. `release.yml` builds the signed dmg and the msi.
  4. Do the clean-Mac checklist in `docs/release/macos-alpha-rollout.md` before you tell the testers.
  5. After the operators install 1.0.0, set `KANAL_MIN_SUPPORTED_VERSION` to 1.0.0 in `gateway/wrangler.toml`. Then deploy again.
- **Date.** The heading date must be the release date. If you publish after 2026-10-26, change the date first.

### Host update check and minimum supported version

Issue #310, ADR 0056. This work must merge before the `v1.0.0` tag.

- **Core.** `Kanal.Core/Updates` holds `ReleaseVersion` (`x.y.z` only), `UpdateManifest`, `UpdatePolicy`, `UpdateChecker` and `UpdateSchedule`. It has no Avalonia types. The policy gives `Unknown`, `UpToDate`, `UpdateAvailable` or `Unsupported`. `Unknown` is the default. Every failure gives `Unknown`: offline, blocked, a non-200 answer, timeout, bad JSON, bad version string, invalid charset, endpoint that is not HTTP. Only a cancel from the caller passes through.
- **Manifest.** The checker sends `GET ?action=update&version=<x.y.z>&platform=<windows|macos|linux>` and nothing else. The parser drops a `downloadUrl` that is not HTTPS.
- **Schedule.** `UpdateViewModel.Start` runs one check at app start. A timer then asks `UpdateSchedule.IsDue` every hour. A check is due when 24 hours have passed. It is never due while a meeting runs. `StopAsync` asks again at its end, so a check that fell due during the meeting runs after Stop.
- **Manual check.** The *Check for updates* button ignores the schedule. It is disabled while a meeting runs (ADR 0056). Only a manual check that fails shows a message.
- **Start gate.** `MainViewModel.CanStart` is false while the version is `Unsupported`. `StartBlockedReason` shows the reason in `IconBarView`. A meeting that already runs is not stopped. A failed check keeps the last known update icon, but it opens the gate: the relay enforces the minimum version.
- **Relay.** `GatewayRelayPublisher.CreateRoomAsync` sends `X-Kanal-Version`. A `426` answer throws `RelayVersionRejectedException`. The room then opens without a QR code and `JoinError` says the version is too old.
- **View.** The sidebar settings row holds an update icon at its right end. The icon uses the Brand colour, or the Alarm colour when the version is unsupported. The tooltip and the screen-reader name give "New version x.y.z". The icon opens Settings. The Version block in Settings shows status, notes, a download link or "contact the maintainer", and the button. The link opens through Avalonia's `Launcher.LaunchUriAsync`. Only HTTPS links open.
- **Worker slice.** Issue #311 adds `?action=update` and the `426` check on `create` (next section). Until the Worker is deployed, the host gets a 404 and shows nothing.

### Worker update manifest and version gate

Issue #311, ADR 0056.

- **Manifest.** `GET ?action=update` needs no authentication. It returns `latest`, `minimumSupported`, `notes` and `downloadUrl` from the `[vars]` in `gateway/wrangler.toml`. An empty `notes` or `downloadUrl` gives `null`. The answer carries `Cache-Control: public, max-age=3600`. The Worker ignores the `version` and `platform` parameters and does not log them.
- **No information.** When `KANAL_LATEST_VERSION` or `KANAL_MIN_SUPPORTED_VERSION` is missing or not `x.y.z`, the route gives 404. The host treats 404 as "no information". When `KANAL_MIN_SUPPORTED_VERSION` is missing or not `x.y.z`, `create` skips the version check.
- **Version gate.** `POST ?action=create` reads `X-Kanal-Version`. A missing or unparseable header counts as `0.0.0`. A version below `KANAL_MIN_SUPPORTED_VERSION` gets `426` with `{error, minimumSupported}`. The check runs before the device-token lookup, so it makes no Durable Object call. Each part compares as a number: `1.10.0` is newer than `1.9.0`.
- **Shipped values.** Latest is `1.0.0`. The minimum is `0.0.0` on purpose. Hosts built before #312 send no header. A higher minimum would lock them out when the Worker deploys.
- **Deploy step.** The maintainer runs `npx wrangler deploy` in `gateway/`. Deploy before the first real host call. Until then the host gets 404 and shows nothing.
- **Open item.** At release time, the maintainer sets `KANAL_LATEST_VERSION` to the new version. After the operators install 1.0.0, the maintainer raises `KANAL_MIN_SUPPORTED_VERSION` and runs `npx wrangler deploy` again.

---

## 2026-10-19

### Persistent warning bar for cloud translation failures

Issue #279, part of spec #278.

- **Problem.** A non-fatal translation error wrote one status-bar line. The next status write replaced it. After `mt.key` or `mt.quota`, the provider sends no more requests. The translation columns stayed empty with no warning on screen.
- **State.** `MainViewModel.MtWarningCode` holds the `mt.*` code of the last non-fatal error. `Status` does not touch it. A repeated code does not raise `PropertyChanged`, so the bar does not flicker or stack. `HasMtWarning` and `MtWarningText` derive from the code. The text follows the application language.
- **Clear rules.** `MeetingSession.TranslationApplied` fires when the room accepts a translation that has text. A locked provider returns an empty result. That result does not clear the bar. The bar clears on that event. It also clears when the session ends, when the operator stops the meeting, and when a new meeting starts.
- **Stale events.** Each session captures `_mtWarningEpoch`. Stop and session end increase the epoch. A late event from an old session cannot raise a bar after the meeting ended.
- **Key change.** The translation provider is built at meeting start. A new key takes effect at the next start, and the start clears the bar. No separate "key changed" path exists.
- **View.** `MtWarningBar` sits under the capture note in `IconBarView`. It uses `Warning` and `WarningWash`, which exist in the Light and Dark variants. The text says "cloud translation" and names no vendor.
- **Button.** `OpenTranslationSettingsCommand` calls `MainViewModel.ShowTranslationSettings`. `WorkspaceSidebarView` sets that hook. It opens the Settings window with `SelectedTab = SettingsViewModel.TranslationTab`.
- **Log.** The Warning entry in `RoomLog` stays.
- **Test seam.** `PlanFilter` replaces the machine-translation provider with a scripted one. A `TaskCompletionSource` gate holds later calls. The clear test therefore does not race the pump.

---

### An online meeting stops when macOS denies system audio

- **Bug (#151).** With the system-audio permission denied, the Core Audio tap raises no error. The meeting ran on without remote speech. The silent-source hint came after about 30 s.
- **Signal.** The private function `TCCAccessPreflight("kTCCServiceAudioCapture")` gives the TCC state. Zero buffers alone are not enough, because the computer can be silent. See "System-audio permission on macOS 14.2+" in `docs/online-meeting-audio.md`.
- **Rule.** `MacSystemAudioCapture` asks TCC when a tap buffer holds only zeros, at most once per second. Only "denied" ends the capture with `permission_denied`. The meeting then stops through `StopAfterAudioFaultAsync` with the localized reason.
- **Test seam.** `IMacSystemAudioNative.AudioCaptureAuthorization` returns the TCC state. `FakeMacNative` sets it and the buffer content.
- **Open item.** No real Mac has run this. The operator must run the manual test in the PR.

---

### Glossary T2: editor in the project settings window

Spec #302. Stacked on T1 (#307).

- **Place.** The project settings window is where the operator already manages a project. The glossary section is after the project icon.
- **Rows.** One text box per language (zh, de, pl, en), the "Keep" check box (do not translate) and a remove button. **Add term** adds an empty row.
- **Save.** The existing Save & Close button saves the glossary with the name and the icon. Save writes no file when the glossary did not change.
- **Refusals.** A damaged glossary file shows the refusal text and locks the editor. The name and the icon still save. A refused glossary save keeps the window open.
- **Width.** The window is 640 px wide (was 520 px), so that a Polish term fits in a cell.
- **Open.** The glossary has no effect on a meeting yet. T3 (#303) feeds it into the local chain first, then into Gladia.

---

### Glossary T1: per-project storage

Spec #302 (PRD v0.4 F-2, first version). Operator decisions 2026-10-19: the operator creates and edits the glossary by hand, with no machine translation of terms. The glossary works fully offline.

- **Model.** `GlossaryEntry(Zh, De, Pl, En, DoNotTranslate)`. An empty cell is `""`. The flag marks part numbers and codes.
- **Storage.** `kanal-glossary.json` in the project root folder, next to `kanal-workspace.json`. The file moves with the folder. A person can read it without Kanal.
- **Write.** `RecordFile` writes a temporary file, flushes it and replaces the old file. Save trims each cell and drops rows with no term.
- **Read.** No file gives an empty glossary. A damaged file gives `Unreadable`, and Save refuses to write over it. A different schema version gives `UnsupportedVersion`.
- **Delete.** "Delete files" on a project also deletes the glossary file, because Kanal wrote it.
- **Next.** T2 adds the editor to the project settings window. T3 (#303), T4 (#304) and T5 (#306) are tickets only.

---

### Import never overwrites a meeting folder on disk (issue #236)

- **Bug.** ADR 0054 decision 23 says an import never overwrites. Only the sidebar enforced it. The sidebar asks "skip or save as new" only for a meeting in its list. A meeting folder with a damaged or missing `meeting.json` is not in the list. `MeetingBundle.Import` then wrote over its `transcript.jsonl` and `audio.wav`. These files can be the only copy of a recording.
- **Second defect.** An extract that failed part way left `meetings/<id>/` with some files and no `meeting.json`.
- **Fix.** `Import` with `asNewRecord: false` refuses when `meetings/<id>/` exists. The new `StoreProblemKind.FolderTaken` carries the refusal. `StoreRefusal` maps it to `workspace.refused.foldertaken` in en, zh, de and pl.
- **Staging.** `Import` extracts into `meetings/<id>.importing-<guid>/`. It moves the folder into place only after every entry is extracted. It deletes the staging folder on every exit. `ExtractToFile` no longer uses `overwrite: true`.
- **Save-as-new.** This path keeps working. The folder of the new record already holds `meeting.json`, so the move puts each extracted entry into that folder.
- **Rollback.** If the record cannot be saved after the move, `Import` deletes the folder that it created.
- **Race.** Without save-as-new, `Import` moves the staging folder with `Directory.Move` only. The move fails when a folder appeared since the check. `Import` never merges into that folder and never deletes it. Only save-as-new merges.
- **Open item.** A crash during an extract leaves the staging folder. The list shows it as a folder without a record.

---

### An online meeting stops when the macOS computer audio source disappears (#152)

- **Bug.** The Core Audio tap runs on a private aggregate device. Its clock is the default output at Start. When that device disappeared, the IOProc stopped calling. The mixer padded silence, and the meeting went on. ADR 0050 requires a stop.
- **Fix.** `CoreAudioTapSession` listens to `kAudioDevicePropertyDeviceIsAlive` on the clock device and on the aggregate device. A dead device calls the error callback with the fixed text `computer audio device lost`. `MacSystemAudioCapture` maps that text to `AudioCaptureFault.SourceEnded`. The existing path then stops the meeting: `OnlineMeetingCapture` reports `source_ended` for `system`, and the host shows the localized reason.
- **Windows.** No change. Process loopback is bound to no render endpoint, so an output change is expected not to end it. The manual test must confirm this before the Windows part of #152 closes. See "Known risks" in `docs/online-meeting-audio.md`.
- **Open item.** An invalidated tap with both devices alive is not detected. The listener is untested on hardware. The PR lists the manual tests.

---

### A failed export keeps the existing .kl file (#235)

- **Bug.** `MeetingBundle.Write` opened the target with `FileMode.Create`. This truncated an existing file at once. A later failure left a broken zip in place of the good file.
- **Fix.** `Write` builds the archive in `<target>.partial`. After the archive is complete, `File.Move(..., overwrite: true)` replaces the target in one step. On failure, `Write` deletes the `.partial` file.
- **Test seam.** The tests lock an attachment with `FileShare.None`. The export fails after it has started, on every OS.

---

## 2026-10-18

### End-to-end speech translation: audio in, translated text out

The earlier benchmarks measured speech recognition and translation apart. The `e2e` command of
`tests/Kanal.AsrBenchmark` measures the whole chain. It takes one audio clip and returns the
translated text in the other three room languages.

What the command does:

- **Audio.** The set `meeting-11labs`: 12 meeting sentences in zh, de, pl and en, in 3 ElevenLabs
  voices. That is 144 clips and 16.3 min. The command makes no new audio.
- **Room.** Every route runs in the auto room (zh, de, pl, en), as ADR 0061 requires. The targets of
  a clip are the other three languages. A missing translation scores chrF 0.
- **References.** The 12 sentences are parallel in the four languages. The reference of sentence i
  in language T is the T version of sentence i. These texts are the references of the MT benchmark
  (PR #267). A unit test checks that the part numbers match in all four languages.
- **Feed.** 20 ms frames at real-time pace, as the real-time phase does. Local routes get 4 s of
  silence after each clip. Gladia gets 1 s.
- **Providers.** The product `GladiaAsrProvider` with translation on, the product
  `NemotronAsrProvider` (560 ms), the sherpa-onnx offline engine of the tool for Qwen3-ASR 0.6B, and
  the product `LlamaSharpMtProvider` with Hy-MT2 1.8B on the CPU. The command changes no product code.
- **MT input.** The tool mirrors `MeetingSession`. It puts every transcript event into a `RoomState`.
  It translates each final on its own, into the room languages without the source language. It sends
  `RecentFinals(8)` as context. In this base, `MtPrompt.Build` takes only the text and the target, so
  `LlamaSharpMtProvider` ignores the context. The context cannot change any output here.
- **Gladia.** Route A and route B share the same 144 Gladia sessions of the first run. The tool sent
  18.7 min of audio. A second pass of 12 clips (1.2 min) checked the latency of route B on a quiet
  machine. The total is 19.9 min. The second pass is in a separate run file and a separate report.
  It did not replace any row of the 144 clips. The tool makes no new Gladia call.
- **Quiet machine.** The tool measures the CPU use of all other processes every 2 s. A clip starts
  only when other processes use less than 3.0 logical CPUs. The local routes and route B1 run a clip
  again if the load passes the limit during the clip. After 3 attempts, the last run stays and carries
  an attempt count above 1. Route `gladia` never runs a clip again, because each run costs money; it
  only waits and records the load. The report shows the mean and maximum load per route and the
  number of repeated clips.
- **Metrics.** chrF against the reference (the algorithm of the MT benchmark, with unit tests). Part
  numbers of the reference that the output keeps, strict and loose. Latency from the end of speech
  to the last translated text of the clip, for clips where all three targets have text. CER (zh) or
  WER (de, pl, en) of the transcript, numbers normalised. The figure for several languages is the mean
  of the language rates. The tool also prints finals per clip, the share of finals with the right
  language label, and the mean transcript length.
- **Scale.** The chrF of this benchmark and the chrF of the MT benchmark are not on one scale. This
  benchmark scores 48 spoken sources from four languages, with recognition errors. The MT benchmark
  scores 12 written sentences from zh, de and pl.

Run it:

1. Fetch the clips once: `fetch --sets meeting-11labs`. The tool never calls ElevenLabs for a clip on disk.
2. Run the local routes: `dotnet run -c Release --project tests/Kanal.AsrBenchmark -- e2e --routes nemotron,qwen3 --run <id> --out <folder>`.
   Options `--run` and `--out` are required. The report reads only the run files `e2e-runs-<id>-*.json`
   and the files of `--include`. Route `gladia` calls the paid API, so name it on purpose.
   Route `gladia-mt --gladia-runs <file>` replays the saved Gladia sessions with fresh MT.
3. Read `kanal-e2e-<id>.md` and `.json` in the folder. Option `--clips <n>` takes the first n clips of each language.
   Option `--only <clip ids>` runs whole clip ids again. The new runs replace the earlier ones and carry a re-run mark.

Result (2026-10-18, AMD Ryzen 9 PRO 8945HS, 16 logical CPUs, MT on the CPU, Windows). Run files and
reports: `%LocalAppData%\Kanal\asr-bench\reports\e2e-run2\`.

| Route | chrF | Part numbers strict | Part numbers loose | Latency p50 s | Latency p95 s | ASR error % |
|---|---:|---:|---:|---:|---:|---:|
| A. Gladia, one session with translation | 54.5 | 71/288 | 159/288 | 1.98 | 2.78 | 17.0 |
| B. Gladia transcript, then Hy-MT2 1.8B | 45.8 | 72/288 | 159/288 | 5.56 (contended) | 9.25 (contended) | 17.0 |
| B1. Replay of B on the 74 clips with one Gladia final | 47.6 | 24/81 | 48/81 | 3.10 | 3.95 | 9.9 |
| C. Nemotron 560 ms, then Hy-MT2 1.8B (the product chain) | 38.5 | 10/288 | 23/288 | 4.88 | 5.99 | 28.2 |
| D. Qwen3-ASR 0.6B, then Hy-MT2 1.8B | 45.1 | 49/288 | 107/288 | 4.29 | 5.85 | 17.9 |

Notes on the table:

- Route C and route D ran again in full on a quiet machine, with the context above. Other load: C mean
  0.25 and maximum 0.94 logical CPUs; D mean 0.26 and maximum 1.14. No clip passed the limit, and no clip ran again.
- Route B latency is contended. The first Gladia run overlapped a diarization benchmark of another
  session (python, 7.85 logical CPUs). The saved sessions hold the text and the time of each final only
  for the 74 clips with one final. Route B1 replays those clips with the saved Gladia text and final
  time of the first run and a fresh MT time (other load: mean 0.34, maximum 1.50). The Gladia final
  time still comes from the loaded run. The effect is probably small, because that time depends
  mostly on the network and on the Gladia servers, not on the local CPU. The 70 clips with several finals cannot be
  replayed. The 12-clip sample of the second Gladia pass gave route B a p50 of 3.12 s and a p95 of 4.23 s.
- Route A: all 144 clips have text for all three targets, checked on the saved clip totals. The saved
  sessions hold no per-final translations, so the check per final is not possible for this run. The
  tool now applies that check to new runs. Route C: 2 clips (zh-10-george, zh-10-lily) miss a target.
  They score chrF 0 for it and have no latency.

chrF by source language (the rows hold 36 clips each; B1 holds 21, 16, 17 and 20):

| Route | zh | de | pl | en |
|---|---:|---:|---:|---:|
| A | 41.8 | 60.6 | 55.7 | 59.8 |
| B | 38.9 | 48.6 | 44.4 | 51.4 |
| B1 | 38.3 | 54.4 | 46.8 | 52.7 |
| C | 30.8 | 41.4 | 40.4 | 41.3 |
| D | 45.2 | 49.5 | 38.8 | 46.6 |

Latency parts, p50 (ASR final, then translation): B1 0.80 s and 2.21 s; C 2.13 s and 2.65 s; D 1.74 s and 2.57 s.

Findings:

1. **On these 12 sentences, Gladia translates its own text better than Hy-MT2.** Route A beats route B
   by 8.7 chrF points. The report table "chrF by number of finals" shows the split. On the 74 clips with one Gladia
   final, A scores 56.6, B 47.8 and the replay B1 47.6. On the 70 clips with several finals, A scores
   52.2 and B 43.8. The gap is about the same in both
   groups, so text fragments do not explain it. This is one run with synthetic voices.
2. **Qwen3-ASR gives the better local text.** Route D beats the product chain C by 6.6 chrF points.
   The ASR error is 17.9 % against 28.2 %. Route D keeps 107 loose part numbers; route C keeps 23.
   Nemotron writes numbers and part numbers as words ("PB zwei neun eins"). Its transcripts are
   longer: 78.2 characters on average, against 70.2 for Qwen3-ASR and 68.8 for Gladia.
3. **Part numbers are the weak point of every route.** The best routes (A and B) keep 159 of 288
   loosely and at most 72 strictly. The voices read a code letter by letter. The recogniser then writes the code with
   spaces, words or errors.
4. **Route D is faster than route C, because its final comes sooner.** The p50 is 4.29 s against
   4.88 s. The MT part is equal (2.57 s and 2.65 s). The ASR final comes 1.74 s after the end of
   speech for D and 2.13 s for C. The final time of D comes from the Silero VAD of the tool
   (500 ms of silence). A product Qwen3 provider can differ. Route A answers in 1.98 s. MT on the CPU
   is 54 % to 71 % of the p50 latency of the local routes (C 54 %, D 60 %, B1 71 %). The GPU change (#270) is open.
5. **The auto room finds the language.** 98.6 % to 100 % of the finals carry the language of the
   clip on all routes. Gladia gives 1.74 finals per clip. Nemotron gives 1.00 and Qwen3-ASR 1.01.

Limits:

- One run per route. The Hy-MT2 sampler uses a temperature of 0.2, so a second run differs a little.
- The voices are synthetic and read part numbers letter by letter. Real speech can differ.
- MT runs on the CPU only. Hy-MT2 gets one prompt per target language. The batched prompt of PR #276 is not in this base.
- Route B has no clean latency for the 70 clips with several finals.

### Transcription benchmark: ASCEND code-switching set

Kanal never restricts the recognition language. The auto room (zh/de/pl/en) is therefore the result
that counts. The forced room is a diagnostic only.

What changed in `tests/Kanal.AsrBenchmark`:

- **Set `ascend`.** The set holds the test split of ASCEND (Lovenia et al. 2022, Hugging Face
  `CAiRE/ASCEND`, CC-BY-SA-4.0) at revision `737e9800ae31be9932ba8464c80366559bd28424`. It is a
  default set. The fetch reads the dataset server, not the Parquet files, and downloads only the
  chosen clips (14 MB). The repository holds no audio and no transcript.
- **Clip pick.** 60 `mixed`, 15 `zh` and 15 `en` clips of 3–20 s. Clips with an `[UNK]` tag are out.
  The pick spreads evenly over the speaker and session groups. The test split has 2 speakers in 4
  sessions, so the groups are few. The mixed clips last 299 s in total.
- **MER.** The mixed error rate is the edit distance over tokens. Each Chinese character is one
  token. Each Latin word is one token. The tool reads traditional characters as simplified ones.
  The report holds two values: the raw MER and the MER with number normalisation of both texts.
  The table below shows both.
- **English kept.** The rate of the English reference words that the hypothesis spells as the same
  Latin word. A word counts once per occurrence. The rule leaves out fillers ("um", "uh", "hmm")
  and spelled letters ("i s m"). The rate applies to `mixed` clips only.
- **Rooms.** Auto room: zh/de/pl/en. Forced room: `zh` for `mixed` and `zh` clips, `en` for `en` clips.
  Cohere Transcribe has the forced room only. Gladia has the auto room only.
- **Run.**
  1. Fetch the clips: `... -- fetch --sets ascend`.
  2. Run the engines: `... -- --sets ascend --phases accuracy --model <ids>`.
  3. Score saved results again: `... -- rescore <report.json>... --out <folder>`.

  The Gladia run retries a clip up to three times and stops a clip after 2 minutes.
  In the result below, Gladia returned no text for 1 `zh` clip. No Gladia clip failed.
  The report files stay outside the repository, in `%LocalAppData%/Kanal/asr-bench/reports/ascend-run2/`.

Result on 2026-10-18 (AMD Ryzen 9 PRO 8945HS, CPU, 4 threads). MER is in %. "MER" is the raw
value. "MER num." is the MER with number normalisation of both texts. English kept has 150 words.
Auto room first, because it counts.

| Engine | Room | `mixed` MER (60 clips) | `mixed` MER num. | English kept % | `zh` MER (15) | `en` MER (15) | Empty `mixed` clips |
|---|---|---:|---:|---:|---:|---:|---:|
| Qwen3-ASR 0.6B | auto | 12.3 | 12.2 | 73.3 | 8.3 | 30.5 | 0 |
| Whisper turbo | auto | 19.6 | 19.4 | 72.7 | 26.1 | 31.9 | 0 |
| Qwen3-ASR 1.7B | auto | 23.1 | 23.1 | 76.0 | 19.6 | 27.7 | 1 |
| Gladia | auto | 22.8 | 22.5 | 68.7 | 27.8 | 29.8 | 0 |
| Nemotron 560 ms | auto | 25.3 | 25.4 | 36.0 | 16.5 | 38.3 | 1 |
| Qwen3-ASR 0.6B | forced | 12.0 | 12.0 | 73.3 | 8.7 | 27.0 | 0 |
| Qwen3-ASR 1.7B | forced | 14.5 | 14.5 | 75.3 | 19.1 | 24.8 | 0 |
| Whisper turbo | forced | 23.6 | 23.4 | 54.7 | 25.7 | 31.9 | 0 |
| Cohere Transcribe | forced | 25.6 | 25.4 | 30.7 | 18.7 | 25.5 | 0 |
| Nemotron 560 ms | forced | 28.1 | 28.2 | 4.7 | 15.7 | 36.9 | 3 |

The engines ran twice on the same clips. The scores of the local engines did not change between the runs.
The Gladia scores did: the first run gave 24.9 % `mixed` MER and 1 empty `mixed` clip. The cloud result varies.

Findings:

1. In the auto room, Qwen3-ASR 0.6B has the lowest `mixed` MER (12.3 %). Whisper turbo is second (19.6 %).
2. Qwen3-ASR 1.7B loses 8.6 points in the auto room (23.1 % against 14.5 % forced). It gives empty or very short texts on some clips. The 0.6B model has no such gap.
3. Four engines keep 69 to 76 % of the English words: the Qwen3 models, Whisper turbo and Gladia. The gaps among them are about 10 words of 150. They are inside the noise that finding 5 describes. Nemotron keeps 36 %.
4. A forced `zh` room does not help every engine. It raises the MER of Whisper turbo (+4.0) and Nemotron (+2.8). It also lowers the English kept rate: Whisper turbo from 73 % to 55 %, Nemotron from 36 % to 5 %.
5. The numbers are rough. The MER references keep fillers ("um", "嗯": 15 in the 60 mixed clips) and spelled letters ("i s m"). The English kept rate leaves them out. The sample has 2 speakers. A gap of a few points is not reliable. Whisper turbo looped on one clip (45 errors on 22 reference tokens, forced room).

### Transcription benchmark: Gladia, English, number-normalised scores, more test sets

The benchmark of 2026-10-17 gave error rates that were not usable. It had three causes.
Numbers written as words counted as errors. The meeting clips were synthetic Piper speech. Each
language had only 4 meeting sentences. This change addresses all three causes. It also adds the
cloud baseline and three more local models.

What changed in `tests/Kanal.AsrBenchmark`:

- **Gladia engine.** `--model gladia` streams each clip through the product `GladiaAsrProvider`
  (translation off) at real-time pace, with 1 s of trailing silence. The product sends Gladia no
  room languages, so Gladia has only the auto room. Gladia is opt-in, because it is a paid API.
  The key comes from `GLADIA_API_KEY` (process, then User, then Machine on Windows).
- **English.** Every set except `aishell4` has English. The auto room is zh/de/pl/en.
- **Number-normalised scores.** `Numbers.Normalize` turns spelled-out cardinals, decimals and
  percentages into digits in the hypothesis and in the reference (zh 两千 → 2000, de fünftausend →
  5000, pl dwa tysiące → 2000, en five thousand → 5000). The report shows the raw score and the
  normalised score side by side. Limits: no ordinals, no dates, no years read as two numbers
  ("twenty twenty-six"), no codes read digit by digit. The idioms 万一, 万万 and 千万 before 不, 别, 要 or 得
  stay text. A run like 十分 is still converted, on both sides alike.
  A bare 百 or 千 at the start of a run is read as 100 or 1000, so 百度 becomes 100度 and 百分比
  becomes 100分比. Both sides change alike. A real inverse text normaliser would remove this limit.
  A thousands separator is a no-break space, a narrow no-break space, or the mark of the language
  (comma in English, dot in German and Polish). A plain space is never a separator, so "15 300"
  stays two numbers. None of the 498 reference texts uses a plain space as a separator.
- **More candidates.** Whisper large-v3, Cohere Transcribe 03-2026 and Qwen3-ASR 1.7B (community
  export, pinned revision). Cohere Transcribe needs the clip language, so it has no auto room.
  The licence of the 1.7B export is Apache-2.0 in the
  [model card](https://huggingface.co/thieunv-asilla/sherpa-onnx-qwen3-asr-1.7B-int8/blob/69eb686fd94a4a865bb5340a3d6ac0d7f1fec0d5/README.md)
  at the pinned revision. The repository has no separate licence file.
- **Clip sets.** `fetch --sets <name,...>` fetches named sets and keeps the others. A plain `fetch`
  skips `meeting-11labs` (paid) and `commonvoice` (needs a key). An unknown set name gives exit code 2.
  A failed set, for example with no `ffmpeg`, gives exit code 1. Each set pins a revision or a dataset version.
  No audio is committed.

| Set | Languages | Clips | Source | Licence |
|---|---|---:|---|---|
| `fleurs` | zh de pl en | 20 each | FLEURS test, `google/fleurs` | CC-BY-4.0 |
| `meeting-piper` | zh de pl en | 12 each | the 12 MT benchmark sentences (4 originals, 8 translations), Piper voices | – |
| `meeting-11labs` | zh de pl en | 36 each | the same sentences, ElevenLabs `eleven_multilingual_v2`, voices Alice (f), Lily (f), George (m) | – |
| `voxpopuli` | de pl en | 25 each | VoxPopuli test, `facebook/voxpopuli` at 719aaef | CC0; raw audio: European Parliament |
| `ami` | en | 25 | AMI test meeting EN2002a, single far-field microphone | CC-BY-4.0 |
| `aishell4` | zh | 26 | AISHELL-4 test, sessions L_R003S01C02 and L_R004S01C01, channel 0 of the far-field array | CC-BY-SA-4.0 (openslr.org/111) |
| `commonvoice` | zh de pl en | 25 each | Common Voice Scripted Speech 27.0 test, Mozilla Data Collective | CC0-1.0 |

AMI and AISHELL-4 clips are single-speaker segments of 3–20 s that overlap no other segment. The
AISHELL-4 fetch reads the start of each FLAC file and decodes it with `ffmpeg` (on `PATH`). Common
Voice needs `MDC_API_KEY` and the accepted dataset terms. The archive lists `test.tsv` before the
clips, so the fetch reads only the start of the stream (cap 2 GB). ElevenLabs needs
`ELEVENLABS_API_KEY`. It sent 9,630 characters once; a clip on disk is never requested again.

Run it:

1. Fetch FLEURS and the meeting sets: `dotnet run -c Release --project tests/Kanal.AsrBenchmark -- fetch --sets fleurs,meeting-piper,meeting-11labs`.
   FLEURS gets the default 20 clips per language.
2. Fetch the other sets: `... -- fetch --clips 25 --sets voxpopuli,ami,aishell4,commonvoice`.
3. Fetch the models: `... -- fetch --candidates all --no-clips`.
4. Run: `... -- --model nemotron-3.5-asr-560ms-int8,qwen3-asr-0.6b-int8,gladia`. `--note <text>`
   adds a line to the report.

#### Results of 2026-10-18

The machine is an AMD Ryzen 9 PRO 8945HS on CPU, 4 threads per model. The runs are:

1. Accuracy phase: all sets, all models except Whisper large-v3.
2. Whisper large-v3: 5 clips per set and language, a small sample. It ran at the same time as the
   Gladia part of the accuracy phase. The CPU was shared, so its RTF is too high.
3. Speed phases (real time, streams, threads): alone on the machine.

The Nemotron 560 ms forced room on FLEURS and on meeting-piper zh/de/pl ran next to the processes of
another benchmark. Only the RTF of these 7 rows is not valid. The 160 ms model is not in this run.
PR #284 has its numbers.

Error rate in %, number-normalised, auto room (zh/de/pl/en). CER for zh, WER for de/pl/en. Cohere
and Qwen3-ASR 1.7B show the forced room (see the findings). The raw scores are in the report.

| Set | Lang | Nemotron 560 ms | Whisper turbo | Whisper large-v3 (5 clips) | Qwen3-ASR 0.6B | Qwen3-ASR 1.7B (forced) | Cohere (forced) | Gladia |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| fleurs | zh | 20.5 | 32.8 | 31.8 | 5.5 | 6.1 | 28.5 | 9.0 |
| fleurs | de | 10.7 | 6.9 | 0.9 | 9.6 | 7.1 | 8.0 | 6.0 |
| fleurs | pl | 21.2 | 13.2 | 18.9 | 50.5 | 36.6 | 18.8 | 12.3 |
| fleurs | en | 17.0 | 8.2 | 7.7 | 13.9 | 8.6 | 9.1 | 11.1 |
| commonvoice | zh | 45.0 | 44.8 | 30.7 | 9.2 | 6.8 | 31.2 | 16.8 |
| commonvoice | de | 11.6 | 22.0 | 28.0 | 17.1 | 10.4 | 14.6 | 6.1 |
| commonvoice | pl | 24.0 | 17.5 | 11.8 | 46.2 | 35.1 | 18.1 | 6.4 |
| commonvoice | en | 32.6 | 13.0 | 0.0 | 13.0 | 11.9 | 10.4 | 10.4 |
| voxpopuli | de | 15.4 | 15.4 | 9.5 | 18.8 | 13.3 | 7.4 | 11.1 |
| voxpopuli | pl | 35.5 | 37.7 | 16.0 | 40.0 | 27.5 | 16.2 | 33.5 |
| voxpopuli | en | 10.2 | 28.9 | 4.2 | 8.2 | 7.6 | 6.6 | 25.1 |
| meeting-11labs | zh | 38.3 | 39.7 | 36.8 | 15.9 | 15.1 | 37.0 | 25.6 |
| meeting-11labs | de | 21.8 | 13.5 | 11.9 | 11.6 | 17.5 | 11.0 | 14.9 |
| meeting-11labs | pl | 33.3 | 12.1 | 15.6 | 32.0 | 31.1 | 17.9 | 17.2 |
| meeting-11labs | en | 19.7 | 7.5 | 7.2 | 13.1 | 10.4 | 8.4 | 10.9 |
| meeting-piper | zh | 36.0 | 43.8 | 46.4 | 19.1 | 16.6 | 41.0 | 24.0 |
| meeting-piper | de | 28.2 | 11.8 | 15.7 | 23.5 | 15.9 | 9.4 | 17.1 |
| meeting-piper | pl | 27.5 | 11.4 | 17.8 | 47.0 | 47.7 | 21.5 | 20.1 |
| meeting-piper | en | 9.1 | 6.5 | 7.8 | 8.6 | 7.5 | 4.3 | 9.7 |
| ami | en | 20.2 | 27.1 | 22.6 | 24.6 | 25.9 | 21.7 | 52.1 |
| aishell4 | zh | 33.2 | 83.2 | 68.0 | 55.5 | 85.2 | 56.2 | 66.6 |

The engine run used the normaliser of commit 80805cb. Later normaliser fixes can change the
number-normalised column slightly. The raw column is not affected.

Speed (speed phases; RTF of the accuracy phase, offline feed):

| Model | RTF offline | RTF 4 streams (mean) | Final after speech end p50/p95 s | First partial p50 s | Peak working set MB |
|---|---:|---:|---:|---:|---:|
| Nemotron 560 ms | 0.17 | 0.31 | 2.34/3.76 | 0.95 | 1088 |
| Whisper turbo | 0.31 | 0.71 | 3.42/5.44 | 8.91 | 2885 |
| Whisper large-v3 | 1.48–1.53 (the CPU was shared) | – | – | – | – |
| Qwen3-ASR 0.6B | 0.19 | 0.30 | 2.19/3.42 | 8.02 | 2687 |
| Qwen3-ASR 1.7B | 0.34 | 0.67 | 3.62/5.51 | 9.07 | 4069 |
| Cohere Transcribe | 0.14 | 0.26 | 1.78/2.95 | 7.65 | 3780 |
| Gladia | real-time pace | – | 1.01/2.09 | 0.81 | 390 |

Offline models give no partials. Their "first partial" is the first final.

Findings:

- **Number normalisation removes a large part of the meeting errors.** Nemotron meeting-piper: en
  33.3 → 9.1, pl 50.3 → 27.5, zh 45.1 → 36.0. On FLEURS, Common Voice and VoxPopuli the change is
  small, because these sets spell few numbers.
- **No local model is best on every language.** Qwen3-ASR is best on zh (FLEURS 5.5, Common Voice
  9.2, meeting 15–19) and weak on pl (32–50). Whisper and Cohere are good on de/pl/en and weak on zh.
  Nemotron is in the middle, but it is the only streaming model with real partials.
- **sherpa-onnx 1.13.8 drops Chinese characters** from Whisper and Cohere (k2-fsa/sherpa-onnx#3964,
  fixed in #3965 after 1.13.8). Their zh CER shows the bug, not the model. No configuration
  removes it. Test again with the next sherpa-onnx release.
- **Gladia picks a wrong language** on accented or far-field speech, because the product sends no
  room languages. On AMI it wrote Welsh for 6 of 25 English clips (WER 52.1). On VoxPopuli it wrote
  Slovene, German or English for some pl and en clips. On AISHELL-4 it gave no text for 14 of 26
  clips. On clean speech Gladia is the most accurate engine (Common Voice de/pl 6.1/6.4).
  ADR 0061 (PR #291) decides that the product sends no room languages to Gladia. It accepts these errors.
- **Gladia gives the fastest finals** (p50 1.01 s after speech end against 2.34 s for Nemotron).
- **The Gladia session does not end** when the session closes during the reconnect wait.
  `GladiaAsrSession.ReceiveLoopAsync` awaits the backoff delay in its `catch`, so the cancel escapes
  and the event stream never completes. The benchmark works around it. The product bug needs its
  own ticket. The server closed 122 of 498 sessions after `stop_recording`, before the session
  close. These clips lost no text.
- **Cohere Transcribe needs the clip language.** It has no auto mode, so a mixed room cannot use it
  as it is.
- **The Qwen3-ASR 1.7B community export leaks a header** ("language Chinese<asr_text>") into the
  auto-room text of 103 of 498 clips. The auto-room scores of 1.7B in the report are not valid.
  The benchmark now removes the header. In the forced room, 1.7B scores about the same as 0.6B on
  zh. On pl it scores better (FLEURS pl 36.6 against 44.3).
- **Whisper large-v3 is not real-time** on this CPU (RTF about 1.5). Its sample is too small for a
  ranking.
- **AISHELL-4 is hard for every engine** (33–85 %). Nemotron is best there (33.2), with no empty
  text. Far-field conversational Chinese is the closest set to the real meeting room.
- **`TranscriptLanguage.Guess` works on English.** It labels 92–100 % of the English finals
  correctly on FLEURS and the meeting sets. It is lower on Common Voice, VoxPopuli and AMI (63–96 %),
  where the text is short or in a wrong language.
- **Part numbers survive badly** (loose, meeting-11labs, of 96): Gladia 53, Whisper turbo 52,
  Cohere 50, Qwen3-ASR 0.6B 34, Nemotron 4.

Cost: Gladia streamed about 1.25 h of audio, about EUR 0.85. ElevenLabs synthesised 9,630
characters once, plus about 20 characters to find usable voices.

### TranscriptLanguage labels by script before the room prior

- **Done.** This closes the ADR 0061 open item about the `TranscriptLanguage.Guess` room prior, for two cases. Issue #295.
- **Script first.** Hangul gives `ko`. Kana gives `ja`. Han characters without kana give `zh`. The room does not change these labels. Before, Han text in a room without `zh` gave the first Latin room language, for example `de`. Before, it gave `ja` only in a room that contained `ja`.
- **Latin text.** A room without a Latin language now accepts the best-scoring Latin language at one signal. If none scores, the label is `en`. Before, the label was `room[0]`, for example `zh`. The `zh` column showed the English text without a translation, and MT got the wrong source language.
- **Unchanged.** A room with a Latin language keeps the old scores and the outside-room threshold. Cyrillic keeps its room check. Issue #297 tracks the Cyrillic fix.
- **Needs PR #294.** `NemotronAsrProvider` forces the language when a room has one language, so `Guess` does not run there. English in a Chinese-only room is translated only when PR #294 removes that forcing and every final goes through `Guess`.

### Nemotron never gets a fixed language

- **Bug.** `StartAsync` passed the room language to the model as the prompt language when the room had one language. Each final skipped `TranscriptLanguage.Guess` and took the room language as its label.
- **Fix.** `StartAsync` always starts the stream with `auto`. Each final takes its label from `TranscriptLanguage.Guess`. The `forced` path and `PromptLanguage` (the zh to zh-CN and ja to ja-JP mapping) are removed. Nothing else used them.
- **Closed item.** This closes the ADR 0061 open item for `NemotronAsrProvider`. See issue #293 and PR #294.
- **Open item.** The room prior in `TranscriptLanguage.Guess` stays. ADR 0061 tracks it.

### Automatic recognition language (ADR 0061)

Transcription never limits the recognition language. Room languages set only the columns, the
dropdown and the translation targets. Speakers mix zh with en, de or pl. Before the meeting,
nobody knows which languages they will speak. The rule: the recognition language comes only from
the system's own judgement, never from a human setting.

- **Gladia** keeps `code_switching` and sends no `languages`. The code already does this.
- **Benchmarks** (PR #285) choose models by the auto room scores. A forced room is only for diagnosis.
- **Open item:** `NemotronAsrProvider` conflicts with this rule in two places. For a one-language
  room, `StartAsync` forces the prompt language. Also, `_forced ?? TranscriptLanguage.Guess(…)`
  skips the language guess. A separate ticket removes both.
- **Open item:** `TranscriptLanguage.Guess` uses the room languages as a prior for the label. A
  Latin language outside the room needs a score of 4 or more. Chinese text in a room without zh
  becomes ja. The fallback is the first room language. This changes the label, not the recognition.
  A separate ticket decides whether to keep it.

### Gladia session does not reconnect after a deliberate stop

- **Bug.** `DisposeAsync` sends `stop_recording` and closes the socket. The receive loop still waits in `ReceiveAsync`. When the server ends the connection, the loop catches a `WebSocketException`. It emits the non-fatal error "Connection lost, reconnecting" and starts a backoff.
- **How it showed.** `MeetingSession.DisposeAsync` disposes the ASR session while `PumpAsync` still reads `Events`. The false error reached `ErrorOccurred` and the operator after every meeting. The ASR benchmark (PR #285) logged it after every session.
- **Fix.** `DisposeAsync` sets the `volatile` flag `_stopping` before it sends `stop_recording`. The filter `catch (WebSocketException) when (_stopping)` ends the loop without an error and without a reconnect. A server Close frame still ends the loop through the `Close` branch and emits `Ended`.
- **Test seam.** `HangUpOnFirstWriteStream` returns EOF after the first write (`stop_recording`). It holds the next write (the close frame) for 500 ms. Without the hold, `DisposeAsync` cancelled the loop before the loop saw the EOF on Windows and macOS. The red test then passed on those systems. With the hold, the red test failed on every OS.

### Gladia session closes its event stream on every exit

- **Bug.** `GladiaAsrSession.Events` never completed when `DisposeAsync` cancelled the session during the reconnect backoff. A reader that reads `Events` to the end then waits forever.
- **How it showed.** The ASR benchmark (PR #285) hung on close. It reads `Events` to the end without a token.
- **No operator impact.** `MeetingSession` reads `Events` with a token. It cancels that token after it disposes the session. Only `tools/Kanal.Doctor` reads without a token.
- **Fix.** `ConnectAsync` runs the receive loop inside `try/finally { _events.Writer.TryComplete(); }`. One place covers every exit: normal end, cancellation in the backoff or in `_sendLock.WaitAsync`, and any other exception.
- **Test seam.** An internal constructor takes a `Func<CancellationToken, Task<WebSocket>>` that opens the socket. The test uses `WebSocket.CreateFromStream` over an empty `MemoryStream`. Its first receive throws `WebSocketException`.
- **Closed item.** The session reported "Connection lost, reconnecting" after a deliberate `stop_recording`. PR #288 fixed this. See "Gladia session does not reconnect after a deliberate stop" above.

---

## 2026-10-17

### Local transcription benchmark

`tests/Kanal.AsrBenchmark` measures the local transcription models on this machine. It does not run
in CI, because it needs the model files, the test audio and the local hardware. CI runs its scoring
tests (`AsrBenchmarkScoringTests`).

Every clip goes through the session of `NemotronAsrProvider` in 20 ms frames, as from the capture
layer. The benchmark builds the recognizer itself, so that the thread count and the execution
provider can change. A parity check runs the product provider on the meeting clips: 12 of 12 texts
were identical. Offline models get Silero VAD segments (500 ms minimum silence). A segment's text is
a final. Offline models give no partials.

It measures, per model and execution provider:

- the load time, the working set after the load, the peak working set and the peak minus the working
  set before the load;
- CER (zh) and WER (de, pl) for a room of the clip's language and for a zh/de/pl room, also over
  the clips whose reference has no digit;
- the share of finals that `TranscriptLanguage.Guess` labels correctly in the zh/de/pl room;
- how many part numbers (`KB-4471`, `X5CrNi18-10`, `IP67`) survive: strict (verbatim) and loose
  (case and separators ignored);
- the real-time factor (RTF) with the audio fed as fast as possible. RTF is the session wall time
  divided by the audio fed. For Nemotron the audio fed includes 2 s of silence padding per clip;
- with real-time pace: the decode time per chunk, the time from the speech end to the final, and
  the time from the speech onset to the first partial;
- 1, 2 and 4 concurrent sessions on one recognizer;
- 1, 2, 4 and 8 threads for the default model.

Test audio:

- FLEURS test split (`google/fleurs`, CC-BY-4.0), the first 20 clips per language at a pinned
  revision. `fetch` reads the start of each test archive as a stream, about 42 MB.
- The 12 meeting sentences of the translation benchmark. `fetch` synthesises them locally with
  Piper voices through sherpa-onnx (zh huayan, de thorsten, pl gosia). No text leaves the machine.
  Windows has no local German or Polish SAPI voice; Piper covers all three languages on every OS.

Run it from the repo root:

1. Fetch the audio and the default model, once:

   ```bash
   dotnet run -c Release --project tests/Kanal.AsrBenchmark -- fetch
   ```

2. Optional: fetch the three candidate models (2.7 GB) and the Silero VAD:

   ```bash
   dotnet run -c Release --project tests/Kanal.AsrBenchmark -- fetch --candidates all --no-clips
   ```

3. Run the benchmark:

   ```bash
   dotnet run -c Release --project tests/Kanal.AsrBenchmark -- --provider cpu --streams 1,2,4 --threads 1,2,4,8
   ```

Options: `--provider cpu,cuda,coreml`, `--model <id,...>`, `--phases accuracy,realtime,streams,threads`,
`--clips N` (clips per set and language), `--rt-clips N`, `--burn N` (busy background threads),
`--data <folder>` (default `LocalApplicationData/Kanal/asr-bench`), `--models <folder>` (default:
the Kanal models folder), `--out <folder>`. The run writes `kanal-asr-benchmark-<os>-<time>.md` and a
`.json` file with one flat row per number.

The NuGet runtime of sherpa-onnx 1.13.8 is CPU only on win-x64. A child process detects the fallback
and the report names it. For CUDA:

1. Download `sherpa-onnx-v1.13.8-cuda-13.x-cudnn-9.x-onnxruntime1.28.2-win-x64-cuda.tar.bz2`
   (478 MB) from the sherpa-onnx release. Download `nvidia-cudnn-cu13` 9.27 (436 MB wheel) from PyPI.
2. Put the DLLs from the archive's `lib` folder and the wheel's `nvidia/cudnn/bin` into one folder.
   The CUDA 13 toolkit supplies cuBLAS and the runtime through `PATH`.
3. Build with `dotnet build -c Release -p:SherpaNative=<folder> tests/Kanal.AsrBenchmark`. Then run
   with `--no-build --provider cuda`.

Results on a Ryzen 9 PRO 8945HS (8 cores, 16 threads), Windows 11, 2026-10-17:

| Model | Load s | Peak MB (process) | zh CER | de WER | pl WER | RTF | Final after speech end p50/p95 s (n=9) | 4 streams mean RTF (offline feed) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Nemotron 560 ms (default) | 2.2 | 958 | 22.3 | 12.0 | 22.5 | 0.18 | 2.67/3.74 | 0.32 |
| Nemotron 160 ms | 2.1 | 962 | 25.2 | 14.2 | 24.9 | 0.53 | 2.16/2.62 | 1.26 |
| Whisper large-v3-turbo | 2.5 | 2744 | 33.0 | 6.9 | 13.5 | 0.25 | 2.50/3.13 | 0.63 |
| Qwen3-ASR 0.6B | 3.7 | 2804 | 7.9 | 9.6 | 50.5 | 0.20 | 1.88/2.64 | 0.30 |

CPU, 4 threads, zh/de/pl room, 20 FLEURS clips per language. Two limits of these recorded numbers:
the Nemotron RTF includes 2 s of silence padding per clip, so it is higher than the true RTF; and
"Peak MB" is the working set of the whole process, not of one model. The benchmark code now divides
by the audio fed, and it reports the peak minus the baseline before the load. The follow-up PR
re-measures the full matrix. It adds English, a Gladia cloud baseline and number-normalised scoring.
The real-time columns come from 9 clips, so p95 is the maximum. Offline models give their first text
only at the segment end: 6.7–7.3 s after the speech onset (p50). Nemotron 560 ms gives its first
partial 0.84 s after the onset. The loose part-number counts below were recorded before the
word-boundary fix. The old check could match across word boundaries. The follow-up PR re-measures
them. Whisper's strict count is 1 of 4 in German and Polish: 1 of 2 in German, 0 of 2 in Polish.

Apple M4 (second session, same benchmark): CPU 4 threads RTF 0.08; CoreML about 45 % slower (RTF 0.12).
4 threads is best (8 threads: RTF 0.118). FLEURS zh CER 21.1, de WER 11.6, pl WER 20.0.

CUDA (RTX 3000 Ada laptop, partial run, 8 FLEURS clips per language): Nemotron 560 ms loads in 4.9 s.
RTF is 0.578 forced and 0.448 auto, against 0.18 on the CPU. 1/2/4 streams give a mean RTF of
0.434/0.450/0.590. The real-time decode p95 is 229 ms (CPU: 91 ms). Nemotron 160 ms reached RTF 1.283;
the run stopped there. CUDA is slower than the CPU here. The cause is not measured. Probably the
CUDA provider does not run the quantized int8 operators. They fall back to the CPU. The tensors
move between the devices for each chunk.

Findings:

- **Nemotron writes numbers as words.** "KB-4471" becomes "KB cztery tysiące czterysta siedemdziesiąt
  jeden"; "M10" becomes "M zehn". No part number survived, also with the loose check (0 of 8).
  Whisper kept 4 of 4 in German and Polish (loose). FLEURS references hold digits, so this probably
  costs Nemotron WER points there too. The recorded numbers do not separate the two faults. The
  benchmark now also scores the clips without digits; the follow-up re-run gives that number.
- **Nemotron emits Thai letters on Chinese.** 3 of 24 zh clips contain runs of "อ" where a foreign
  name was spoken (both rooms).
- **Whisper drops Chinese characters** ("摩尔多瓦的首都" → "多的首都"). Its zh CER of 33 is too high
  for this model. The cause is not investigated; the sherpa-onnx Whisper token decoding is a suspect.
- **Qwen3-ASR 0.6B is weak on Polish** (WER 44–51) but best on Chinese (CER 7.9).
- **The 160 ms chunk does not pay.** It is 3× slower than 560 ms, and it is less accurate. The final
  comes only 0.5 s earlier, because the endpoint rules dominate.
- **The final comes 2.7 s after the speech end** (p50), not 1.6 s. The rule counts blank frames, and
  the last chunk must fill first.
- **Run-to-run variance is about 25 %.** The same 6 clips at 4 threads gave RTF 0.178 and 0.228 in
  one run. Other applications ran on the machine.

Recommendations (no product change in this PR):

- Keep `NumThreads = clamp(ProcessorCount / 2, 1, 4)`. 4 threads was best on both machines; 8 threads
  gave no gain over 4 (RTF 0.260 against 0.228 here, inside the run-to-run variance).
- Keep the 560 ms model and the CPU provider. Do not ship CUDA for transcription.
- Add inverse text normalisation (number words to digits) or a code-aware post-pass before the
  translation stage. Part numbers are the meeting's key content.
- Filter Thai-script runs from Nemotron output in a zh/de/pl room.
- Re-test Whisper large-v3-turbo after the Chinese character loss is explained. It is the only
  candidate that keeps part numbers, but it has no partials and its process peaked at 2.7 GB working
  set.

---

## 2026-10-14

### The ruler magnifies like a Dock

Issue #273. The first version of the hover effect had 5 steps around the hovered tick, with no
animation, and all ticks had the same thickness and brightness.

- **Pointer, not tick.** `TranscriptRulerViewModel.PointerAt(y)` takes the pointer position in the
  strip. Each tick gets a weight of its distance `d` (in DIP) to the pointer. The curve is
  `exp(-(|d|/18)^1.3)`. An exponent of 2 gives a Gaussian. An exponent of 1 gives an exponential.
  The value 1.3 leans to the exponential: a sharper peak and a heavier tail. The next tick keeps
  67% of the rise, where a Gaussian keeps 78%. A tick four ticks away keeps 8%, where a Gaussian
  keeps 2%. The weight is 1 at the pointer. The spread is the 18 DIP in the formula. A tick more
  than 4 spreads (72 DIP) away has weight 0. The hovered row no longer decides the tick under the
  pointer, so the curve moves between two ticks without a jump. `Hover(tick)` now only drives the
  preview card.
- **Three values per tick.** `Reach` (length), `Thickness` and `Glow` (opacity) are each a blend
  from the resting value to the peak by the weight. Rest: 10, 1, 0.55. On screen: 16, 2, 0.9.
  Peak: 40, 3.5, 1. A tick on screen is never weaker than its on-screen value. `Reach` and
  `Thickness` travel in one value, `TickShape`. One pointer move notifies each tick once.
- **Skew while the pointer moves.** The view model keeps a skew between -1 and 1 from the pointer
  speed. The speed that gives a full skew is 350 DIP/s. A filter with a time constant of 90 ms
  smooths the skew. On the side the pointer moves towards, the spread shrinks to 60% of 18 DIP at a
  full skew. On the side the pointer left, it grows to 240%. The tick under the pointer has weight 1
  at any skew. A pointer that stops thus gives the even shape in about 0.3 s.
  - `Relax()` pulls the skew to 0 only when the pointer has been still for 50 ms. A frame between
    two pointer events must not pull a moving pointer's skew down, or the skew would depend on
    where the frames fall between the events.
  - The speed and the decay use two time stamps. A move after the last one by less than 1 ms gives
    no speed. A pointer that leaves the strip resets the skew.
  - A move of 10 DIP/s counts as slow: the skew is 0.03 and the two sides differ by 0.7 DIP.
  - The tests give the view model a `TimeProvider` they control.
- **Drawn values, no transition.** Each tick has target values (`Shape`, `Glow`) and drawn values
  (`DrawnShape`, `DrawnGlow`). The view draws the drawn values. `Relax()` moves them towards the
  targets with an exponential filter. The time constant is 15 ms to grow and 60 ms to shrink, so a
  tick grows fast and eases back. The filter does not depend on the event rate. A XAML transition
  does: each pointer event restarts it. A recording with transitions showed the bump 100 DIP behind
  a fast pointer, with the tick under the pointer still at its resting length.
  - The ruler raises `NeedsFrame` whenever it is settling. The view then calls
    `TopLevel.RequestAnimationFrame`, and each frame calls `Relax()` on both rulers. The frames
    stop when no tick is settling. A timer would run when nothing needs drawing, and it would keep
    the view alive.
  - A tick whose on-screen state changes is drawn at once. The rest of the bump keeps easing, so a
    new sentence or a scroll does not make it jump.
- **Drawing.** A tick is a fixed 28 x 3.5 rectangle (`TickWidth`, `TickHeight`). Its length and
  thickness are a scale transform (`TickScale`) from `DrawnShape`, so a frame never starts a layout
  pass. The peak of 40 DIP is wider than the 30 DIP column. The scale draws outside the layout
  box, 5 DIP on each side. The `ItemsControl` of the ruler clips by default, and it cut the peak to
  30 DIP in a render of the whole window. It has `ClipToBounds="False"` now, and a test checks that
  no ancestor of a tick clips. The view sends the pointer position (`PointerMoved`) and the exit
  (`PointerExited`).
- **Contrast trade-off.** The operator asked for dim resting ticks. The ruler sits only on Sheet.
  There a resting tick has 1.9–2.3:1 contrast, below the 3:1 of `ui-design.md`. The design
  document now records this as the one exception. On-screen ticks reach 3.1–4.1:1 and the tick
  under the pointer 3.5:1 or more.
- **Known limit.** The ruler that is not shown keeps its last pointer position. This matters only
  if the shown ruler switches by keyboard while the pointer rests on the strip. The next pointer
  move or leave corrects it.
- **Tests.** `TranscriptRulerTests` cover the resting values, the peak at the pointer, the
  symmetric fall-off, no jump between two ticks, far ticks at rest, leave, the on-screen floor,
  resize, one notification for each tick, the skew in both directions, a slow move, the settling,
  the reset, the drawn values (grow, shrink, settle, leave, a fast move), no jump on a new
  sentence or a scroll, the frame request, and a steady speed reading. `ColumnScrollWiringTests`
  cover the pointer in the real view, the animation frames, and the clipping.

### Recommended badge on the Translation tab

The model row shows a *Recommended* pill next to the name of the first `LocalModelCatalog` entry.

- **No catalog field.** `ModelItemViewModel.IsRecommended` is true when the row id equals
  `LocalModelCatalog.Models[0].Id`. The catalog already states the rule: the first entry is the
  recommended default. A second source of truth could drift from the row order.
- **Translation rows only.** The *None* row and the transcription (ASR) rows never show the pill.
  Only the `LocalModelInfo` constructor sets `IsRecommended`. The ASR list has no recommendation.
- **Colours.** The pill uses `BrandWash` for the fill and `Brand` for the text. Both exist in the Light
  and Dark variants, so no new resource is needed.
- **Text.** The key `settings.model.recommended` exists in en, zh, de and pl.

### Hy-MT2 1.8B is the recommended local translation model

`LocalModelCatalog` has a new first entry: `hy-mt2-1.8b` (Tencent Hy-MT2 1.8B, Q4_K_M, 1133080448
bytes, Apache-2.0). The first entry is the recommended model. The other three entries stay.

- **Measured.** The test used the production prompt on 12 zh/de/pl meeting sentences, 2 targets each.
  chrF: Hy-MT2 55.5, Qwen3.5 2B 42.6, Qwen3.5 4B 57.3. All 12 part numbers stayed correct.
  Latency per sentence (2 targets) on a Vulkan GPU: Hy-MT2 1.19 s, Qwen3.5 2B 2.05 s, Qwen3.5 4B
  3.76 s. On an idle CPU: 2.49 s, 2.93 s, 5.96 s.
- **No reasoning prefill.** `AssistantPrefill` is null. A Qwen-style `<think>` prefill lowered chrF
  from 55.5 to 48.0.
- **Runtime.** The architecture is `hunyuan-dense`. It runs on LLamaSharp 0.27.0 without a change.
- **No change for existing users.** `ActiveTranslationModelId` null means *None* (cloud
  translation), not the first catalog entry. An existing id still resolves by `Find`. Only the row
  order in Settings and the *recommended* position change. A new install does not select Hy-MT2
  by itself.
- **Not added: HY-MT1.5.** The Tencent HY Community License excludes the EU, the UK and South Korea.
  Hy-MT2 uses plain Apache-2.0.
- **Licence list.** `OpenSourceNotices` lists software packages only, not models. The model row in
  Settings shows the licence of each model, so Hy-MT2 needs no extra entry there.

### Cloud translation with DeepL (ADR 0060)

*Local · Cloud* runs when a DeepL key exists. `DeepLMtProvider` is a new `IMtProvider` in
`Kanal.Providers.DeepL`. The orchestrator is unchanged. Only `PipelinePlanner` chooses the vendor.

- **The planner resolves the key.** Local transcription with cloud translation needs a stored key
  or the `DEEPL_API_KEY` variable. Without a key the mode row says *no cloud translation key — add
  one in Settings*. The row names no vendor. *Cloud · Cloud* is unchanged: Gladia translates
  inside its own session and ignores the DeepL key.
- **Settings holds the key.** The *Translation* tab has one masked field. The key is stored in
  `settings.json` as an `ApiKeyEntry` with provider `deepl`, like the Gladia keys.
- **One request per target language.** The requests run in parallel. Recent finals go in DeepL's
  `context` parameter. DeepL does not bill that parameter. A key that ends in `:fx` uses
  `api-free.deepl.com`. Other keys use `api.deepl.com`.
- **Codes.** zh is `ZH-HANS` as target and `ZH` as source. en is `EN-GB` as target and `EN` as source.
  A language outside DeepL's target list is skipped, and the other languages still translate.
- **Errors.** `MtProviderException` carries a code. 456 maps to *quota used up*. 403 maps to *key not
  accepted*. 429, every 5xx, a timeout and a network error map to *service unavailable*
  (`mt.unavailable`). `AsrEvent.Error.Code` carries the code to the host. The host shows a message in
  the operator's language. A 400 keeps the English message.
- **One warning per meeting for 403 and 456.** After the first 403 or 456, the provider sends no
  more requests and returns no translations. The planner builds a new provider for the next meeting.
  A timeout or a 5xx does not latch: the next line tries again.
- **One shared `HttpClient`.** Every DeepL provider uses one static client with a 15 s timeout.
- **Not built:** formality setting, glossary, usage and cost display, a second vendor.

### Keypoints

The tab "Points and decisions" and the menu item "Pin to Points" are now **Keypoints** and **Pin to Keypoints**.

- **Names.** English "Keypoints", Chinese "要点", German "Kernpunkte", Polish "Kluczowe punkty".
- **Strings only.** The i18n keys and the C# identifiers keep their names (`assistant.tab.points`, `PointsTab`, `PinToPoints`).
- **Item kinds.** The item labels POINT, PROPOSAL and DECISION stay. They name the kind of one item, not the tab.
### Bubble menu

The transcript menu now opens on a right-click anywhere on a bubble.

- **Target.** The bubble border carries the shared `UtteranceMenu`. The border has a transparent background, so the padding and the header receive the click.
- **Text.** On a line, the menu uses the selection or the whole line, as before. On the bubble, it uses `BubbleViewModel.Text`: the translation in a translation column, the source in the ORIGINAL column.
- **One menu.** A line handles the context request first and marks it handled. The bubble menu does not open then.
- **Pin item.** Headless tests open the menu on a final, translated bubble: first open, reopen, a move between bubbles and a Demo session. Pin is enabled each time.
  Pin stays disabled for a partial line, a line that waits for its translation, and a browsed transcript (no pin handler).

### All target languages in one batch

Before, `LlamaSharpMtProvider` translated the target languages one after the other. Each call also
made a new llama.cpp context through `StatelessExecutor`. Now:

- The provider sends all target prompts in one call to `ITextGenerator.GenerateAsync(prompts)`.
- `LlamaCppBackend` decodes them as parallel sequences in one `BatchedExecutor`.
- The executor stays alive between calls, so a call no longer makes a new context.
- `BatchedExecutor` never reuses a sequence id. llama.cpp rejects an id at or above `SeqMax` for
  recurrent and hybrid models such as Qwen3.5, and at or above 256 for the others. The backend makes
  a new executor before `SeqMax` ids are used. This is right for both kinds of model.
- `SeqMax` is 8: two calls with 4 targets, and a new context about every 4 sentences.
- A hybrid model allocates `SeqMax` recurrent cells for the whole life of the executor. This is an
  estimate from the model configs, not a measurement: about 310 MiB at 16 cells for Qwen3.5 2B and
  about 800 MiB for 4B. At 8 cells it is about half. Hy-MT2 and Gemma 3 cost almost nothing.
- The benchmark is the regression check for the id budget. It makes more than 8 calls on Qwen3.5.
  Before the fix, the third call failed with `NoKvSlot`.

Measured with Vulkan on an RTX 3000 Ada Laptop GPU, one sentence in flight (seconds per sentence):

| Model | 2 targets before → after | 3 targets before → after | 4 in flight utt/s before → after |
|---|---:|---:|---:|
| Hy-MT2 1.8B | 1.26 → 0.39 | 1.90 → 0.45 | 0.81 → 2.22 |
| Qwen3.5 2B | 1.26 → 0.41 | 1.79 → 0.56 | 0.80 → 2.25 |
| Qwen3.5 4B | 2.02 → 0.95 | 3.15 → 1.21 | 0.49 → 1.11 |

The chrF stays the same within the run-to-run noise (±1.5). The run used `SeqMax` 16.

### Local translation on the GPU

Before, Kanal referenced only `LLamaSharp.Backend.Cpu`. On Windows and Linux every layer ran on the
CPU, and `GpuLayerCount = 999` had no effect. Now:

- `LLamaSharp.Backend.Vulkan` is always in. It needs only the GPU driver and works with NVIDIA, AMD
  and Intel GPUs. It adds about 20 MB to the MSI download and 65 MB to the install folder.
- Apple silicon uses Metal. The osx-arm64 build in `LLamaSharp.Backend.Cpu` already contains it.
- `LLamaSharp.Backend.Cuda12` is optional (`-p:KanalCuda=true`). It adds about 600 MB and needs the
  CUDA 12 toolkit, so it is not in the installer.
- LLamaSharp selects the library: CUDA, then Vulkan, then CPU. It falls back when a library does not
  load. `LlamaAcceleration` reads the loaded library and `llama_supports_gpu_offload()`, and logs
  the result as `Accelerator`.
- `KANAL_ACCELERATOR=cpu|vulkan|cuda` forces one library. With `cpu`, no layer goes to the GPU.

Limits:

- LLamaSharp tries Vulkan only when `vulkaninfo --summary` runs. On Linux this needs `vulkan-tools`.
- LLamaSharp 0.27 `DryRun` always returns null libraries. Do not use it to detect the backend.

### Local translation benchmark

`tests/Kanal.Benchmark` measures the local translation models on this machine. It does not run in CI,
because it needs the model files and the local hardware.

It sends 12 meeting sentences (4 each in zh, de and pl) through the production path:
`LlamaSharpMtProvider` → `LlamaSharpTextGenerator` → llama.cpp. Each sentence goes to the two other
languages. The report gives, per model:

- the load time of the weights;
- the mean sentence chrF against the reference translations in `Corpus.cs`;
- how many translations keep every part number (`KB-4471`, `X5CrNi18-10`, `IP67`) verbatim;
- script leaks (CJK in a de/pl output, no CJK in a zh output) and empty outputs;
- for N sentences in flight, the average and p95 latency per sentence and the throughput;
- the latency per sentence for 1, 2 and 3 target languages, with one sentence in flight.

Two different kinds of load:

- **Target languages.** Each sentence goes to every other meeting language. The provider decodes
  all targets of a sentence in one batch. On a GPU, 3 targets take little more time than 1. The
  corpus has English references too. They serve the 3-target latency sweep, where the third target
  is English. The benchmark does not score English output. The quality columns use the two meeting
  targets only.
- **Sentences in flight.** N streams copy a meeting where a new final arrives while earlier finals
  still translate. Each stream sends its next sentence when the previous one is done, so the model
  is always busy. The generator runs one request at a time. Thus the latency with N sentences in
  flight is about N × the latency with one, and the throughput (utt/s) is the real capacity number.
  The quality columns use only the first stream of the first level.

Run it:

1. Download the models in Kanal Settings, or download other GGUF files.
2. Run the benchmark from the repo root:

   ```bash
   dotnet run -c Release --project tests/Kanal.Benchmark -- --gguf D:/models/Hy-MT2-1.8B-Q4_K_M.gguf --streams 1,2,4
   ```

Options:

- `--models <folder>`: the folder with the catalog models. The default is `%APPDATA%/Kanal/models`.
- `--gguf <file>`: an extra model. Repeat it for more models.
- `--gguf-nothink <file>`: an extra Qwen3 reasoning model. The benchmark skips its reasoning turn.
- `--streams 1,2,4`: the levels of sentences in flight.
- `-p:KanalCuda=true` (before `--`): add the CUDA 12 backend. Vulkan and Metal are always in.
- `KANAL_ACCELERATOR=cpu` (environment): force the CPU, to compare it with the GPU.

The report goes to `kanal-benchmark-<timestamp>.md` in the current folder.

Smaller candidates to measure (HF API, 2026-10-14):

| Model | GGUF file | Size | Licence | Note |
|---|---|---:|---|---|
| Hy-MT2 1.8B | `tencent/Hy-MT2-1.8B-GGUF` · `Hy-MT2-1.8B-Q4_K_M.gguf` | 1.13 GB | Apache-2.0 | Dedicated MT model, zh/de/pl. Newer than the llama.cpp in LLamaSharp 0.27.0: check that it loads. |
| HY-MT1.5 1.8B | `tencent/HY-MT1.5-1.8B-GGUF` · `HY-MT1.5-1.8B-Q4_K_M.gguf` | 1.13 GB | check LICENSE | Same architecture (`hunyuan-dense`), older GGUF. |
| Qwen3.5 0.8B | `unsloth/Qwen3.5-0.8B-GGUF` · `Qwen3.5-0.8B-Q4_K_M.gguf` | 0.53 GB | Apache-2.0 | No reasoning by default. Speed floor; Polish expected weak. |
| Qwen3 1.7B | `unsloth/Qwen3-1.7B-GGUF` · `Qwen3-1.7B-Q4_K_M.gguf` | 1.11 GB | Apache-2.0 | Reasoning model: use `--gguf-nothink`. |

Rejected: LFM2.5 1.2B, SmolLM3 3B and Llama 3.2 1B do not support Polish. TranslateGemma has no model
below 4B. Gemma 4 E2B and Gemma 3n E2B are over 2.5 GB.

## 2026-10-13

### Post-meeting speaker separation ([#108](https://github.com/TONiiV/Kanal/issues/108), ADR 0055 slice 3)

The sidebar menu of a recorded meeting has *Re-identify speakers*. It runs sherpa-onnx `OfflineSpeakerDiarization` on `audio.wav` and gives each final utterance a new tag.

- **Runtime.** The new project `Kanal.Providers.LocalDiarization` references `org.k2fsa.sherpa.onnx` 1.13.8. This is the package and version of PR #181. `SherpaSpeakerDiarizer` is the only class that touches the native library.
- **Models.** One default pair, no picker ([#179](https://github.com/TONiiV/Kanal/issues/179)). The first run downloads both files through `ModelDownloadManager` and checks SHA-256.
  - Segmentation: pyannote segmentation 3.0, MIT, 5,992,913 bytes. The GitHub release has only a `.tar.bz2`, and the BCL has no bzip2. The catalog now takes the plain `model.onnx` from Hugging Face, pinned to commit `9403a69`. This closes open item 1 of the slice-2 entry below.
  - Embedding: 3D-Speaker CAM++ zh/en advanced, Apache-2.0, 28,281,164 bytes, from the GitHub release. Slice 6 ([#111](https://github.com/TONiiV/Kanal/issues/111)) replaces it after zh/de/pl measurements.
- **Mapping.** Each utterance takes the diarized speaker with the largest total time overlap. Tags are `D01`, `D02`… in the order that people first speak. An utterance that no turn covers keeps its original tag. The stored view gives each tag a palette colour by first appearance, as before.
- **Timing.** The ASR clock and the recording both start on the first accepted frame. Both skip a pause. So `TStartMs` is the offset into `audio.wav`. A Gladia reconnect restarts the ASR clock but not the recording. Utterances after a reconnect can map to the wrong turn.
- **Non-destructive write.** `transcript.jsonl` is never rewritten. The result goes to `speakers.json` beside it: a map from utterance id to new tag. `StoredTranscript.Utterances` applies the map. Delete `speakers.json` to get the original tags back.
- **Why not `Speaker.MergedFrom`.** ADR 0055 decision 4 keeps the original tag through `MergedFrom`. That works for a merge of many tags into one. Gladia gives one tag, `S01`, for the whole meeting. Separation splits that one tag into many speakers. `MergedFrom` cannot express a split, so a per-utterance sidecar keeps the original instead.
- **Speaker count.** *Re-identify speakers* is a submenu. *Not sure* is the first item, then 2 to 8 people. A number goes to `NumClusters`. *Not sure* passes no count, and clustering then uses the threshold 0.8 (`SherpaSpeakerDiarizer.Clustering`). The count input in the Speakers tab stays in [#110](https://github.com/TONiiV/Kanal/issues/110).
- **Why 0.8 and *Not sure* first.** The first real test had 3 people. The library default threshold 0.5 gave 47 tags. The diarization benchmark ([#111](https://github.com/TONiiV/Kanal/issues/111), PR #286) then measured both paths:
  - Without a count, 0.8 gave the lowest DER: 13.5 % on 62 synthetic meetings and 8.1 % on the scripted 6-speaker meeting, against 23.3 % and 28.9 % at 0.5.
  - With a count, sherpa often returned fewer clusters than asked (17 of 62 meetings). Two similar voices merge, and the operator cannot split them. The real 3-person meeting with count 3 got 2 tags.
  - A false extra speaker costs one merge; a false merge cannot be undone. So *Not sure* is the default choice.
  - The real recording still got 17 tags at 0.8. A real room is harder than TTS audio.
- **Memory (PM decision, 2026-10-13).** The run reads the whole recording into one `float[]`: about 230 MB per hour, plus the PCM bytes. There is no chunking yet, and this is accepted for now. Chunking would also split the global clustering. The native call is synchronous and runs on a worker thread. It has no cancel; the run is manual, so the operator skips it by not starting it.
- **Start during a run (PM decision, 2026-10-13).** The operator can start a meeting while a run is active. Start is not blocked.
- **Model check.** sherpa-onnx 1.13.8 does not check the native handle and aborts on a model it cannot open. `SherpaSpeakerDiarizer` checks before the native call. A missing model file throws. On Windows, a model path with non-ASCII characters also throws, because the library marshals the path as ANSI. The row then shows the *failed* status line, and the host keeps running.
- **Exports.** A `.kl` bundle carries `speakers.json`, and import accepts it. The bundle's `transcript.md` and the Markdown export of the just-stopped meeting use the new tags. `transcript.jsonl` keeps the original tags.

Open items:

1. Names typed by hand are not stored with a meeting yet, so decision 5 has nothing to protect. The speaker tab PR owns this.
2. On Windows, a user name with non-ASCII characters (for example `Łukasz`) gets a clear *failed* message, not a result. A later fix copies the models to an ASCII path or uses a UTF-8 sherpa-onnx API.
3. Hugging Face and GitHub release downloads can be blocked in mainland China.
4. The speaker tab of the just-stopped meeting still lists the live tags.

### The ruler shows the screen and pages through the transcript

Issue #268. The reference is the message navigator of a chat app.

- **Colour stays.** A tick keeps the colour of its speaker. The emphasis comes from length and
  thickness, not from opacity. Thus every tick stays at 3:1 or more (`ui-design.md`).
- **In view.** The view reports the utterance ids of the bubbles on screen to
  `TranscriptRulerViewModel.SetVisible`. Their ticks get `IsInView`: reach 16 and height 3. This
  replaces the "newest sentence" emphasis (`IsCurrent`). At the live edge the emphasis is at the bottom.
- **On load.** A column reports its visible rows when it loads. Without this, a room that opens
  with sentences in it shows no emphasis and no arrows until the first scroll.
- **Reference column.** The leftmost shown column decides what is on screen. Rows in other
  languages have other heights, so one column must decide. The arrows use the same column.
- **Dock magnification.** `Reach` is a view-model value. The hovered tick reaches 28, the next
  ticks 21 and 15. A tick never gets shorter than its in-view reach.
- **One centre line.** The ticks and the arrows share the centre line of the ruler column. A
  tick grows from that line to both sides. The down arrow follows the last tick
  (`TrackLength`), with the same gap as the up arrow above the first tick.
- **Arrows.** `PageUpCommand` brings the last sentence above the screen to the bottom of the
  screen. `PageDownCommand` brings the first sentence below the screen to the top. A sentence cut
  by the edge of the screen counts as not seen, so the arrow lands on it. The view reports the
  whole rows next to the visible rows. When no row is whole, two cut sentences are the targets.
  One lone cut sentence is taller than the screen; the arrow then steps past it. A page jump does
  not mark a jump target.
- **Order.** The page targets follow tick order, and a tick is added when its sentence becomes
  final. The current providers finalise sentences in the order they start. A provider that
  finalises out of order can make an arrow skip a sentence. Then insert ticks by start time.
- **No reflow.** A disabled arrow keeps its space and hides only its glyph. The strip height does
  not change when an arrow turns on or off.
- **Tests.** `TranscriptRulerTests` (in view, reach, page targets, arrow state) and
  `ColumnScrollWiringTests` (scrolling marks the ticks; the arrows page without a skip).

### Pin to Points

The transcript menu has a third item, **Pin to Points**. It adds the line to the Points tab.

- **Core.** `MeetingInsights.Pin(utteranceId, text)` records a confirmed `Point` in the topic
  `PinnedTopic`. The utterance is the source. A second pin of a pinned utterance returns null. A
  dismissed (unpinned) pin allows a new pin. An analyst point on the same utterance does not block it.
- **Host authority, text only.** Pins live in `MeetingInsights` in memory on the host, like analyst
  points. They do not reach the relay, the room snapshot or the meeting record.
  **Open decision:** saving pins in the meeting record changes the record schema. A human must decide this.
- **Panel.** `AssistantViewModel.Pin` refreshes the list. A pinned item shows "PINNED", the speaker
  and the time of the utterance, and the pinned text. Its cross button unpins. The list shows
  without a connected analyst when at least one point exists. `ShowNoAnalystNote` hides then.
- **Menu.** `ColumnViewModel` takes a pin handler. A browsed transcript passes none, so the item is disabled.
  The item gets the same `CommandParameter` as the copy items: the selection of the clicked line, or the whole line.
  The pin keeps that text.
- **Final lines only.** `CanPin` needs a final line (`!IsPartial`) with its translation (`!AwaitingTranslation`).
  The pin text never updates, so a partial line or a "…" placeholder cannot be pinned.
- **Reserved topic.** `MeetingInsights.Record` refuses the topic `PinnedTopic`. The topic alone marks a pin.
- **Language switch.** `MainViewModel` calls `Assistant.Refresh()`, so the pinned labels change language.
- **Not here.** "Ask the agent" waits for the meeting agent PR (#248).
- **Tests.** `PinnedPointTests` (Core) and `PinToPointsTests` (UI).

### Selectable transcript lines

The translation line and the source line of every utterance are selectable text.

- **`SelectableTextBlock`.** Both lines use it in `MeetingRoomView`. The styles keep the same fonts,
  sizes, line heights and muted partial colour. Selection stays inside one line. It does not cross utterances.
- **One shared menu.** The `UtteranceMenu` resource is a `MenuFlyout`. It replaces the default menu of the
  control. A new item is one `MenuItem` in the resource plus one command on `BubbleViewModel`.
- **Menu text.** The `Opening` handler of the flyout reads the clicked line from `FlyoutBase.Target`.
  It gives the selection of that line, or the whole line, to every item as `CommandParameter`.
  A new item needs no code for this.
- **Copy.** It copies the text of the menu. **Copy with speaker and time** writes
  `[hh:mm:ss] Speaker: text` with the same text. The time is `TStartMs` of the utterance.
- **Keys.** The control itself handles Ctrl+C and Ctrl+A.
- **Clipboard seam.** `MainWindow` sets `MainViewModel.WriteClipboard`. Columns pass it to bubbles.
  Tests use a fake.
- **Tests.** `TranscriptCopyTests`: the text of the menu on the translation line and on the source line,
  the speaker-and-time format, the menu items, and Ctrl+A.

### Download ring in the Settings model rows

A Settings model row that downloads shows the same ring as the status bar.

- **One ring control.** `DownloadIndicatorView` has a `Bare` property. With `Bare="True"`, the pill
  never shows its text. The row uses it in the place of the Download button, 28 DIP, with the model icon.
- **One view model.** `ModelItemViewModel.Download` is a `DownloadItemViewModel` for the row.
  The row ring and the tray ring share `RingSweep`, `CancelCommand` and the icon name.
- **One progress text.** `ModelItemViewModel.ProgressLabel` ("42% · 286 / 682 MB") feeds the tray
  summary and the row status text. The row error text still replaces it after a failure.
- **Removed:** the Cancel button of the row, and the `settings.model.cancel` and
  `settings.model.downloading` strings.
- **Tests.** `DownloadTrayTests`: row and tray say the same progress, the row keeps its failure
  message, the row ring has the tray icon and cancels the row.
- **Centred glyph.** The ring grid sets `UseLayoutRounding="False"`. At 150% scale, layout rounding moved
  the glyph 1 px up and left of the ring centre. Pixel position has no test; the fix is checked by eye.

### Download indicator in the status bar

A running model download shows at the right end of the main window status bar. Design reference:
`design/download-indicator-demo.html`.

- **`DownloadTray` feeds the indicators.** It watches `IsDownloading` on every `ModelRows` row except the None translation row.
  A row that starts downloading adds a `DownloadItemViewModel`. A row that stops downloading sets
  the item to Done, Cancelled or Failed, and a `TimeProvider` timer removes it after 3 s, 2 s or 8 s.
  A diarization row joins with one more `Watch(row)` call. Its icon name comes from `ModelItemViewModel.Download`.
- **Collapsed:** 28 DIP circle. A progress ring surrounds the model icon (`transcript`, `translate`).
- **Pointer or keyboard focus:** the ring stays at the right end. Its centre turns into a cross.
  The pill grows to the left and shows "name · 42% · 286 / 682 MB". The cross cancels the row,
  like Cancel in Settings. The expansion snaps; it has no width animation.
- **Done, cancelled, failed:** green ring with a tick, grey ring with a dash, red ring with "!".
  A failed item shows the reason on hover. The row shows its Download button again in Settings.
- **Settings open:** the indicator stays visible. Settings is modal, so it only shows progress.
- **New brush `Done`** (Light and Dark) in `App.axaml` and the colour table of `ui-design.md`.
- **Tests.** `DownloadTrayTests` use a manual `TimeProvider`: item appears, summary text, cancel
  through the indicator, the three end states and their auto-hide, restart replaces the item.

### Downloads survive the Settings window

Closing Settings no longer cancels a model download.

- **`ModelRows` owns the model rows.** It holds the translation and transcription
  `ModelItemViewModel` rows, with the download state, progress and cancellation token of each.
  `MainViewModel` creates it and exposes it as `ModelRows`, so it lives as long as the application.
  The sidebar passes it to each `SettingsViewModel`. A reopened window shows the same row
  instances: live progress, a working Cancel, and no second Download button.
- **The mode list follows a finished download.** `MainViewModel` watches `IsDownloaded` on every
  row. When it turns true, `MainViewModel` calls `RefreshPipelineStatus()`. The local modes and
  "Generate title" become available without opening Settings again.
- **Explicit Cancel and app exit still cancel.** `MainViewModel.Dispose()` calls
  `ModelRows.CancelAll()`.
- **`CancelDownloads` is now `OnWindowClosed`.** It stops the microphone test, the device
  listener and the language subscription. It no longer touches downloads.
- **Tests.** `SettingsViewModelDownloadTests`: closing keeps the download running, reopening shows
  the same row and progress, and `Dispose` cancels. `TranslationStatusTests`: a finished download
  makes the mode available. Tests that build `SettingsViewModel` without rows get their own rows.

### One transcription model

`AsrModelCatalog` ships one chunk size: 560 ms. The 160 ms and 1120 ms packages can return if measurements ask for them.
Settings shows one row without the selector. The licence note uses the muted `Ink3` brush. A saved 160 ms or 1120 ms id gives the default.

### Project icon chooser (PR #251)

Choosing an icon in Project settings did nothing. The icon now changes.

Cause, proven by CI run 38342718637: the glyph button had a `Command` bound through `$parent[Window]`.
That binding resolved while the flyout was open. The test asserted a non-null `Command` before the click.
The click still left `Glyph` null. Avalonia raises `Click` before it reads `Command`.
The `Click` handler called `Hide()`. `Hide()` removed the popup from the logical tree and unbound `Command`.
No command ran.

Fix: `OnGlyphClick` runs `ChooseGlyphCommand`, then hides the flyout. Do not restore the `Command` binding.
Test: `ClickingAGlyphInTheFlyoutChoosesItAndSaveStoresIt`.

### Local transcription runs (ADR 0053, slice C-5)

`PipelinePlanner` resolves `StageKind.Local` transcription to `NemotronAsrProvider`. *Local · Local*
is available when a transcription model and a translation model are downloaded. *Local · Cloud*
stays blocked. Its only reason now is the missing standalone cloud translator. `reason.localasr`
is removed. *Resolved on 2026-10-14: DeepL is the standalone cloud translator (ADR 0060).*

- **No model chosen means the recommended model.** Settings shows the 560 ms model as selected, so
  the planner uses it too. The mode row says "not downloaded" until every part is on disk.
- **A saved model id that the catalog no longer lists is the recommended model.** The planner does
  not report an unknown model. A saved 160 ms or 1120 ms id therefore works after the catalog drops
  those models. The two "unknown transcription model" strings are removed.
- **Warm-up covers both stages.** Start loads the transcription model, then the translation model.
  Each load has its own status line. A failed load of either model stops the Start.


### The ruler draws one tick per sentence

Part of #103.

- The transcript ruler draws one tick for each final utterance. Partial utterances get no tick. The tick uses the colour of its speaker.
- A tick no longer stands for a speaker turn. The speaker-turn grouping, the 72-slot fold and the grey `TickMixedColor` are deleted.
- The pitch is 9 px while all ticks fit at 9 px. When they no longer fit, the real height of the strip is shared equally between all ticks. This happens at about 70 ticks in the default window. The view reports that height after each layout. The rows never add up to more than the strip, so the newest tick stays visible, also in a small window. A one-hour meeting fits without a scroll, and the ticks may touch.
- When the ticks share the strip, a new sentence moves every earlier tick up a little. This is the price of keeping each sentence reachable. A row covers the strip between two neighbours, so a click always lands on the nearest tick.

### Nemotron provider (ADR 0053, slice C-4)

`NemotronAsrProvider` runs Nemotron 3.5 ASR Streaming through sherpa-onnx 1.13.8 in process. No mode
resolves to it yet. Slice C-5 connects it to `PipelinePlanner`.

Measured on the real model: 560 ms int8, CPU, 4 threads, Apple M4. The test fed 20 ms frames, as the
capture layer does. Load takes 0.7–1.6 s. The real-time factor is about 0.09: 28.6 s of zh/de audio
took 2.3 s. The provider runs on CPU only. Polish is not measured, because this Mac has no Polish
voice for a test clip.

`doctor asr <wav> [modelsDir]` downloads the default model if needed, transcribes the WAV and prints
a Markdown report. `local-asr-windows.yml` runs the Core tests and `doctor asr` on a hosted Windows
runner for every PR that touches the provider. The workflow posts the report as a PR comment. That
runner has no NVIDIA GPU, so CUDA stays unverified until a GPU machine runs `doctor asr`.

Four things the ADR did not anticipate, all found by running the model:

- **The model does not report the language it heard.** The language is an input (a prompt id).
  `auto` is the id for decoding without one. So `Caps.AutoLanguageDetect` is `false`.
  sherpa-onnx filters `<de-DE>`-style tokens out of the result. A patched build recorded the raw
  token sequence and showed no such token in any frame. That test used `auto`, `de-DE` and `zh-CN`
  on seven synthesised de/en/zh utterances. So upstream has nothing to expose. A room of one
  language forces that language (`zh` → `zh-CN`, `ja` → `ja-JP`). Any other room decodes with
  `auto`. `TranscriptLanguage` then reads the source language back from the text. It checks the
  script first. Then it checks distinctive letters and stopwords in every Latin language it knows.
  A room language wins a tie. A language outside the room needs two signals (a score of 4). It was correct on every test sentence. A short Latin sentence with no
  signal falls to the room's first Latin language. 2026-10-14: the check first counted only the
  room's languages. An English sentence in a zh/de/pl room was labelled Polish, because "to" is a
  Polish stopword.
- **The first second of a stream is lost.** Speech that starts at sample 0 disappeared ("Alles hat
  ein Ende." gone; with 300 ms of lead-in, "Alice hat ein Ende"). The stream is primed with one
  second of silence when it is created. Priming again after an endpoint reset made things worse:
  the padding counts as trailing silence and fired the next endpoint mid-sentence.
- **Endpointing counts blank frames, not silence.** A stretch the model cannot transcribe — a
  spoken part number — produces blanks, and with sherpa's 1.2 s rule a German sentence was cut at
  "für K X", losing the number and the start of the rest. Rules are 2.4 s (nothing heard) and 1.6 s
  (after speech), 20 s maximum; 1.6 s kept every test sentence whole. A final therefore lands
  ≈1.6 s after the speaker stops, and translation starts then.
- **Partial numbers.** On synthesised speech the model still loses digits: German "KX-4402" came
  out as "Kx", Chinese as "KX47402". These are TTS clips, not a meeting; the stage-3 acceptance run
  against Gladia on real speech decides whether this is good enough.

Every sentence has one speaker label (`S01`) until diarization lands (#13).

### Accent themes

Ticket #192 of the Appearance spec (#187). ADR 0057 defines the rules.

1. The Appearance tab shows five theme cards after the colour scheme cards. Each card shows two
   orbs: the light and the dark `Brand` of the theme. A click applies the theme at once. The id
   goes to `settings.json`. An unknown id gives Kanal indigo.
2. `AccentThemes` holds the five themes. A theme sets `Brand`, `BrandHover`, `BrandPressed`,
   `BrandWash`, `OnBrand` and the seven `AccentRamp*` colours, in Light and in Dark.
3. `Appearance.Apply(AccentTheme)` writes these keys into both theme dictionaries. It also writes
   the twelve glyph keys of check box, radio button and switch, because they repeat `OnBrand`.
   Then it copies the ramp of the current variant into the root `SystemAccentColor*` keys.
4. Tests run every theme in both variants. `OnBrand` on `Brand` and `BrandHover` reaches 4.5:1.
   `Brand` reaches 4.5:1 on `Sheet` and 3:1 on `Paper`. The check glyphs reach 3:1 on
   `SystemAccentColor`. The glyph test now lists the indeterminate pointer-over and pressed keys.
5. A test compares every theme dictionary key before and after a theme change. Only the brand
   family may change. The theme never touches `Sheet`, `Paper`, `Ink*`, `Rule*`, `BrandAccent`,
   record, hold, alarm, warning, speaker and close-button colours.
6. A headless render of each theme in both variants shows that a checked box and the settings
   tab marker use the `Brand` of the theme.

### Settings lists the transcription models (ADR 0053, slice C-3)

Settings → Transcription → Local models now lists the three Nemotron 3.5 packages from
`AsrModelCatalog` with the same row the translation list uses: pick, download with progress,
cancel, delete, and the OpenMDW-1.1 review note.

- **One row view model for both lists.** `TranslationModelItemViewModel` became
  `ModelItemViewModel` and holds a list of parts: one GGUF for translation, encoder + decoder +
  joiner + tokens for transcription. Readiness is "every part on disk".
- **A resumed download fetches only the missing parts.** A cancelled download keeps the parts that
  are finished. `ModelDownloadManager.DownloadAsync` skips every part already on disk. Delete shows
  when any part is on disk, so the operator can free a partial download.
- **No "None" row for transcription.** The translation list needs one because the cloud modes use
  no local model. A local transcription model only matters to the local modes, so nothing chosen
  means the recommended one (560 ms), and the mode row says "not downloaded" until it is. Save
  writes null for `ActiveTranscriptionModelId` when the 560 ms row is selected, so the default
  follows later catalog changes.
- **Two radio groups.** Avalonia scopes `GroupName` to the window, so the shared row template takes
  its group name from the view model.

### Speaker tag management

Part of #110. This slice does not depend on a diarization model.

- The Speakers tab in `SidePanelView.axaml` is always present. With no speaker it shows `assistant.nospeakers`, bound to `MainViewModel.ShowNoSpeakersNote`. `HasSpeakers` is gone. The tab lists the live room's speakers, also while the operator browses a stored meeting.
- Each row shows the tag, the utterance count, an inline name box, eight colour swatches and a "merge into" list.
- The free-text "from tag, into tag" box and the `MergeSpeakersCommand` are gone. The list holds the other canonical speakers. A merged speaker leaves the list. The target row shows `⊇` and the merged tags.
- `RoomState.SetSpeakerColour` accepts only a colour from `RoomState.Palette`. `MeetingSession.SetSpeakerColour` sends a `speaker.upsert`. The wire already carries `Color`, so the protocol and `web/index.html` stay as they are.
- A stored meeting keeps no colour (see `RoomState.Palette`). A colour choice does not survive reopening the meeting.
- Un-merge is not part of this slice. `RoomState` has no support for it.
- `Utterance.SpeakerConfidence` stays hidden (ADR 0055 decision 20).

### Speaker names follow the colour scheme

Ticket #240 of the Appearance spec (#187).

- `SpeakerTones.Name` replaces `SpeakerTones.OnLight`. It is a multi-value converter. It takes the speaker colour and the `ActualThemeVariant` of the name TextBlock.
- In Dark, a name uses 30% of the dark ink `#F6F1E8`. In Light, it uses 30% of the light ink `#252B3B`.
- A scheme change repaints the names that are already shown. This includes System following the operating system. The palette names need no view-model code; the fallback colour is re-resolved by `MainViewModel.OnThemeVariantChanged`.
- The Dark fallback `SpeakerFallbackColor` `#9AA8B3` gives the name tone `#B5BDC3`: 8.93:1 on the dark sheet and 7.72:1 on the dark paper.
- The design docs list the speaker colours. ADR 0057 names the icon purple `#6A5FB0`.

### Icon follows the colour scheme

Ticket #193 of the Appearance spec (#187).

- `App.axaml` holds `BrandMark` (a `Bitmap`) and `BrandIcon` (a `WindowIcon`) in the Light and the
  Dark theme dictionary. Light points to `kanal-splash-mark.png` and `kanal.ico`. Dark points to the
  `-dark` files.
- Every window binds `Icon` to `BrandIcon` through one `:is(Window)` style in `App.axaml`. The splash, the sidebar header, the
  Version section of Settings and the meeting-room start hint bind `Image.Source` to `BrandMark`.
  Each `DynamicResource` follows the effective theme variant, so no code reacts to a scheme change.
- The icon of the exe, the installer and the macOS bundle stays the light version.

### App language saves on pick

Ticket #206.

- The app language saves to `settings.json` when the operator picks it.
  `SettingsStore.SaveAppLanguage` writes only the language, like the colour scheme.
- "Save & Close" writes the same value. A failed save writes a warning to the log.

---

## 2026-10-12

### Store files are written atomically

This is ticket #225 of spec #209.

1. `RecordFile.Write` writes `<file>.tmp` in the same folder and flushes it to disk.
2. `File.Move(tmp, file, overwrite: true)` then replaces the target in one step.
3. All three store files use this path: `workspaces.json`, `kanal-workspace.json` and `meeting.json`.
4. A crash during a save leaves the old file whole. A concurrent scan never reads a part of a file.
5. On Windows, the move fails while a reader holds the target open. The store makes at most 10 attempts,
   with 50 ms between them. `RecordFile` logs each of the first 9 failures as a Warning line.
   The last failure goes to the caller, which logs it and reports `Unwritable`.
6. A left-over `.tmp` file is not an issue in the listing. The next write replaces it.
   `DeleteWorkspace` also deletes a left-over `kanal-workspace.json.tmp`, so an empty folder goes.
7. The read of each store file did not change.
8. A meeting folder without access reported `RecordMissing`, because `File.Exists` answers false
   on denied access. `ReadFolder` now lists the folder first. When that list fails, it reports
   `Unreadable` and logs the exception. Recovery refuses an `Unreadable` folder, so it moves nothing.

### The fast-source-clock capture test no longer times out

`ASourceClockRunningFastNeverOverwritesUnreadAudio` timed out in `ManualClock.StepAsync` in about
1 run in 4 under CPU load. The production code is correct. The test harness caused the fault.

1. `SendNumberedChunksAsync` advanced the manual clock without a wait for the drainer. The test
   moves 180 s of clock time in 1 to 2 s of wall time.
2. Under load, the drainer fell more than `ConsumerStallLimit` (60 s, 3000 frames) behind the clock.
   The output channel filled, and the mixer faulted with `consumer_stalled`. This is the correct
   behaviour for a consumer that stalls.
3. After the fault, the mixer arms no timer. The next `StepAsync` waited for a timer and timed out.
4. Now `SendNumberedChunksAsync` waits until the drainer is at most 1 s of frames behind the clock
   before each step. `Drainer.ReachAsync` waits on a signal from each drained frame, not on a
   polling loop. `FinishAsync` uses the same wait.

The fix also covers `ASourceClockRunningSlowLosesNoSamplesOverMinutes`, which uses the same
harness. Before: 8 failures in 30 runs under load. After: 0 failures in 90 runs, 60 of them under
load.

## 2026-10-11

### Resolve buttons in the Issues section (#213, part of spec #209)

Each row of the Issues section in project settings now has its action. Kanal does the repair. The
operator does not edit files.

1. The causes name the kinds of #210 and #211. A damaged record, a folder without a record, a copied
   folder and a damaged row of the project list each have their own sentence. The subject of a
   meeting issue is now the meeting folder. The key `workspace.issues.unreadable` is removed.
   An `Unreadable` meeting folder (an I/O error on `meeting.json`) gets the cause
   `workspace.issues.unreachable` and no button: the record may be healthy. For the same reason it
   uses the warning colour, not the alarm colour, in the banner and in the drop-down mark. So does a
   `meetings` folder that cannot be listed. A project list that cannot be read stays in the alarm
   colour: `ProjectIssueViewModel.For` decides the colour together with the cause.
2. `ProjectIssueViewModel.Action` selects the action from the kind:

   | Kind | Button | Core call |
   |---|---|---|
   | `RecordMissing`, `RecordDamaged` | Resolve | `RecoverMeeting` |
   | `Misfiled` | Resolve | `ReidentifyMeeting` |
   | `FolderMissing` (project folder) | Choose folder… / Remove from list | `RelocateWorkspace` / `ForgetWorkspace` |
   | `FolderMissing` (`meetings`) | Resolve | `CreateMeetingsFolder` |
   | `RegistryRowDamaged` | Resolve | `DropBrokenRegistryRows` |
   | `UnsupportedVersion` | none | none |
   | `Unreadable` (meeting folder) | none | none |

3. The base title of a recovered meeting is "Recovered meeting yyyy-MM-dd HH:mm" in the interface
   language. The time is the rebuilt start time of the meeting, in the operator's time zone.
   `WorkspaceStore.RecoverMeeting` now takes `Func<DateTimeOffset, string> titleFor` in place of a
   base title. Core calls it after the rebuild with the start time, refuses a blank result, and
   then applies `FreeTitle`. This changes the API that #210 added.
4. After each action, `ReloadIssues` calls `Refresh` on the sidebar. The meeting list, the banner and
   the project marks update. The settings window then merges the new issue list into its rows:
   - A row with an outcome stays, so the operator can read the outcome. When its issue is not in
     the new list, the row loses its buttons, and its commands do nothing.
   - A row without an outcome that is not in the new list goes away.
   - A new issue is added at the end.
5. The outcome shows in one line in the row. A refusal shows its reason in the alarm colour. The
   reason is mapped from the `StoreProblemKind`. A reason without its own sentence gets the
   generic sentence, and the log gets the detail.
6. "Choose folder…" uses a folder picker in the settings window (`ChooseProjectFolder`), owned by
   that window. "Remove from list" opens the remove dialog with only "Remove from list" and "Keep
   it" (`RemoveProjectWindow` with `listOnly`). It then follows the existing remove flow: the window
   closes and the sidebar reloads. A refused removal also reloads the issue list.
7. After a relocation, an icon file of the project points to the new folder. Without this, Save
   refused the old icon path.
8. Spec decision 14: no action is offered for the project that records. The sidebar keeps the
   project of `RecordingMeetingId` (`_recordingProjectId`). The project switcher stays open while
   a meeting records, so this is not always the selected project. A note in the Issues section
   says why the buttons are missing. "Remove from list" also follows the existing rule: no project
   leaves the list while any meeting records.

### The Windows installer shows Kanal artwork

The msi showed the WiX default bitmaps: a red CD on a dark red panel. Now the welcome, finish and
maintenance pages show the silver app icon tile and its colours: silver, charcoal and purple.

- `Kanal.wxs` sets `WixUIDialogBmp` and `WixUIBannerBmp`. `PackMsi` passes `-d WindowsDir`.
- `design/installer-art/compose.py` builds both bitmaps from `panel-art.png` and
  `design/icon/kanal-tile-light.png`. It maps the indigo and apricot of the generated art to the tile
  colours. When the icon changes, run the script again.
- `WindowsInstallerBitmapTests` fails when a bitmap has a size other than the one WixUI draws.

### Icons on the settings tabs

1. Each of the seven settings tabs shows an icon left of its name. The icon takes the tab colour:
   Ink3 at rest, Ink2 on hover, Brand when selected.
2. Section headings get no icon, in Settings and in the project settings window (owner decision,
   2026-10-11).
3. New glyphs in `Assets/Icons`: `sliders`, `appearance`, `transcript`, `translate`, `summary`.
   Audio input reuses `microphone`; Workspace reuses `folder`.

### Silver app icon

Ticket #190 of the Appearance spec (#187). The operator chose candidate A (voice-teams) on
2026-10-11, after first choosing B (satin).

- The app icon is a silver satin tile with a textured K. The upper stroke is silver-grey. The lower
  "reply" stroke is a muted purple. The purple is `#6A5FB0` satin in Light. In Dark it is mixed
  30% toward white.
- `design/icon/kanal-tile-light.png` and `kanal-tile-dark.png` are the 1024 px sources. The Python
  script that made them needed numpy and Pillow, so the repository does not keep it.
- `design/kanal-icon.py` derives the host assets from these two PNGs with the Python standard
  library only. `design/kanal-icon.png` still feeds the favicon and the brand logo of the
  mobile caption page. Both pages are unchanged.
- The light version builds `kanal.ico`, `design/kanal.icns` and the iconset. The exe, the msi
  and the dmg use it. It stays readable on a light and on a dark taskbar.
- The dark version builds `kanal-dark.ico`. Ticket #193 loads it as the window icon in Dark.
- The splash mark is the K on transparency, not the full tile. It keeps the layout of the old
  mark. The packager copies the stroke shape of `kanal-icon.png`. It paints each stroke with the
  mean colour of that stroke in the tile, weighted by alpha. `kanal-splash-mark.png` is for a
  light sheet. `kanal-splash-mark-dark.png` is for a dark sheet. A test holds every tone at 3:1
  contrast or more on the Sheet and Paper colours of its scheme.
- The splash mark is also the in-app logo. The sidebar, the Version section of the settings and
  the start hint of the meeting room show it. They change from indigo and apricot to the new mark.
  Ticket #193 must switch all four `Image` sources with the colour scheme.
- The small ICO frames use the packager box downsample. The satin grain averages out, so the
  16 px frame stays clean.
- `design/kanal-icon-1024.png` is gone. Nothing used it. `design/icon/kanal-tile-light.png`
  is the 1024 px master.
- Until #193 lands, the host shows the light marks in Dark too.

### Dark colour scheme and the Appearance tab

Ticket #191 of the Appearance spec (#187). ADR 0057 is now accepted.

1. The settings window has an **Appearance** tab, second after General. It shows three cards:
   System, Light and Dark. Each card draws a small window in XAML. The System card shows a light
   half and a dark half. A click applies the scheme at once and saves it in `settings.json`.
2. `App.axaml` has a `Dark` theme dictionary with the same keys as `Light`. A test holds the two
   key sets equal. The values come from the mobile page dark tokens. For keys that the mobile page
   lacks, hover and pressed move away from the sheet, and washes mix the colour into the sheet:
   - `BrandHover` `#CDD3FF` and `BrandPressed` `#E0E4FF` move away from the sheet, as in Light.
   - `OnBrand` `#181C28` is the dark sheet, so text on a light brand fill stays dark.
   - `Record` `#EF6A60`, `Hold` `#E3AE3C`, `RecordWash` `#4A2528` and `HoldWash` `#433820` keep
     their meaning, with values for a dark sheet.
   - `CloseHover` stays `#C42B1C`. The new `OnCloseHover` is white in both variants.
   - `SpeakerFallbackColor` `#9AA8B3` gives 6.0:1 on the dark paper. `TickMixedColor` is `#7E8A99`.
   - `AlarmWash` is the mobile `--alarm-wash` `#1E1416`. `Warning` `#D9A53A` and `WarningWash`
     `#3A3020` stay apart from `Hold` and `HoldWash`.
3. `Appearance` sets `Application.RequestedThemeVariant`. For System it reads the platform colour
   values and follows `ColorValuesChanged` live. The app applies the saved scheme before the
   splash window opens.
4. FluentTheme reads `SystemAccentColor*` only from the root dictionary. `Appearance` copies the
   `AccentRamp*` colours of the current variant into these root keys. The base accent equals
   `Brand` in both variants. A headless render confirms it: a checked box and the settings tab
   marker draw `#414B83` in Light and `#B9C2FF` in Dark.
5. `ThemeColours` still returns hex strings. `MainViewModel` repaints the fallback speaker colour
   and the ruler ticks when the variant changes.
6. Contrast tests check `Ink`, `Ink2`, `Ink3`, `Alarm` and `SpeakerFallbackColor` on `Sheet`
   and `Paper`, and `OnBrand` on `Brand`. Every pair reaches 4.5:1 in both variants.
7. Both dictionaries also set FluentTheme keys. FluentTheme draws check, radio and switch glyphs
   in `White`, which gives 1.7:1 on the Dark brand fill. The glyph keys use the `OnBrand` value.
   A test requires 3:1 against `SystemAccentColor` in both variants.
8. The disabled `ComboBox` keys keep the FluentTheme values in Light, so Light looks the same.
   Dark uses `RuleFaint` fill, `Rule` border and `Ink3` text. The mode box is disabled during
   every meeting.

Done in #240: the speaker names use the dark text tone in Dark (see 2026-10-13).

### Meeting problem kinds and recovery in the store (#210, spec #209)

This is core work only. The UI follows in other tickets.
The logic is in `MeetingRecords`. `WorkspaceStore` delegates `RecoverMeeting` and `ReidentifyMeeting` to it.

1. `StoreProblemKind` has three new kinds for meeting folders: `RecordMissing`, `RecordDamaged` and
   `Misfiled`. `ListMeetings` reports them. The subject is the meeting folder, never the `meeting.json` path.
   Only content gives `RecordDamaged`: a JSON parse failure, an empty file, missing fields, or a `meeting.json` that is a folder. A read that fails
   on access or I/O (a sharing violation, no permission, an offline cloud file) gives `Unreadable`, with the
   meeting folder as subject. `RecoverMeeting` and `ReidentifyMeeting` refuse an `Unreadable` folder and
   change nothing, because the record may be healthy.
   `StoreRefusal` shows `RecordMissing` and `RecordDamaged` with the sentence for `Unreadable`.
   `Misfiled` has its own sentence, `workspace.refused.misfiled`, in en, zh, de and pl.
2. `WorkspaceStore.RecoverMeeting(workspaceId, folder, titleFor)` rebuilds `meeting.json` from
   `transcript.jsonl`. It returns the record, or the path of the set-aside folder, or a problem.
3. `RecoverMeeting` accepts only a direct subfolder of `meetings` with kind `RecordMissing` or
   `RecordDamaged`. It refuses a healthy, misfiled or unsupported-version record.
4. Rebuild rules:
   - The id is the folder name.
   - The languages are the source and translation languages in the transcript, in order of first use.
     Codes that differ only in case count once, with the first spelling.
     The code `und` (unknown language) is left out.
   - The end time is the newest write time of `transcript.jsonl` and `audio.wav`.
   - The start time is the end time minus the span of the utterance times. The created time equals the start time.
   - The title is `FreeTitle` of `titleFor(start time)`. A blank title is refused before anything moves.
5. Kanal renames a damaged `meeting.json` to `meeting.json.damaged` first. A taken name gets
   `.damaged.2`, `.damaged.3` and so on.
6. Kanal moves the folder to `<project>/kanal-set-aside/<folder name>` when the folder name is not a valid
   id, or when the transcript holds no readable utterance or no language. A name clash gets `-2`, `-3`.
7. `WorkspaceStore.ReidentifyMeeting(workspaceId, folder)` writes the folder name into a misfiled record.
   The record gets a unique title from `FreeTitle`, for example "Tooling review 2".
   It returns a `RecoverResult`, like `RecoverMeeting`.
   When the folder name is not a valid id (a copy named `<id> - Copy` or `<id> copy`), Kanal moves the
   folder to `kanal-set-aside` with the same rules as in item 6. The original meeting stays listed.
8. No operation deletes a file. Tests compare the file contents before and after.

Open items:

1. The creation time of a file is not used, because copies change it.
2. The start time is later than the real start by the silence before the first utterance.
3. With `audio.wav`, the end time is the time the recording stopped. The start time is then also
   later by the silence after the last utterance, and the duration is shorter by the same amount.
4. A copy that does not keep write times (`cp` without `-p`, some archive tools and sync clients)
   gives the copy time as end time. The start time is then wrong by the same offset.
5. `ReidentifyMeeting` has no check for an id that is already listed. A listed id always equals its own
   folder name, so a second folder cannot hold it.

### Speaker palette readable on light and dark sheets

The old speaker palette had six colours below 3:1 on the dark sheet `#181C28`. Speaker names are small text, so they need 4.5:1.
No single colour reaches 4.5:1 on both a light and a dark sheet. The palette therefore serves graphics, and names use a text tone.

- `RoomState.Palette` has eight new colours. Each reaches 3:1 on the light sheet `#FFFCF7`, the light paper `#F5F0E6`, the dark sheet `#181C28` and the dark paper `#222838`.
  The rules, bars, dots and ticks use the palette colour.
- `SpeakerTone.Text` makes the text tone: it mixes 30% of the ink colour into the speaker colour in sRGB. Ink is `#252B3B` on a light sheet and `#F6F1E8` on a dark sheet.
  The tone reaches 4.5:1 on the sheet and the paper of its variant. The host binds the speaker names through `SpeakerTones.Name`, which follows the colour scheme (#240).
  The mobile page uses `color-mix(in srgb, var(--speaker), var(--ink) 30%)` for `.rec__who`. `SpeakerPaletteTests` checks both rules.
- No colour is red or amber, so none looks like the record, hold or alarm colour. No colour is grey, so a grey always means "no speaker".
- A saved meeting stores no speaker colour. A reopened meeting derives its colours from the palette, in order of first appearance. The operator accepts that old meetings show the new colours.
- The mobile fallback for an unknown speaker is now `#74808C`, because `#4C5C68` reached only 2.46:1 on the dark sheet.
- Done later: the host fallbacks `#4C5C68` (speaker) and `#7C8A93` (ruler tick) stayed as they were. `#4C5C68` fails 3:1 on the dark sheet. Issue #191 handled the fallbacks. The dark text tone for the host names landed in #240.

### Background scan of the other projects (#222, part of spec #209)

The project drop-down marks need the issues of every project. The host used to list all meetings of
all projects on the UI thread. A slow network share froze the window at app start and after each
refresh. The scan of the other projects now runs on a background task.

1. `Refresh` lists the current project on the UI thread, as before. Its banner does not wait.
2. `Refresh` marks a project whose root is missing at once, from the project listing. It does not
   scan that project.
3. `ScanOthersAsync` lists the meetings of the other projects through the `offUiThread` seam. The
   seam has the same shape as the seam of `MainViewModel`. The default runs the work in place.
   `MainViewModel` passes `Task.Run` in the application. The scan returns the store problems only.
   The UI thread builds the issue rows and the marks when the scan ends.
4. Each `Refresh` raises `_scanGeneration`. A scan that ends after a newer `Refresh` is discarded.
5. Until the scan ends, the marks of the last scan stay. The marks do not flicker on a refresh.
6. A failed scan is logged. The marks stay as they were.
7. `MainViewModel` has its own parameter `scanOffUiThread`. The existing `offUiThread` holds the
   transcript reads, and tests count its calls.

### Issues banner and Issues section (#212, part of spec #209)

The sidebar note `workspace.problems` ("有 N 条记录无法读取。") is gone. Listing issues now show in a
banner and in project settings. The issues are read-only. Ticket #213 adds the Resolve buttons.

1. `ProjectIssueViewModel` holds one issue: the `StoreProblem`, its cause sentence and `IsAlarm`.
   `ProjectIssueViewModel.For` picks the cause from the kind and the location. An unknown kind gets
   the generic cause, so the kinds of #210 and #211 fall through safely.
2. Each issue belongs to a project. A missing project folder belongs to that project. A meeting
   problem belongs to the project that was listed. A damaged row of `workspaces.json` belongs to
   the current project.
3. `Refresh` lists the meetings of every project, not only the current one. This gives the warning
   mark in the project drop-down. A project whose root is already reported missing is not listed
   again: on an offline share, each lookup waits for the timeout. The issues are de-duplicated with
   `Distinct()` and logged once per listing. Ticket #222 moved this scan off the UI thread.
4. The banner sits above the settings gear. It shows the count of the current project only. The
   alarm colour (`Alarm`, `AlarmWash`) shows when any issue is not a missing folder. The warning
   colour (`Warning`, `WarningWash`) shows otherwise. These three keys are new in the `Light`
   dictionary. Issue UI does not use the transport resources `Record*` and `Hold*`. `Warning` gives
   3.8:1 on `WarningWash` and 4.6:1 on `Sheet`.
5. The drop-down mark uses the same two states. `ProjectIssueStates` maps each project id with
   issues to "has an alarm issue".
6. "Details" opens the project settings of the current project. The window scrolls to the Issues
   section. The settings window now scrolls. Its maximum height is 720 DIP, reduced on open to the
   screen work area less 48 DIP for the title bar.
7. The cause sentences do not tell the operator to edit files. The path is selectable text. For a
   `meeting.json` subject, the row shows the meeting folder (`Location`). `Subject` stays the file.
8. A `workspaces.json` that cannot be read at all gives no projects, so "Details" cannot open. Its
   cause ("Kanal cannot read the project list.") and path then also show in `ProblemNote`.
9. `ProblemNote` stays for the messages of other actions: import, open folder, title taken.

Style note: a style without a class or pseudo-class loses to an App style with one, for example
`Path.glyph` or `Button.ghost`. The new selectors therefore carry the class, for example
`Path.glyph#IssuesIcon`.

### Store: relocate a project, create a missing meetings folder, drop a damaged list row

This is the core part of spec #209 (ticket #211). No UI uses it yet.

1. `WorkspaceStore.RelocateWorkspace(id, newRootPath)` points an existing row to a new folder.
   The store keeps the path canonical, as `CreateWorkspace` does. The name in the list stays.
2. The new folder must exist. A missing folder gives `FolderMissing`.
3. A `kanal-workspace.json` in the new folder must hold this project's id. Another id gives
   `NotThisWorkspace`. An unreadable marker gives `Unreadable`. In both cases nothing is written.
4. A folder without a marker gets a marker for this project. A matching marker stays as it is.
5. A folder that another row uses is refused with `Invalid`. One folder still holds one row.
6. `RelocateWorkspace` refuses while the folder of the row still exists and differs from the new one.
   This is the "two folders, one identity" rule of `Register`: the copy is only a copy while the
   listed folder is there. The refusal is `Invalid`. Nothing is written. `RelocateWorkspace` does not
   copy meetings.
   A new folder without a marker also gets an empty `meetings` folder, as `CreateWorkspace` does.
7. `WorkspaceStore.CreateMeetingsFolder(id)` creates an empty `meetings` folder. It does nothing
   when the folder exists. A missing project folder gives `FolderMissing`. A file named `meetings`
   gives `Unwritable`, and the file stays.
8. `WorkspaceStore.DropBrokenRegistryRows()` removes the rows of `workspaces.json` that miss
   fields. Every complete row stays unchanged. The call writes nothing when no row is damaged.
   A list that cannot be parsed at all stays refused, as `ForgetWorkspace` refuses it.
9. `ListWorkspaces` reports a damaged row with the new kind `RegistryRowDamaged`. It was
   `Unreadable`. The host does not read this kind yet.
10. `ReadRegistry` turns a `null` element of the list into an incomplete row. `ListWorkspaces` then
    reports it as `RegistryRowDamaged`, and `DropBrokenRegistryRows` removes it. Before, a `null`
    element crashed every operation.
11. `WorkspaceStore` holds `RelocateWorkspace` and `CreateMeetingsFolder`, because they touch the
    marker file and the project folder. `WorkspaceRegistry.DropBroken` removes the damaged rows.
    `WorkspaceRegistry.Read` maps a `null` row.
12. None of the three operations deletes or moves a file in a project folder.

### Start-up logs why the default project is missing

Kanal creates the default project `Kanal` at start-up. The result of `EnsureWorkspace` was dropped.
When the default folder was a file, nothing named the cause. Core logs a failure only when it
catches an exception: `Unwritable`, and `Unreadable` for a registry file that does not parse. Core
does not log a refusal such as `Invalid`.

- `MainViewModel.OpenStore(registryPath, defaultFolder)` now logs the returned problem. The level
  is Warning. The line has the kind, path and English detail.
- The log category is `workspaces`. This is the category of `WorkspaceStore`, which logs the
  `Unwritable` failures of the same call. Host view models use `workspace`, but none of them owns
  this call. A failure that Core already logs gives one more line here. Kanal accepts this, because
  the call runs once at start-up.
- `Bootstrapped()` calls `OpenStore` with the production paths. Tests call `OpenStore` with a
  temporary folder, so they never write into the Documents folder.

### `WorkspaceStore` split into small internal classes

This is a refactor. The behaviour and the public API of `WorkspaceStore` do not change.
`WorkspaceStore` went from 802 lines to 241 lines. It now validates the workspace operations,
writes the workspace marker file `kanal-workspace.json`, and delegates the rest.

| Class | Responsibility |
|---|---|
| `WorkspaceRegistry` | Reads and writes the workspace list. Finds a workspace. Refuses a second row for one folder or one id. |
| `MeetingRecords` | Lists, creates, saves, renames and deletes the meeting records of a workspace. Finds a free meeting title. |
| `WorkspaceIcons` | Checks, copies and deletes the project icon files `kanal-icon<ext>`. |
| `RecordFile` | Reads and writes one versioned JSON record. Refuses an unknown schema version or a record with missing fields. |
| `StorePaths` | Path rules: safe folder names and file names, artefact paths, path comparison, link resolution. |
| `StoreProblems` | Builds the `StoreProblem` values that more than one class uses. It never logs. |
| `StoredRegistry`, `StoredRegistryEntry`, `StoredWorkspace`, `StoredMeeting` | The JSON shapes on disk. |

All new classes are `internal`. `Kanal.Core` now gives `Kanal.Core.UnitTests` access to its
internal types. `StorePathsTests` tests the path rules directly.

`MeetingBundle` and `MeetingRecords` now use the shared `StoreProblems` methods for an unreadable file,
an unwritable path and a bad meeting id.

The caller decides whether to log a problem, not `StoreProblems` (owner decision, 2026-10-11). A
`StoreProblem` does not carry the exception, so the code that catches the exception logs it, with
its stack trace, before it returns the problem. `StoreProblems` only builds values.

### The Windows msi shows its dialogs and replaces the installed version

The msi had no user interface and, for a same-version msi, no upgrade path. Now it shows the
`WixUI_Minimal` dialogs: welcome page with the MIT licence, install, finish. A second run of the
msi shows Repair and Remove. The install stays per-user, with no install-directory dialog.

- `Kanal.wxs` uses `ui:WixUI` with `WixUILicenseRtf`. `installers/windows/License.rtf` is the licence text.
  `WindowsLicenseRtfTests` fails when the text differs from `LICENSE`. Edit both files together.
- `MajorUpgrade` has `AllowSameVersionUpgrades="yes"`. WiX 5 writes a new random `ProductCode` in every
  build, so two builds of one version are two products with one `UpgradeCode`. The newer install
  removes the older one. The ICE61 warning appears only in `wix msi validate`. `wix build` does not run
  it, so nothing is suppressed.
- `PackMsi` runs `dotnet wix extension add WixToolset.UI.wixext/5.0.2` only when the cache folder is
  missing, and passes `-ext`. The cache is the git-ignored `.wix/` folder in the repository root. The
  first build needs network access once. The extension version equals the `wix` tool version.

### A refused action shows a sentence in the interface language

A refused store action showed the English `Detail` text from Core in the sidebar. It showed a
generic sentence in the project settings. The operators read Chinese, German and Polish.

1. `StoreRefusal.Report` in `Kanal.Host/Localization` turns a `StoreProblem` into one localized
   sentence and logs `{Kind} on {Subject}: {Detail}` as a warning. The sidebar and the project
   settings both call it. Neither view model keeps its own mapping.
2. Each `StoreProblemKind` has one sentence. The new keys are `workspace.refused.<kind>`. The
   existing keys keep `TitleTaken`, `TooLarge`, `WrongType` and `NotThisWorkspace`.
3. Four kinds name the subject: `FolderMissing`, `Unreadable`, `Unwritable` and
   `UnsupportedVersion`. `Invalid` and `NotFound` do not. Their subject is an id or a glyph that
   means nothing to the operator.
4. `Invalid` has one sentence for all its causes: a blank name, a path that is a file, a folder that
   another project already uses. The code does not match on the English `Detail`.
5. Two callers choose their own sentence. The project settings give `workspace.icon.missing` for
   `NotFound` on the chosen image. The bundle import gives `workspace.import.unreadable` for
   `Unreadable` on the chosen bundle file: the operator cannot repair a bundle, so the sentence
   says to ask for a new export. An `Unreadable` on another file, for example the project list,
   keeps the general sentence.
6. The English `Detail` goes only to the log. The key `workspace.settings.failed` is gone. The key
   `workspace.refused.other` replaces it for a kind that has no sentence yet.

The old count note (`workspace.problems`) does not change. Ticket #212 owns it.

### The first release is 1.0.0

No tag and no GitHub Release exist yet. The version `1.0.1` named a successor to nothing.

1. `Kanal.Host.csproj` `<Version>` is `1.0.0`. The newest `CHANGELOG.md` heading is `## 1.0.0`, still
   without a date. `ChangelogTests` keeps the two equal.
2. The example tags in `installers/release.sh`, `docs/design/installers.md` and
   `docs/release/macos-alpha-rollout.md` are plain versions: `v1.0.0`, then `v1.0.1`.
3. No pre-release or nightly channel: every release is a plain `x.y.z` version (owner decision,
   2026-10-11).
4. PR #125 ("release-1.0.0") is closed. Its release steps used the removed `workflow_dispatch` gear
   (see 2026-10-07). The release PR rewrites the README limitations.

Open item: ADR 0056 requires the update check and the minimum supported version in the host before
the first `v1.0.0` tag. That work is not done. Do not publish the first release before it merges.

### Host colours move to the Light theme dictionary

This is a prefactor for the Appearance feature (#187). The host looks the same as before.
Headless renders of the main window and of all six settings tabs are pixel-identical.

- `App.axaml` holds every app colour brush in `ThemeDictionaries` under the `Light` key.
  Every colour reference in the views is a `DynamicResource`. A test scans the views for a
  `StaticResource` colour key.
- `SystemAccentColor*` stays in the root dictionary. In a theme dictionary, FluentTheme ignores
  it and draws its own default blue.
- `ThemeColours` reads the speaker fallback colour and the mixed-speaker tick colour from the
  theme resources. The unused `BubbleViewModel.TextColor` and `RuleColor` are gone.
- `RoomState.Palette` and the flag colours stay as they were. Ticket #189 covers the palette.

---

## 2026-10-10

### Project settings

A project (a `Workspace` in the code) now has its own settings window. A gear button on each row
of the project list opens it. The gear does not change the selected project.

1. `ProjectSettingsWindow` holds three sections: name, project icon, and a danger zone. Name and
   icon changes apply only on Save. Closing the window discards them.
2. The icon is one of eight built-in icons (`ProjectIcons.Glyphs`) or an image file. The store
   copies an image into the project root as `kanal-icon<ext>` and deletes any older copy. It
   deletes only `kanal-icon<ext>` for the allowed extensions. It refuses a file over 2 MB or with
   an extension other than png, jpg, jpeg, ico, bmp or webp. It treats a link to the existing
   copy as the same file. The window explains every refusal in the language of the interface.
3. `kanal-workspace.json` and the registry row both carry `iconGlyph` and `iconFile`, the same way
   they carry `name`. A file without these fields reads as the default folder icon. An unknown
   or unsafe value also reads as the default.
4. Remove opens `RemoveProjectWindow`. The filled button keeps the project and is the default.
   "Remove from list" calls `ForgetWorkspace` and keeps every file. "Delete meeting files" calls
   `DeleteWorkspace`.
5. `DeleteWorkspace` deletes only what Kanal wrote: the `meetings` folder, `kanal-workspace.json`
   and `kanal-icon<ext>`. It first reads `kanal-workspace.json` and refuses when the file is
   missing or holds another `Id`. It removes the root folder only when the folder is then empty.
   The operator picked that folder, and it can hold other files.
6. Kanal refuses removal while any meeting is recording. The Remove button is disabled and says why.
7. `WorkspaceSidebarViewModel.Refresh` no longer reloads the meetings when the project list drops
   its selection during the rebuild. Before, a rename through Refresh closed the meeting that was open.
8. `WorkspaceSidebarView` now calls the generated `InitializeComponent`. With
   `AvaloniaXamlLoader.Load`, the named fields such as `WorkspacePicker` and `MeetingList` stayed
   null.
9. The Rename item in the menu of a meeting row did not run its `Click` handler. The item has no
   `Command` now. The handler starts the rename and moves the cursor to the name field.
10. `ProjectSettingsViewModel.Save` applies the icon first and renames second. A refused icon
    leaves the name unchanged.
11. Operator feedback on the PR: the danger button reads "Remove project" in full. The icon reset
    is a text button, "Use default icon", in the icon button row. It shows only for an icon that is
    not the default. The title of `RemoveProjectWindow` is 19 px, larger than the question (15.5 px).

### No gap beside a collapsed sidebar

On Windows, a collapsed sidebar left a 5 px light strip at the window edge. The shell grid kept one
fixed 5 px column for each splitter. A collapsed sidebar hides its splitter, but the column stayed.
The window background showed in it.

- `SidebarViewModel.SplitterColumn` is 0 while the sidebar is collapsed. `MainWindow.axaml` binds
  both splitter columns to it. `MinShellWidth` already counted 0 for a collapsed sidebar.

---

## 2026-10-07

### A published GitHub Release builds and attaches the packages

The maintainer starts a release on the GitHub Releases page: create a tag, then Publish. CI builds
the packages and attaches them to that release.

1. `release.yml` triggers on `release: published`. The `workflow_dispatch` gear and its version
   input are gone. That gear ran once, on 2026-09-02, and discarded its signed package.
2. The macOS job imports the Developer ID certificate, signs and notarises the dmg. The Windows job
   builds the msi, unsigned. Each job uploads its package to the release with `gh release upload`.
3. Both jobs call `installers/release.sh <tag>`. The script also runs on a developer machine. It
   refuses a dirty working tree, and on a Mac it stops first if a signing variable is unset or the
   notary key file is empty.
4. The PR gear runs the same script with `0.0.0-smoke --unsigned`, with the same path filter. A
   change that breaks the release script makes a PR red.
5. `release.yml` uses the concurrency rule of `ci.yml`. A new push cancels the PR's older smoke
   build. A run for a published release has a unique group and is never cancelled.
6. For a real release, `release.sh` refuses a version whose numeric part differs from `<Version>` in
   `Kanal.Host.csproj`. It prints both values. The `--unsigned` smoke build skips this check.
   To release, the maintainer raises `<Version>` and the `CHANGELOG.md` heading in a PR, then tags
   the same numeric version.
7. `release.sh` writes `<package>.sha256` next to each package. The workflow uploads the package
   and its `.sha256` file. The upload has no `--clobber`: a re-run cannot replace a public asset.
8. The checkout keeps no token (`persist-credentials: false`). The Package step receives the
   signing secrets only on a `release` event.
9. The release workflow runs no tests. The maintainer tags only a commit of `main` with a green
   `ci.yml` run.

This reverses "Nothing installable leaves CI" (2026-09-02 entry and `docs/design/installers.md`).
The repository is public, so every release asset is public. The maintainer accepted this on
2026-10-07. `docs/design/installers.md` and ADR 0056 now carry an amendment note.
`docs/release/macos-alpha-rollout.md` gives the public GitHub Release as the distribution channel.
To withdraw a version, delete its release assets.

Open item: the msi `MajorUpgrade` in `installers/windows/Kanal.wxs` has no
`AllowSameVersionUpgrades`. Two alpha builds of one numeric version do not replace each other. A
follow-up task covers this.

### CI tests on Windows and macOS, with a coverage report

Before this change, CI ran the .NET suites only on `ubuntu-latest`. Kanal ships on Windows and
macOS. The tests skip their Windows and macOS branches on Linux, so CI never ran the code paths of
the two shipped platforms.

1. The `test` job is a matrix: `windows-latest`, `macos-latest` and `ubuntu-latest`. Linux is
   optional (`continue-on-error`). A red Linux job does not block a merge.
2. Both suites collect coverage with `coverlet.collector`. File paths are SourceLink URLs, so the
   reports from the three platforms name the same files.
3. The `coverage` job merges the reports with ReportGenerator (local tool in
   `.config/dotnet-tools.json`). It writes the summary table to the run page. The
   `coverage-report` artifact holds the HTML report. README "Test coverage" gives the local commands.
4. CI has a `workflow_dispatch` trigger. A run that GitHub refuses to start
   (`startup_failure`, as on the #158 merge) cannot be re-run. A manual run replaces it.
5. `release.yml` installed SDK 9.0.x for `net10.0` projects. It built only because the runner
   image also has SDK 10. It now installs 10.0.x.
6. A new push to a PR cancels the older run of that PR. Each PR has one concurrency group. A
   `main` run and a nightly run each get a unique group. GitHub would otherwise replace a waiting
   run in a shared group, and that `main` commit would get no result.
7. CI runs every night at 03:00 UTC on `main`. It finds runner-image drift, dependency drift and
   flaky tests when nobody pushes. GitHub sends the failure mail to the last person who changed
   the `cron` line. GitHub turns the schedule off after 60 days without repository activity.

Cost: none. GitHub-hosted runners are free for a public repository, macOS and Windows included. A PR
now waits for the slowest platform job instead of one Linux job.

No coverage threshold. The first merged report on a Windows workstation: 81.2 % lines, 71.1 %
branches. A threshold is set after CI has produced a few reports from all platforms.

The Windows job depends on the test fixes in #173. Before them, six Core tests failed on Windows.

The first macOS runs found two tests that depended on timing:

1. `DeliversSixteenKilohertzMonoFrames` read 37 120 bytes in a 700 ms window, against a 32 000
   limit. A diagnostic run (#176) measured the runner's "Apple Virtual Sound Device": 16 288 to
   16 512 samples/s, so the format is correct. The excess is a backlog: frames wait in the
   capture channel (up to 64) until the test reader is scheduled, then arrive at once. Under
   parallel test load a 2 s window still read 83 224 bytes. The test now drops the first 500 ms
   after the first frame, then counts 2 s against 48 000 to 80 000 bytes. Stereo or
   un-resampled audio (128 000 or more) still fails.
2. Five UI tests waited a fixed 400 to 2 500 ms for demo output. The demo emits a partial every
   350 ms, so its first final arrives after about 1.4 s. On the macOS runner the fixed waits ended
   too early. The tests now wait for the condition they assert, with a 15 s timeout:
   `NothingSaidInTheRoomIsWrittenToTheLog`, `TheTranscriptIsOnDiskBeforeTheMeetingEnds`,
   `ASecondMeetingNeverWritesOverTheFirst`, `BrowsingSwitchesTheBodyAndComingBackRestoresTheLiveOne`
   and the export tests.

### A meeting travels as one `.kl` file

The sidebar had two import actions and two export actions. "Import meeting record" copied any file
into a new meeting and set it as `TranscriptPath`. A PDF or a PPTX then opened as a transcript with
no lines. The operator read this as a meeting that never finished loading.

1. The bundle extension is `.kl`, not `.kanal-meeting.zip`. The file is still a zip archive.
2. "Import meeting" accepts only a `.kl` file. The picker filters on `*.kl`. Any other file is
   refused with `workspace.importonlykl`. "Import migration bundle" is gone: it was the same action.
3. "Import into this meeting" and the Files tab copy any other file into `attachments/`. They never
   overwrite, and they never set `TranscriptPath`. A `.kl` file chosen there arrives as a meeting.
4. "Export this meeting" writes a `.kl` file. The raw transcript copy is gone.
5. A row import into the meeting on screen refreshes the Files tab (`MeetingFilesChanged`).

This change amends ADR 0054 decisions 20–21 and the PRD v0.4 row "md/json 纪要导出". Those
decisions kept a Markdown export in the meeting menu and kept json import. The new rule is one
export format and one import format:

- Every export packs one meeting into a `.kl` file.
- Meeting import accepts only a `.kl` file.
- Any other imported file becomes an attachment of the meeting.

Reasons:

1. The user chose one short extension and one export format. One file type now carries a meeting
   in both directions.
2. The Markdown transcript stays available. Each `.kl` file holds it as `transcript.md`. A meeting
   imported from a `.kl` file also keeps `transcript.md` in its folder.

Cost: this reverses the two-part extension choice in the 2026-09-12 entry "单场会议的迁移包". That
choice let Explorer and Finder open the bundle as an archive with a double-click. A `.kl` file does
not open that way. It is still a zip archive: rename it to `.zip` to look inside.

Out of scope: `MainViewModel.ExportMarkdownCommand`. No view binds it, and tests still use it.
`TranscriptPath` is now set only by a recorded meeting and by a `.kl` import.

Follow-up decisions on the same day:

1. **The consent attestation is in `transcript.jsonl`.** ADR 0054 decision 26 put it in the
   Markdown export, and no view reached that export. `TranscriptLogWriter.Attest` now writes it as
   the first line: `captureProfile` and `consentConfirmedAt`. `TranscriptLog.Read` skips the line,
   because it has no utterance id. The `.kl` file carries `transcript.jsonl`, so the attestation
   travels with the meeting. `CaptureProfile.MarkdownValue` is now `RecordValue`.
2. **An imported recording is an attachment.** The planned WAV/MP3/M4A import (ticket T06) does not
   create a meeting record. It copies the recording into the `attachments/` folder of a meeting
   that the operator selects. The transcription of an attached recording is not decided. T08 and
   T09 wait for that decision. The specs, tickets, design docs and PRD carry dated notes.
3. **The `.kl` save dialog has its own title.** It used `export.dialog.title` ("Save transcript").
   It now uses `meeting.exportbundle.title` ("Export meeting").

## 2026-10-06

### Button text centred vertically

Text on every `Button` and `ToggleButton` sat 2 to 6 px above the centre. `VerticalContentAlignment`
resolved to `Stretch`, so the `TextBlock` filled the padded area and drew its text at the top.

- `App.axaml` sets `VerticalContentAlignment="Center"` in the base `Button` and `ToggleButton` styles.
- A headless render of "Save & Close" now shows 14 px of space above and below the capitals, at the
  36 px minimum height. Before: 10 px above, 18 px below.
- Out of scope: the mode picker rows. The row without a description keeps the height of its
  neighbours by design.

### Capture modes renamed, menu shows names only

"In the room" is now "Offline meeting" (de "Präsenzbesprechung", pl "Spotkanie stacjonarne"). The
capture-mode menu shows the icon and the name only. The headphones guidance stays in the dismissible
band under the toolbar. The key ids and `IsInRoom` keep their names.

### macOS window buttons centred in the header and enlarged

Avalonia ignores `ExtendClientAreaTitleBarHeightHint` for the macOS title bar view. The view stays
28 DIP high. The window buttons sat near the top of the 58 DIP header.

- `MacTrafficLights.Apply` makes the title bar view as high as the header, then places each button
  with `TrafficLightLayout`. The buttons are 1.2 times the native size, 24 DIP apart, centred
  vertically. They fit inside the 78 DIP that `WindowControlInsets.MacOs` reserves.
- In full screen the window controls are gone. `WorkspaceShellViewModel.IsFullScreen` sets the
  reserved insets to 0, so the header content moves to the edge.
- The host applies the layout on open, activation, resize and window-state change. It skips full
  screen, where macOS owns the title bar.
- The code runs on Apple silicon only. Intel Macs keep the native buttons: reading a `CGRect`
  from `objc_msgSend` there needs `objc_msgSend_stret`.

---

## 2026-10-05

### Remove the ellipsis button beside the join QR

The toolbar ellipsis menu held only "Export .md". Each meeting's sidebar menu already offers
export, so the button was a duplicate. Removed it and its `meeting.more.tip` string.

### Native UI implementation of the approved Swiss design

Implemented [Current UI design](design/ui-design.md) in the Avalonia host on `codex/new-ui`; the
handover brief that drove it is deleted. Verification record and screenshots:
[implementation-review](design/implementation-review/README.md).

- **One 58 DIP header row** across the three columns (`WorkspaceShellViewModel.HeaderHeight`),
  extended into the window frame; the splitter columns carry the band so it has no seam. Sidebar
  toggles lead each header, brand mark and wordmark sit left, the assistant title right, and the
  platform window controls own the corner (`WindowControlInsets`: 78 DIP left on macOS, 138 DIP
  right elsewhere) — the header that owns the corner reserves the room, the toolbar once a sidebar
  collapses. Avalonia's drawn title text and fullscreen button are hidden; minimise/maximise/close
  stay. Drag and double-click go through `WindowDecorationProperties.ElementRole` (headers are
  `TitleBar`, their buttons and pickers `User`).
- **Toolbar** is `*, Auto, *`: mode/help/capture left, the recording marks and a status word in the
  middle, devices/more/QR right. The recording group is centred on the middle column at every width;
  the right cluster (`EndAlignedStack`) keeps its right end and loses its outer controls, the left
  cluster keeps its left end; a control clipped away leaves the tab order; the status word hides at
  460 DIP or less. Mode box is capped at 160 DIP.
- **Language focus**: each column head has an enlarge/restore button. `MainViewModel.FocusedLanguage`
  / `ToggleColumnFocus` / `ColumnViewModel.IsShown, IsFocused, CanFocus` project the focus onto the
  body on screen without touching the room, recording or translation; hidden columns keep their
  instances (scroll and live-follow survive). Switching meeting, a new room, or the language leaving
  the body clears it. Focused text is 19/33, capped at 780 DIP.
- **Sidebar/assistant**: bordered search field with full focus ring, `meeting-add` / `project-add`
  icons (generated as filled outlines from the approved stroke SVGs, 16-unit view box), project
  picker with folder glyph, square list rows, settings row with a rule; decision confirm/dismiss on
  one 32 DIP row. Status bar is 34 DIP.
- **Columns scroll together.** `ColumnScrollSync` ties the language columns to one reading
  position. It finds the line at the top of the column the reader moves. It puts the same line, at
  the same fraction, at the top of the other columns. Line heights differ per language, so pixel
  offsets would drift. Reaching the bottom of one column takes all columns to the bottom. A column
  that comes back from enlarge mode aligns to the others. Switching meeting resets the position to
  the live edge.
- **Jump to latest.** New content while the reader is above the bottom shows a round button at the
  foot of the transcript. The button takes all columns to the end and resumes following. Scrolling to
  the bottom by hand hides it. Ruler jumps stop following. A downward scroll of 150 DIP or more
  above the bottom also shows the button (`ColumnScrollSync.OffersJump`). An upward scroll hides it
  again, unless new content waits below.
- **Meeting list** is grouped under Today / Yesterday / Recent by the day the record was made
  (`MeetingGroupViewModel`, `WorkspaceSidebarViewModel.MeetingGroups`); each group folds on its own,
  the fold survives search and refresh, and selecting a meeting opens its group. `Meetings` stays
  the flat list the rest of the host reads. Known limitation: the grouping is computed when the
  list refreshes, so a host left open past midnight keeps the old Today/Yesterday split until the
  next refresh.
- **Ruler for history**: a browsed record now gets its own `BrowsedRuler`, rebuilt from the stored
  transcript (speaker colours by order of first appearance, as the stored columns use); the strip
  follows `ShownRuler` instead of disappearing while another record is on screen.
- **Settings**: app-language picker shows a `FlagIcon` beside every name, including the selected one.
  Room-language, audio and consent windows are unchanged.
- **Details**: the rename underlines (meeting title, sidebar row) are square-ended; the drawn
  caption buttons are full header height, light wash on minimise/maximise and red with a white
  glyph on close; ghost buttons no longer paint a white box when disabled; combo-box popups use the
  sheet/rule/12 DIP overlay surface; reduced-motion (Windows client-area animation off) drops the
  transport scale and button fades on the main window.
- **Tests** (red first): `LanguageFocusTests`, shell inset/header tests, composition tests for the
  centred group, end-pinned cluster, 460 DIP rule and enlarge/restore layout, flag picker and icon
  presence; older composition tests that encoded the previous toolbar structure were updated.

### Obsolete design archive

Moved the rejected liquid-glass proposal, its complete preview/image folder, the historical meeting
HTML prototype and the superseded Swiss proposal entry into `docs/design/obsolete/` (since deleted). Updated
relative links, archived preview asset paths and the design index. Current UI docs and Swiss preview
remain in place. Conversation K brand/mobile guidance and meeting-workspace business constraints
remain active references outside the archive.

### Design approved and promoted to the current baseline

The user approved the revised Swiss design and requested that it replace the latest design docs.
Consolidated all accepted changes into [Current UI design](design/ui-design.md), including the
rounded search field, bounded toolbar clipping with 20-DIP transport margins, aligned decision
actions, new add icons, original recording controls, unchanged room-language UI and flagged app
language options. Updated the design index, CLAUDE.md and .impeccable.md to use that entry point.
Earlier design documents now declare their precedence/history status; the former Swiss proposal
path redirects readers to the current specification. Preview URLs remain stable and carry approved
status. Refreshed reference images and checked local links. This completes design documentation;
native application implementation is still outstanding.

### Swiss-style redesign — current approval proposal

The user rejected the cold glass-card direction and requested Swiss styling consistent with the
current application icon. Inspected the real splash mark and Conversation K specification, then
created [the Swiss proposal](https://github.com/TONiiV/Kanal/blob/8783e2c7d31c554fe4427ebe6acc3a2b0b15593c/docs/design/obsolete/swiss-ui-proposal.md) and a clean, separate
[preview](design/swiss-review/index.html). The preview now uses the actual folded-K PNG, existing
indigo/apricot brand colors, warm-paper surfaces, a continuous three-column grid, clear type
hierarchy and fine rules. Frosted texture is limited to popovers. The previous proposal is marked
superseded. Existing centered transport, language-column focus/restore, flag language selector,
distinct add icons, actual Points/Files tabs and status behavior remain in the specification.

Rendered and inspected workspace, focused language, component/platform and settings boards.
Checked preview JavaScript syntax and local artifact references. No application code was changed;
native platform validation and focus-state implementation follow design approval.

Browser-review revision: replaced both add-icon badge composites with purpose-drawn 24-unit SVGs,
using the same 1.6-unit outline weight and integrated center plus. Meeting uses a speech bubble;
project uses a folder. Updated the workspace and component specimens, design specification and
rendered boards; native app assets remain unchanged.

Current-element audit after browser feedback: compared App.axaml, transport, room-language,
settings and consent views, FlagIcon, language catalogs and localized text. Restored red record/stop
and yellow pause/resume circular controls, original dimensions/hover rules, existing brush values
and 8-DIP control corners. Removed the invented room-language chip dialog and audio-settings form.
The settings preview now follows the actual General page and adds circular flags only to its
existing application-language dropdown (English/中文/Deutsch/Polski). Room language and consent
windows remain native-design baselines. Added an explicit current-element mapping to the proposal.
Re-rendered previews and checked syntax; production sources remain unchanged.

Narrow-window review: toolbar side groups now occupy bounded, equally shrinking columns. Left
actions clip at their right edge and right actions clip at their left edge, keeping a 20-DIP gap
on each side of the centered, non-shrinking transport. Status text hides based on available toolbar
width while bottom status remains. Checked an 800-pixel preview; recorded a narrow-workspace image.
Decision confirm/dismiss buttons also share a centered 32-DIP action row with a 7-DIP gap.

### Liquid glass UI proposal — awaiting approval

Prepared [Quiet glass](https://github.com/TONiiV/Kanal/blob/8783e2c7d31c554fe4427ebe6acc3a2b0b15593c/docs/design/obsolete/liquid-glass-ui-proposal.md) in `codex/new-ui`, with a
self-contained [visual review](https://github.com/TONiiV/Kanal/blob/8783e2c7d31c554fe4427ebe6acc3a2b0b15593c/docs/design/obsolete/liquid-glass-review/index.html) and three rendered boards:
meeting workspace, components/platform chrome, and settings/dialogs. The proposal follows the
user's title-bar reference without an in-window File/Edit/View strip, uses neutral plus indigo,
and applies restrained glass to panels while keeping transcript content opaque. It specifies
fonts, controls and states, icons, input adapters, motion, platform safe areas and material fallback.

This is an approval artifact only: application sources and existing behavior are unchanged.
Approval would replace the provisional Conversation K colors and speaker/flag color treatments,
while retaining the approved workspace layout and lifecycle constraints. Boards were rendered in
headless Chromium and visually inspected; native Windows/macOS blur and caption behavior remain
implementation validation work. No .NET tests are needed for this documentation-only change.

Follow-up revision: removed back/forward controls and moved existing meeting actions into one
56-DIP topmost row aligned with the three body columns. Reviewed the actual views and shell
bindings: the preview now uses visible Points/Files tabs (Speakers remains hidden in code),
includes project-add and decision-dismiss entries, title regeneration and a compact status/input
meter footer, and shows recording-time selection locks. Available preview icons reuse repository
SVGs. The proposal includes a code-to-design mapping and preserves existing commands, flyout
contents, availability, splitter bounds, and current 272-DIP sidebar defaults. Re-rendered all
three boards and checked script syntax; no production UI code has changed.

Latest screenshot-based revision: center transport geometrically within the transcript column
using equal flexible zones on either side. Restore the actual per-language transcript columns and
existing overlapping flag selector style. Each column now has a working preview-only focus/restore
button; focus fills only the middle region and preserves the chosen language set. Added a fourth
rendered board for focused German. Distinguish new meeting (people + badge, primary) from project
add (folder + badge, neutral), retaining the existing project-add menu. Flags explicitly remain a
content exception to the proposed neutral/indigo interface palette. Native column focus state and
its preservation rules are specified as implementation work after design approval.

---

## 2026-10-03

### Switching the microphone while recording

The microphone menu stays enabled while a meeting is live (`CanChooseDevice`); the capture-profile
menu stays locked (`CanChooseAudio`). A pick updates the active microphone id and
restarts capture the way pause/resume does — release, then reopen — so the transcription session,
the relay and the saved WAV carry on; in an online meeting the computer audio is reopened with it. A
pick while paused only updates the id and resume opens it. The attestation records the profile, not
the device, so consent is unaffected.

- **Only the operator's pick moves capture.** `RefreshDevices` re-selects by id or falls back to
  the list head, and clearing a bound ComboBox nulls its selection; neither may switch a live
  capture. Refreshes are fenced with `_refreshingDevices` and null picks are ignored, so a lost
  active microphone still stops an online meeting with `device_unavailable` instead of silently
  moving to whatever is first in the list.
- **Live, the menu shows the device in use or none.** A ComboBox raises nothing when the item it
  already shows is picked again, so a refresh that fell back to the list head made that device
  unpickable — after an in-room unplug (the room stays live with no audio) or on a meeting started on
  the default device. While live, `RefreshDevices` selects by the active id and shows none when it is
  gone; on Stop an empty selection falls back to the list head again.
- **A switch restores the live status line.** An in-room fault writes *audio failed* into the status;
  a switch that brings audio back puts back the status the room opened with (`_liveStatus`, which
  keeps the *not saved* and relay-warning suffixes).
- This supersedes the 2026-10-02 consent bullet's "used for … the capture" for the microphone only;
  the profile is still what consent covers. ADR 0050 carries the matching amendment.
- Selectors stay locked from Start until the room is live, as before.

### Online meeting audio: capture all computer audio, no output selector ([ADR 0050](adr/0050-native-online-meeting-audio.md) amendment)

An end-to-end test on macOS heard the remote side only when the meeting app played to the device Kanal
tapped; with headphones or any other output Kanal captured silence. Computer audio was captured per
output device: a device-bound `CATapDescription(excludingProcesses:deviceUID:stream:)` on macOS and
endpoint loopback on one render endpoint on Windows. Kanal plays no audio, so the output selector only
ever chose which device to miss.

- **macOS 14.2+:** the tap is `CATapDescription(stereoGlobalTapButExcludeProcesses: [])` — every
  process on every device. The private aggregate still lists the default output at Start as its clock
  sub-device: an aggregate with the tap alone ran its IOProc at the same rate on a development
  machine, but without the capture permission every sample was zero, so dropping the sub-device (and
  with it the headset-microphone leak) is not adopted unproven. The C ABI lost its device-UID
  argument. ScreenCaptureKit (macOS 13–14.1) was already device-independent.
- **Windows:** WASAPI process loopback (`VAD\Process_Loopback`, `EXCLUDE_TARGET_PROCESS_TREE` on
  Kanal's own pid) through `ActivateAudioInterfaceAsync`, initialized at 44.1 kHz 16-bit stereo
  because process loopback has no mix format, then the shared downmix/resample path. NAudio exposes
  `AudioClient` and the activation interfaces but keeps the activation function and enums internal,
  so the P/Invoke, the `PROPVARIANT` blob and an agile completion handler are hand-written. Requires
  Windows 10 2004 (build 19041); older builds report Online meeting as unavailable with that reason.
  Compiles on macOS; **not run on Windows**.
- **Seam:** `ISystemAudioCaptureService` no longer derives from `IAudioCaptureService`; it is
  `Backend` plus `CaptureAsync(ct)`, so there is no device id to plumb or enumerate.
  `OnlineMeetingCapture.CaptureAsync(microphoneId, ct)`; `system` diagnostics carry an empty
  `Device`.
- **Host:** the output ComboBox with its view-model list and selection, and the output half of
  the device-loss check are gone; a device-list change can now only stop an online meeting for its
  microphone, and computer-audio loss arrives as a capture fault. The meter keeps its label under a
  new key, `computer.label` (zh 电脑声音). Output-default listeners added for the selector (Core
  Audio `dOut`, WASAPI render default) are removed with it.
- **Doctor:** `devices` lists microphones only; `system <seconds>`, `online <seconds> [mic]`.
- **Audio test removed.** The 10-second *Test audio* button, its command and its three strings are
  gone. The operator checks both meters after Start; `Kanal.Doctor system|online` stays the local
  check without a meeting. Capture now always runs inside a session, so the preview branches of the
  fault and unavailable reports are gone too.

## 2026-10-02

### Online meeting audio: mixer, host wiring and diagnostics ([ADR 0050](adr/0050-native-online-meeting-audio.md) slice 3)

`OnlineMeetingCapture` mixes microphone and computer output onto one 16 kHz timeline; the host
starts it for the Online meeting profile, and `docs/online-meeting-audio.md` is the diagnosis and
manual-acceptance guide. Real two-party calls, unplug/replug, Bluetooth switching and the macOS
signed-bundle permission paths are listed there as not yet verified.

- **Thresholds, and why they are separate.** A transient stall must lose nothing; a sustained one
  must fail loudly rather than emit seconds of invented silence.
  - `PlayoutDelay` 100 ms: absorbs callback jitter. NAudio's `WasapiCapture`/`WasapiLoopbackCapture`
    run with their defaults (polling, 100 ms buffer), so chunks arrive about every 50 ms; the IOProc
    and loopback are burstier. Negligible next to transcription latency.
  - Write cursor: a source's chunks continue its previous chunk only while that position is still
    unread; otherwise the chunk re-anchors to its arrival time, never behind what the mixer already
    read. Device crystals drift tens of ppm against the host clock; a fixed snap window let a slow
    clock push whole chunks behind the read position (13–41 % of samples lost in simulation).
  - `MaxSourceLead` 500 ms: a fast source clock may run ahead at most this far; the newest excess
    is dropped and counted, unread audio is never overwritten.
  - `ClockStallLimit` 2 s: the 20 ms mix timer can oversleep under GC, UI or CPU load; on waking
    the mixer emits every due frame back-to-back, so a stall up to 2 s is caught up with continuous
    samples. Beyond that the machine slept or is saturated → `clock_stalled`.
  - `SourceBuffer` 4 s per source: larger than the stall limit plus the playout delay, so a
    caught-up stall reads intact samples instead of overwritten ones.
  - `ConsumerStallLimit` 60 s (3 000 frames, about 2 MB): the consumer awaits the transcription
    push, and Gladia's receive loop holds its send lock across a reconnect's TCP/TLS connect, which
    only the OS times out (about 21 s per attempt on Windows) on top of 1/2/4 s back-off. A shorter
    limit stopped meetings on ordinary network trouble; past 60 s the provider has failed by its own
    rules → `consumer_stalled`. Not dropping instead is deliberate: a sustained stall must fail
    loudly, never silently shorten the recording.
  - Mix: each source at −3 dB, then saturation. Halving each source cost a lone talker 6 dB, the
    common case; two loud sources overlapping clip briefly instead of wrapping.
  - Silence (`SignalWatch`, shared by host and Doctor): `SoundPeak` 0.003 of full scale (about
    −50 dBFS, above a loopback's noise floor), `StartupGrace` 8 s (nobody speaks in the first
    seconds of a call; the 10 s test still concludes), `RemoteStartupGrace` 30 s for the computer
    output, judged only after the room has spoken (the far end is silent until then, and a loopback
    delivers nothing while nothing plays), `QuietLimit` 120 s (a 90 s pause in a meeting is
    ordinary; two minutes of nothing from one side is worth a non-imperative hint).
- **Transcription push failures** are logged under `asr` as `transcription_push_failed` /
  `transcription_push_recovered`, never as a device fault; the room stays live in both profiles and
  frames are dropped until a push succeeds, as Gladia does itself while reconnecting.
- **Closed fault codes** (`AudioCaptureException.Code`): `permission_denied`, `device_unavailable`,
  `source_ended`, `source_failed`, `clock_stalled`, `consumer_stalled`, each with its source
  (`microphone`, `system`, `mixer`). The same code reaches the diagnostic event, the host log line,
  the localized status text and Doctor's exit code.
- **Host lifecycle.** Pause now releases the capture devices for both profiles and Resume reopens
  them, instead of holding the microphone open and discarding its audio; one teardown path serves
  Pause, Stop, device loss and faults, and a Pause/Resume that lands after Stop or in the next
  meeting does nothing. Device loss is judged on the ids the meeting started with, never on the
  dropdown selection, and a failed output enumeration is not a loss. An online fault stops the
  meeting with a localized reason; an in-room fault keeps the room live as before, now with the
  localized reason too.
- **Doctor** `system`/`online` print a per-source summary and exit 0 (sound), 2 (fault, bad
  arguments, unlisted device) or 3 (silent, naming the source); they write no file and make no
  network call.
- **Consent.** Profile, microphone and output are captured before the consent dialog and used for
  the attestation and the capture; selectors are locked from Start until the room
  is live.
- **Follow-ups (macOS, untested on hardware):** the Core Audio tap session reports no error after
  start, so a dead tapped output pads silence instead of stopping; the private aggregate lists the
  output device as a sub-device, so a headset's own microphone may be mixed into the computer-audio
  source. Both are listed under known risks in `docs/online-meeting-audio.md`.

## 2026-09-23

### Update check and minimum supported version ([ADR 0056](adr/0056-update-check-and-minimum-supported-version.md))

A release without an update check can never be told about the next one, and a desktop installer
cannot be recalled. So `v1.0.0` waits for an update check; everything past checking waits for
real install numbers.

- **Decided in an eleven-question interview:** desktop host only, one channel. The manifest comes
  from the relay Worker (`?action=update`, values in `wrangler.toml` `[vars]`), the URL is compiled
  in and `KANAL_UPDATE_URL` overrides it for tests. No download link while testers get private
  links; the notice says to contact the maintainer.
- **Minimum supported version, enforced twice:** the host disables Start with an inline reason, the
  relay refuses `create` from an older `X-Kanal-Version` (missing header = pre-1.0.0). Unreachable
  manifest = carry on. Checks at launch and every 24 h, never during a meeting; a running meeting is
  never interrupted. No off switch.
- **Placement:** the notice sits right-aligned on the settings row at the foot of the left sidebar;
  Settings → General → Version shows it too, with a check button. No dialog.
- **Plan:** host slice (Core policy with TDD, UI, i18n, version header) must merge before the
  `v1.0.0` tag on #125; the Worker slice can land after 1.0.0 but deploys before the host's first
  real call. Silent install (Velopack/Sparkle, MSI signing) gets its own ADR later.

### Chinese meeting names take quotation marks, not book-title marks

Operator report: 删除《支架料号 KX-4402》. 书名号 are for published works; a meeting name is a name,
and zh.json already quoted every other name — a key, a model, a taken title — with “{0}”. The four
strings added with the delete, bundle and browse slices now match. Dropping the marks entirely was
rejected: a title running straight into the sentence (把支架料号 KX-4402打成一个文件) leaves no
visible edge. `LocalizationTests` fails on any 《 or 》 in the Chinese table.

### Open folder from the Files tab

The Files tab gains an Open folder button beside Import file, for the meeting the tab is showing
(the sidebar selection) and disabled with none, like Import. The check-then-open body of the
sidebar's Open folder item (#132) moved into `SystemFolders.OpenMeetingFolder`, so both entry points
refuse a missing folder rather than letting `SystemFolders.Open` recreate it empty. A failure lands
in `Files.ProblemNote`, under the list the operator is looking at, not in the sidebar's note.
`Show` now clears that note, so an open or import failure on one meeting no longer reads as the
next meeting's problem. The two buttons sit in a `WrapPanel`: German labels do not fit side by
side at the default panel width.

### Demo mode only in development

The operator asked that Demo — scripted not be offered on a normal install. The mode list now
contains Demo only when `KANAL_ENV` is `development`, compared case-insensitively after trimming,
and read the way the other `KANAL_*` variables are (`SettingsStore.ReadEnvAllScopes`: process, then
user, then machine scope). Any other value, or none, hides it. The Demo pipeline itself is untouched.

The decision is a `development` constructor parameter on `MainViewModel`, passed only by the
production constructor; the seam defaults to `false`. `TestViewModels.Hermetic` passes `true`, so
the headless suite keeps running Demo without touching the network, and no test mutates the process
environment.

Fallback: the mode is not persisted, so there is no saved Demo to migrate — the only question is
what the app opens on. It still opens on the first row, which outside development is Cloud
transcription · Cloud translation. That is the first mode that can run whenever any can: Cloud ·
Local needs the same key plus a downloaded model, and both local-transcription modes cannot run yet.
Without a key the row states the missing key, which is the operator's next step. The empty-state
line "Demo needs no key." is dropped in all four languages, and `.vscode/launch.json`'s demo target
sets `KANAL_ENV=development`.

### Start says it is connecting, connects in parallel, and names the meeting first

Operator report (Cloud/Cloud): after the consent dialog the app sat for about five seconds with
nothing on screen; was it loading a local model or naming the meeting? Neither. Cloud/Cloud plans no
local model, so there was no warm-up and no titler. The room id is stamped right after consent
(`RoomIds.New`, one-second resolution) and "Room … open" landed 4.2–5.7 s later in Cloud/Cloud and
1.9–3.3 s later in Demo (log of 2026-09-23). In that window Start awaited, one after the other: the
gateway room creation (`GatewayRelayPublisher.CreateRoomAsync`), on a restart the `room.moved`
publish on the previous channel, the Gladia session (HTTP init + WebSocket), then the `room.config`
and `room.transcribing` publishes. `IsStarting` was only set around model warm-up, and the record,
and with it the name, was opened only after all of that.

- **Starting phase.** `IsStarting` is true from consent until the room opens or the start is
  abandoned, so the stop mark's spinner shows, and the status line reads "Connecting…" (the
  model-loading line while a model warms up). One cancellation token reaches warm-up, relay
  creation (`CreateRoomAsync`'s HttpClient) and the transcriber's connect. Stop during this phase
  only cancels it; the start tears itself down once it sees the cancellation, rather than Stop
  disposing providers under a connect still in flight.
- **Parallel.** Relay room creation starts right after consent, before warm-up, as a task. The
  session is handed a `PendingRelay`, an `IRelayPublisher` whose publishes wait for that task, so
  `MeetingSession.StartAsync` connects the transcriber while the relay room is still being created
  and its first publish (`room.config`) waits for the relay. Chosen over letting `MeetingSession`
  accept its relay later: its contract (one relay from construction; config, then transcribing,
  then the pump) is unchanged, and the ordering guarantee stays inside it. The room now opens after
  the slower of relay and transcriber instead of their sum. A relay failure still resolves to the
  null publisher with a warning, so the QR goes and transcription does not. `room.moved` on the
  previous channel is now sent once the new session has started, so a failed restart no longer
  redirects phones to a room that never opened.
- **Name first: the record opens at consent (option a).** This is what ADR 0054 decision 2
  words, and it supersedes the 2026-09-12 note that kept the record at room open. The default name
  is on screen in the heading and the sidebar at once and is the same string the record holds: one
  `_utcNow()`, one write. A start that fails or is abandoned hands the record back through
  `WorkspaceSidebarViewModel.DiscardRecord`. A record created for the start is deleted; a reused
  blank record is saved back as it was (`StartedAt` null, its old title), so the binding rule
  still reuses it; the selection returns to where it was. "Cancel or failure leaves nothing behind"
  holds. Option (b), a heading-only preview with the record written at room open, was rejected.
  While an ended record is selected, the heading and body show that record, so a preview would need
  its own override of `MeetingTitle` and would still leave the sidebar without a row. The row carries
  its Recording mark from consent, which also keeps it from being deleted mid-start.
- **Log.** `relay`: "Relay room created in N ms." (or the failure, with its elapsed time). `room`:
  "Transcriber <id> connected in N ms." (from `MeetingSession.StartAsync`). The "Room … open" line
  now ends with "N ms after Start", counted from consent.
- The `RelayPublisherFactory` test seam now returns a `Task` and gets the start token, so a test
  can hold relay creation open and cancel it.
- Review fixes (2026-10-05):
  - The room-open step reads the current record before it sets `AudioPath`. A rename typed while
    the room connects is kept. Before, the step saved the copy from consent and wrote the default
    name back.
  - `StartAsync` clears `IsStarting` in a `finally` block. An exception after consent, or during
    the teardown in `AbandonStartAsync`, no longer leaves Start disabled.
  - `room.moved` is the commit point of a restart. The start checks for cancellation before it
    sends `room.moved`. After `room.moved` is sent, the new room opens. A Stop pressed during the
    publish then stops the new room normally, so the phones that moved get `room.closed`.
  - `DiscardRecord` deletes the record from its own workspace (`WorkspaceId`), not from the
    selected workspace. A workspace switch during the start no longer leaves a record behind.

Open: a gateway that hangs still holds the room for up to its 15 s HttpClient timeout, because
`room.config` waits for the relay. The fix would be to open the room on the transcriber alone and
let publishes queue behind the relay. Not done here.

## 2026-09-15

### Rename and generate a title from the sidebar menu

Operator report: every ended meeting's title was read-only. The heading gated renaming on
`IsViewingAnotherRecord`, and `_sessionRecordId` deliberately survives Stop, so after one recording
every other record counted as "another record" for the rest of the run. The gate is now
`IsTitleReadOnly` — read-only only while a meeting is being recorded and a different one is on
screen.

Each meeting row's three-dot menu gains Rename (inline editor in the row; Enter or losing focus
commits, Esc abandons; a taken name is refused with the same note as the heading) and Generate
title. Generate is enabled when the active translation model is downloaded and otherwise stays in
the menu disabled, its header carrying the reason, since a disabled `MenuItem` never shows a
tooltip. It uses the downloaded local translation model even in Cloud or Demo mode, loading it only
for the naming and disposing it afterwards. It is disabled, with the reason in its header, while a
room is running or starting, and Start is disabled while a naming is in flight: sharing the live
translator's generator would stall translation and race Stop's disposal, and a second load would
double the weights in memory. A meeting with no final lines on disk (no transcript, a missing file,
nothing said) is not named at all — a model asked to name nothing invents a title — and says so.
One naming runs at a time. A generated name that collides is numbered, as mid-meeting naming
already was; that step is `MeetingTitling`'s, reused rather than repeated.

A rename or naming that lands on the record being recorded also moves `Titling`, so the heading
and the auto-namer never hold a stale name. `_titler` is cleared when providers are disposed:
it shared the translator's generator and would otherwise be called after its weights were freed.

### Title editor selection and sizing

Operator review: renaming the meeting title showed select-all as a solid black block, the text sat
off-centre, and the edit box ran the width of the column. FluentTheme selects `TextBox` text in
`SystemAccentColor`, which `App.axaml` redirects to Ink for checkboxes and radios, and leaves the
selected glyphs in the Ink foreground — ink on ink. `MeetingTitleEditor` now sets `SelectionBrush`
Ink and `SelectionForegroundBrush` Paper, the true inverse the operator asked for. It is scoped to
the editor on purpose so no other text box changes in this PR; the others still select ink on ink and
are a candidate for the same two setters in the global `TextBox` style. A faint ink tint was tried
first and rejected: at 20% it reads like a `Rule` hairline, not a selection.

`MeetingTitleEditor` was stretched to the row height set by the language-avatar button, so its 2px
underline sat below the text. It is now `VerticalAlignment="Center"`, `MinHeight="0"`, and matches
the read view's own transparent 2px bottom border, so entering edit mode moves neither the text nor
the rule. Fluent's `:focus` template style also swapped in a 2px Ink box on all four sides and a
white fill; a local style keeps the underline only. The editor hugs its content (`HorizontalAlignment="Left"`,
`MinWidth="120"` so an emptied title keeps a rule to type on) and a long title fills the
column and scrolls rather than overflowing into the flags. The earlier global
`VerticalContentAlignment="Center"` was dropped: it re-centred a dozen other text boxes,
including the multi-line join URL. Opening the editor resets the caret to 0 before `SelectAll()` —
Avalonia 12's `SelectAll` leaves the caret where the last edit put it, which scrolled a long title
to its end on a second rename.

Tests assert laid-out outcomes (height, top and text centre unchanged across the toggle; width under
the column for short zh/en/pl titles and bounded for a long one; caret at the start after reopening)
rather than echoing setters. The read-only title still overflows under the flags in a narrow window
(900px); that predates this change and is left for a follow-up.

### The transport carries no text; the loading spinner is a ring on the stop mark

Operator review of #129: the hairline indeterminate `ProgressBar` rendered straight across the stop
mark. FluentTheme gives a horizontal `ProgressBar` a 200 px minimum width, so the `Width="20"` in the
markup never applied and the bar spilled out of its 20 px `Panel`. The spinner is now an `Arc`
inside `StopMark` itself, 34 px like the disc it circles and rotated by a style animation, so it
cannot reach a neighbour; a test holds its bounds inside the mark.

The operator also wants no words beside the transport at all. `CompactState` and its six `state.*`
strings are removed; the bottom status bar already said the same thing at greater length. A test
walks idle, loading, running, recording-only, recording and paused and fails if any visible text appears inside
`Transport`.

## 2026-09-14 — Drop the in-room capture note, add dismiss

The note band under the toolbar always told the operator the obvious ("use the selected microphone
for everyone around this computer") whenever in-room capture was picked — manual review verdict:
unnecessary. `capture.inroom.guidance` and its four locale strings are gone; `CaptureProfile.GuidanceKey`
is now nullable, so a profile can carry no note at all. `ShowCaptureNote` now also requires actual
text (guidance or an unavailable reason) and adds a single dismiss flag with a ✕ button — the `close`
SVG glyph, matching every other icon in the bar — at the band's right edge, resetting whenever the
selected capture profile changes. The ✕ dismisses only the guidance line: the red unavailable reason
(e.g. Online's "Computer-audio capture is not in this version.") stays on screen and cannot be
dismissed, since it is the only explanation for why Start is disabled; the ✕ itself only shows when
there is guidance left to dismiss.

## 2026-09-14

### The ruler marks where it landed

Clicking a tick scrolled the columns to the anchor utterance and then left the operator to guess
which of the visible sentences was the one they asked for. `BubbleViewModel.IsJumpTarget` now
carries that answer: `ColumnViewModel.MarkJumpTarget` moves a single mark within a column,
`MainViewModel` drives every column from `Ruler.JumpRequested`, and the next room starts on fresh
columns with nothing marked. The mark is a `Paper` tint bled 12px past the measure on both sides —
no colour on the text, no rule added, no animation; the live line keeps its own weight, and
`Border.rec.live.jump` gives the newest row the same bleed at its own height.

**The bleed needs somewhere to land.** The bubble `ItemsControl` clips to its bounds, the scroll
presenter clips to the viewport, and the column strip clips too, so a negative margin alone was cut
flush to the text on the left. Each column's `ScrollViewer` now reaches 12px past the column on
both sides, the bubble list is inset by the same 12px (right gutter 26 instead of 14, so the
measure is unchanged and the overlay scrollbar clears the tint), its clip is off, and the strip's
left margin moved into padding so the first column's bleed stays inside the strip's clip.

**The tint may not change the item's height.** The first draft gave the marked border extra bottom
padding. That grows the scroll extent, `OnColumnScrollChanged` reads a non-zero `ExtentDelta.Y` as
new content arriving, and — still following the live line at the time of the click — answers with
`ScrollToEnd`, undoing the jump it was meant to reveal. The second click on the same tick worked,
because by then the height no longer changed. Padding and margin are now chosen to sum to the
unmarked height, and `ScrollTo` releases follow for every column before it calls `BringIntoView`,
so a jump is a jump whatever else moves.

---

### Delete meeting menu item reads as destructive

The three-dot menu's Delete item now carries a trash-glyph icon like its import/export siblings,
and both glyph and header text render in the `Alarm` red instead of plain ink — an operator review
item overruling the earlier decision to omit a wastebasket glyph. Scoped to this one `MenuItem` via
a local `Path.glyph.danger` style rather than a new global rule.

---

### A spinner while the local model loads

Manual review flagged that a local translation model load — several gigabytes, off the UI thread —
gave the operator nothing but a short "loading" word in the toolbar and the record mark turning
into stop; the room looked frozen. `IconBarView` now carries a hairline `ProgressBar` restyled
indeterminate (`x:Name="StartingSpinner"`, ink foreground, no rounded corners) next to `CompactState`,
inside a fixed-size `Panel` so its appearance never shifts the transport buttons. `status.loadingmodel`
in all four locales gained a `{0}` for `plan.Status.TranslationLabel` — the label the planner already
builds from `LocalModelInfo.DisplayName` — so the status line names the model rather than saying
"the translation model" with no way to tell which one.

---

### Open folder from the meeting menu

An operator who wants to hand a colleague the raw transcript file, or drop a drawing straight into
a meeting's folder from Finder, had no way to find where Kanal keeps that meeting on disk. The
three-dot menu now has an Open folder item, next to Export and before Delete, that reveals the
meeting's own record folder in Finder or Explorer.

Code review flagged that the first pass trusted the filesystem too much: reaching outside Kanal —
Explorer's own `Process.Start`, or a folder someone dragged to the trash between meetings — can
fail in ways a menu click should never surface as a crash. Opening the folder now fails soft: if
the record can't be resolved, if its folder was moved or deleted outside Kanal, or if the OS
refuses to open it, the sidebar's problem note says so in the operator's own language and nothing
throws. A folder that no longer exists is reported rather than silently recreated empty, because a
meeting's folder reappearing empty reads as "your recording is fine" when it is not.

### Sidebar wordmark reads KANAL

The wordmark next to the app mark in the sidebar header was lowercase "kanal"; it now reads
"KANAL", matching the app name elsewhere. The negative letter-spacing tuned for the lowercase
glyphs read cramped in all caps, so it moved to a light positive tracking. The splash window still
reads lowercase "kanal" — out of scope for this change, left as a follow-up.

## 2026-09-12

### Consent before a record exists (ADR 0054, slice 2)

The permanent consent checkbox in the toolbar became the dialog record opens: two independent ticks
(also save the audio file / I have informed all participants), Confirm and start disabled until the
second one is ticked, Esc and Cancel leaving the workspace untouched. `MainViewModel.CanStart` no
longer reads a consent flag — the dialog is the gate, and the button has to be pressable for the
question to be asked at all. The audio tick is a one-off: `RecordingPathFor` takes the answer as an
override and the setting is never written back, so cancelling audio for one sensitive meeting cannot
silence the next. The remote-participant reminder is now one fixed line, emphasised under the online
capture profile rather than replaced by it — the old two-way switch on the capture profile left a
hybrid meeting (a few in the room, a few on the call) with no remote reminder at all.

**The record is still opened after the session starts, not at confirmation.** Decision 2 words it as
"created the moment Confirm and start is pressed"; slice 1 deliberately opens it after
`session.StartAsync()` returned, because a start that fails afterwards — unreachable ASR, a model
that will not load — would otherwise leave a record with `StartedAt` written, which the binding rule
then refuses to reuse. One junk record per failed start is worse than the few hundred milliseconds
between the two points. What the decision is actually protecting is preserved: everything the
operator can cancel happens before anything is created or cleared, and `consent-confirmed-at` is
stamped when the dialog returns, not when the room opens.

**No workspace, no meeting** is served by creating one rather than by refusing: the first launch gets
`Documents/Kanal` under the name `Kanal` through `WorkspaceStore.EnsureWorkspace`, called only from
the production store factory so no headless test writes into the developer's Documents folder. A
host that then finds no workspace has lost the folder, and a missing drive may not cancel a meeting
— it still runs and still says plainly that nothing is being kept.

Titles: the default is the workspace name plus `StartedAt` to the minute in the operator's own zone,
written through the record rather than `Titling.Rename()`, so `NamedByHand` stays false and a
generated title still replaces it. Only the placeholder is overwritten — a record named by hand
before it was ever recorded keeps that name. Uniqueness lives in `WorkspaceStore`, where every
rename already passes: `RenameMeeting` refuses a title another meeting in the workspace holds
(`StoreProblemKind.TitleTaken`, localised on the way to the operator), and `FreeTitle` hands a
generated title the next free number, which `MeetingTitling` applies before the suggestion lands so
the heading and the sidebar row can never disagree. Creation stays exempt: every record starts as
the same "New meeting" placeholder, and numbering that would survive into the default title.
### 单场会议的迁移包，JSON 导出取消（ADR 0054 切片 4）

**JSON 导出删除。** `MainViewModel.BuildJsonExport`、工具栏菜单里的那一项、`export.json.button`
四语字符串、以及只服务于它的 `CaptureProfile.JsonValue` 一并去掉；Markdown 导出原样保留。结构化数据
由记录文件夹里的 `transcript.jsonl` 承载，`docs/PRD-v0.3.md` 的「md/json 纪要导出」按 ADR 表格改成
「md 纪要导出」。

**扩展名选 `.kanal-meeting.zip`。** 两段扩展名：后半截让 Finder、资源管理器和任何解压工具照常打开它
——收到包的人不一定装了 Kanal，能先看一眼里面是什么比一个自定义扩展名重要；前半截说明这是什么包。包内是 `manifest.json`（记录 id、标题、语言、`StartedAt` / `EndedAt`，带
`schemaVersion`，版本不符直接拒绝而不半读）、`transcript.md`、`transcript.jsonl`、`attachments/`，
以及勾选后才有的 `audio.wav`。用 `System.IO.Compression`，没有新依赖。

**`transcript.md` 在打包时从 jsonl 现渲染**，不复用 `MainViewModel.BuildMarkdownExport`：后者要的是活动
会话里的发言人显示名和知情确认凭证，一条躺在磁盘上的旧记录两样都没有。包里的 Markdown 因此写的是
diarization 标签（`S01`），这是 jsonl 里实际存着的东西。

**导入判重按记录 id，只给跳过／另存为新记录。** 没有覆盖按钮——那等于承诺一套没实现的合并语义，一次
误点抹掉一小时录音。窗口右上角关掉、按 Esc、以及没有接线的问询一律读作跳过。另存时标题撞名加
` (2)` 后缀：决定 11 说的后缀规则在 main 上还没有公共的取名助手（`MeetingTitling` 没有这个能力），
所以先用与附件同名文件相同的写法；等那个助手落地，`MeetingBundle.FreeTitle` 换成调用它。

**zip 条目名是另一台机器给的字符串**，所以解包走白名单：只接受那四个固定名和 `attachments/<单段文件名>`，
`../` 与绝对路径都落不进工作空间。测试里专门往包里塞了一条 `../escaped.txt`。

## 2026-09-12
### Two controls with no second state leave the screen

PRD v0.4 §05 froze the rule for the first release: **a control that has no second state in 1.0.0
does not appear.** A control on screen is a promise; one that only ever refuses is worse than one
that was never drawn. Two controls fail the rule today.

The **Speakers tab** is hidden. Gladia's realtime stream does not diarize, so every utterance
arrives tagged `S01` (`GladiaWire`) — there is no second speaker to rename and nothing to merge into
anything. The tab, its view model and the merge controls stay in the tree untouched, behind
`IsVisible="False"`; speaker attribution is ADR 0055 and the tab comes back with it. Points is now
the only tab on screen and stays the selected one.

The **Online meeting capture profile** is disabled rather than hidden, because the operator who
plugs in for a Teams call will look for it and needs to be told, not left searching. It keeps its
row in the picker, the row is not selectable, and it carries its own unavailable reason in all four
languages — the same "a row that cannot be picked still explains itself" pattern the pipeline-mode
list already uses for Local→Cloud and Local→Local. The reason is one sentence: computer-audio
capture is not in this version. Native system audio is ADR 0050 (Track D), and the row becomes
selectable when that lands. Nothing persists the capture profile, so there is no older preference
to migrate: the default is and stays In-room, and `CanStart()` keeps its `IsAvailable` check for the
demo path that may still select an unavailable profile programmatically.

### PRD v0.4: the plan catches up with the repository

v0.3's §06 stopped at M0 — two weeks, hard kill date — and M0 shipped. Since then every piece of
work has been planned as an ADR cut into PR-sized slices, so "what is next" meant reading five ADRs
and twenty issue titles. [PRD v0.4](PRD-v0.4.md) puts them in one place as six tracks and five
serial phases, and records the decisions that shape the first release:

- **1.0.0, not 1.0.1.** No tag or release exists; the first one is 1.0.0. The version bump and the
  CHANGELOG date land in the release PR, not here.
- **The cut line.** Track A (meeting records) ships complete: the five green slices merge and the
  two missing ones — consent before a record is created (#98) and the migration bundle (#100) — are
  built first. #90, #127 and #94 wait for their tracks.
- **Hide what has no second state.** The Speakers tab has one speaker to rename until Track B lands;
  the online capture profile records the microphone only until Track D lands. Both are hidden or
  disabled rather than shown and explained.
- **Track D (native system audio) is the next sprint**, then C (local transcription), B (speaker
  attribution), E (accounts and the mainland). Serial: a phase's acceptance gates the next.

Two claims v0.3 left open are still open and are now written as such: M0's acceptance ("stop doing
the human double translation") has not been run in a real meeting, and Chinese↔Polish terminology
on real material is still the go/no-go gate. v0.3 stays in place as the dated original;
`CLAUDE.md` and the README point at v0.4.

## 2026-09-09

### One mark per mode, and a record button that reads as one

**A mode is one thing, so it gets one mark.** The pair of stage marks said the same word twice for
three of the five modes and made the operator read two glyphs to learn one fact. Each mode now
carries a single icon, and the rule behind the set is that the *shape* is where transcription runs
while an *arrow* on it means the second stage is handed to the other side: a cloud for cloud on
cloud, a cloud with a down arrow for cloud transcription landing in a local translator, a laptop
with an up arrow for the reverse, a bare laptop for local on local, and the script page for demo.
`Icons.Mode(PipelineModeId)` owns the mapping and `Icons.Stage` is gone with the last caller.

The first draft used a cloud with an up arrow for `Local · Cloud`, mirroring the down-arrow cloud.
It failed at the size it has to work at: two clouds differing only in the direction of a 4 px
arrowhead are one glyph in a dropdown row. Changing the base shape as well as the arrow is what
makes the five separable at 16 px.

The list follows the box. Every row leads with the same mark the collapsed box will show, so the
mark the operator learns while choosing still means something back in the bar. The availability
square that used to lead the row went with it: two marks on one row is the thing being fixed, and
a row that cannot be picked is already disabled and already names its blocker in the second line.
The square stays in the help flyout, which is the reference list and has the room for it. The mark
carries the state instead: a row that cannot be picked draws it in `Ink3`, the same grey its second
line already uses, through `ComboBoxItem:disabled Path.mode`. The fill had to move out of the XAML
and into a style to do it — a local value on the element beats a style setter, so the inline fill
would have kept the mark at full ink while the row greyed around it. Losing
the second glyph also gave the label back its width — Polish now sets `Lokalnie · Lokalnie` in full
instead of trimming.

**The help button belongs to the mode box.** `LeftCluster`'s first column was an open starred
column, so it took every spare pixel the window had: the mode box sat at its left edge and the `?`
that explains the mode was arranged at the right edge of the column — 293 px away at a 1600 px
window, close enough to the transport to read as belonging to it. The column is capped at 200 px
and the box stretches to fill it. The cap has to be on the column rather than on the box, and the
box has to stretch: with `Auto` the column hugs the box and the cluster stops giving up width when
it is squeezed, and with a left-aligned box the button follows the column edge rather than the box,
which moves by 75 px between `Demo` and `Cloud · Cloud`. Stretching also holds the button still as
the mode and the language change.

**The record disc nearly fills its button.** It was a 13-unit circle inside a 16-unit view box
inside an 18 px box inside a 34 px disc — a red dot in a pink field. The mark is 28 px now, the
even width nearest 85 % of the disc, and `record.svg` is inscribed in its own view box so the box
and the circle are the same thing. The wash reads as a ring.

**Reaching for a mark grows it rather than recolouring it.** Hover and press used to flood the disc
with its full colour and flip the glyph to paper. At 34 px that leaves a 3 px ring of red between
two circles the renderer rasterises independently — high contrast, and thin enough that a half
pixel of difference between them reads as an off-centre hole. The mark now scales to 1.1 over
140 ms on `CubicEaseOut`, about `RenderTransformOrigin` 50 %/50 %, and nothing changes colour.
Pressed repeats the hover scale so the theme's own press shrink cannot take over.

Measured headless at 1:1, the wash disc and the red disc are concentric at rest — both centred on
the same pixel, the ring exactly 3 px on every side — and the hovered disc is 30 px against the
resting 28 px on that same centre. The two `:pointerover`/`:pressed` content-presenter rules stay, restated to
carry the wash rather than the record colour: a pseudo-class rule that activates later beats the
plain one, so dropping them would let the base button's hover ink flood the disc. They also had to
be split into one style per selector — `{TemplateBinding}` in a comma-separated `/template/` style
fails to compile with `AVLN3000: Unable to find the ControlTemplate scope`.

**1:1 was the wrong place to measure it.** The disc still looked crooked on a real screen, and it
was. Laying a 28 px circle inside a 34 px button leaves a 3 px inset, which is 4.5 device pixels at
1.5x scaling; layout rounding snaps that to 4, so the red circle sits half a device pixel up and
left of the wash it is supposed to be centred in. Against a ring only 3 px thick that is enough to
read as a crooked hole, which is what it was mistaken for the first time round. The scalings that
happen to be clean — 1, 1.25, 2 — are exactly the ones a headless test runs at by default, so
nothing caught it.

The disc now takes the button's whole 34 px box and is shrunk to 28 by a render transform about its
own centre. Render transforms are not rounded, so the two circles share one layout rectangle and
stay concentric at every scaling: measured on the rendered frame, the offset at 1.5x goes from
0.40 device pixels to 0.00. `TheRecordDiscStaysCentredInItsWashAtFractionalScaling` guards it by
calling `SetRenderScaling(1.5)` before measuring, because at 1:1 there is nothing to catch.

Measuring it wants one piece of care: `Bounds` already carries the offset inside the parent and
`TransformToVisual` adds it again, so the rectangle handed to the transform has to start at the
origin or the answer comes back with the inset counted twice.

That last part needed the circle redrawn. Written as two half arcs between antipodal points —
`M0,8 A8,8 0 1 1 16,8 A8,8 0 1 1 0,8 Z`, the form every circle in the set used — Avalonia's parser
measures the geometry as a flat line of zero height and `FillContains` answers no everywhere, even
though Skia renders it as a circle. Four quarter arcs have no antipodal endpoints and measure
correctly. Only the record disc is measured rather than padded to its view box, so only it had to
change; the rest of the set is padded and never asks the parser for its ink.

## 2026-09-08

### The meeting being recorded stops being the meeting on screen

Slice 3 of [ADR 0054](adr/0054-meeting-record-lifecycle-and-storage.md) (decisions 12–14), and the
acceptance line in [the workspace design](design/meeting-workspace.md) that asks a workspace switch
not to confuse the active meeting with the record being browsed.

Clicking a record in the sidebar set `SelectedMeeting` and did nothing else. The body stayed on the
live meeting while the title row followed the record, so the heading and the transcript underneath
it described two different meetings. The part of that which actually destroyed data was quieter:
the selection change called `Titling.Reset()`, the next final of the live session started naming
again, and `OnTitlingChanged` wrote the generated name through `RenameSelectedMeeting` — onto the
old record the operator happened to be reading. Slice 1 widened the blast radius, because
`MeetingTitle` had become the export dialog's suggested file name and the heading of the exported
Markdown, and both of those followed the browsed record too.

The fix is one distinction made explicit everywhere. `_sessionRecordId` is the record this session
writes into; it is opened by Start, and it deliberately outlives Stop, because a title regenerated
after a meeting still belongs to the meeting it names. Every write now names it: the title lands on
it, the export is of it, and the speaker rename was already session-scoped and now has a test that
says so. `Sidebar.RecordingMeetingId` (already there from #112, where it is what keeps the meeting being
recorded undeletable) is the narrower thing — the record being recorded into right now
— and it is what the sidebar marks and what the return banner talks about, so the banner cannot
claim a meeting is being recorded after Stop.

**The body switches rather than the columns being rebuilt.** `ShownColumns` returns the live
`Columns` or a stored record's read-only ones, and the live collection is never touched while a
record is read: `ApplyUtterance` keeps filling it in the background, so coming back is a property
change rather than a replay, and there is no state to lose if the operator wanders off for a
minute in the middle of an hour. The stored side reuses `ColumnViewModel` and `BubbleViewModel`
unchanged, so a record read a week later is set exactly like the meeting it came from — same
columns, same translation-over-source order, same speaker colours. That last one needed
`RoomState`'s palette to become readable: colours are handed out in order of first speech, and
reproducing that rule off the stored utterances is what makes a reopened meeting look like the
meeting that was held. Nothing in a finished transcript is marked live, which is also how the read-
only view reads as finished at a glance.

**Three judgement calls the ticket left to us.** With nothing being recorded there is no active
meeting, so browsing is simply what the middle column does — a chosen record is shown read-only and
no banner appears, because a banner reading "recording X" would be a lie. A browsed record with no
transcript says so in one line instead of falling back to the "pick your languages and press
record" prose, which would be advice about a meeting the operator is not in; that prose is now
shown only when no record is chosen at all. And the title row is inert while another record is on
screen — editable it would be a write to a record the body is only viewing, which is the whole
class of bug this slice exists to close.

### Deleting a meeting starts meaning what it is about to mean

`WorkspaceStore.DeleteMeeting` has sat in the tree since #68 with nothing calling it, and as things
stand it would destroy an empty shell: the transcript is exported to a global folder and the
recording is written to another one, and neither is inside the record it belongs to. ADR 0054's
first slice moves both into `meetings/<id>/`, and from that day the same
`Directory.Delete(folder, recursive: true)` is the end of the only copy of an hour of speech. The
confirmation was written for that meaning rather than for today's: it names the transcript and the
recording, says they do not go to the trash, and says they cannot be recovered. A test asserts
those three things in all four chrome languages, so the sentence cannot quietly soften when
somebody shortens it.

Two decisions inside the dialog are worth recording. The filled button is the one that keeps the
meeting, and it is what both Enter and Escape press — the destructive action is never the one a
hurried operator hits by reflex. And the menu entry carries no wastebasket: import and export sit
above it with an arrow down and an arrow up, and a bin in that column would be the one mark on the
screen promising a way back that does not exist.

"The meeting being recorded" is, until the storage slice lands, whichever record was selected when
Start was pressed: the room writes that id onto the sidebar as it opens and clears it as it closes,
and the sidebar puts the flag back on every row it re-creates, because the list is rebuilt on every
search keystroke. The command refuses as well as greying out. A disabled menu item is not a guard —
the command is reachable from the keyboard — and the one meeting that must survive a mis-click is
the one still being spoken into. When the active-meeting slice gives the workspace a real notion of
which record the room is writing to, this is the property that gets pointed at it.

### The transcript grows a ruler down its right-hand edge

A meeting that has run for an hour is a scroll with no landmarks. The middle column keeps no tabs
— that was settled in [ADR 0054](adr/0054-meeting-record-lifecycle-and-storage.md), decision 15 —
so the way back to "the bit where the delivery date came up" is a strip of hairline marks beside
the body rather than a second view of the same text. One mark per speaker turn, laid down live, in
that speaker's colour; hover shows a preview card with the name, the offset into the meeting and
how the turn opened; a click scrolls every language column to that utterance. This is the
structural half of decision 16. The semantic half — topic boundaries as a second class of mark —
waits on [#34](https://github.com/TONiiV/Kanal/issues/34), so `RulerTickKind` exists with a
`Topic` member nothing produces yet: the point is that adding it later reconciles into the same
tick list instead of replacing it.

Three judgements are worth writing down, because each had a more obvious alternative.

**The gutter is always reserved; the marks are not.** Showing the strip only once there are two
marks would spare the empty screen a column of nothing — but it would also reflow the transcript
mid-meeting, at the second speaker turn, which is the worst possible moment to move the text
someone is reading. Thirty pixels of white space is cheaper than that, and white space is not a
foreign object in this layout.

**The strip grows downward on a fixed pitch rather than distributing its marks over the full
height.** Even distribution would slide every mark on every new turn — continuous motion in the
corner of the operator's eye. Fixed pitch means a mark, once placed, stays put, and the length of
the ruler is itself a reading of how far the meeting has got. The cost is that the strip has a
capacity: 72 slots, calibrated against the shortest supported window. Past that, turns fold in
powers of two — 145 turns re-densify to 37 marks of stride four — which is a visible compression
about three times in a two-hour meeting, and the alternative was clipping, scrolling a navigation
aid, or letting the marks get too close to hit.

**A folded mark spends no speaker colour.** Once four turns share one mark it identifies nobody,
so it goes chrome-grey and the preview card lists the names. In a meeting where speakers alternate
every turn this means the ruler loses all colour past turn 72 and degrades into a density map of
the meeting's rhythm. That is the honest reading of "the only colour on screen is people": a mark
that means four people is not a person.

The one thing that was genuinely surprising is a bug the screenshot harness surfaced and the unit
tests had not: a fourteen-turn demo run produced thirty-three marks. `ApplyUtterance` fires for
every upsert, and a translation upserts the utterance it was asked for — by which time the room has
moved on two or three turns. Each late arrival looked like the same speaker starting again after
someone else, and forked the ruler. Only a *first* sighting of an utterance id may open a turn now;
later sightings may revise the turn's opening line and nothing else.

### The right column learns to hold a meeting's folder, and its tabs learn to slide

The right column gained a third tab, **文件**, which lists whatever is sitting in
`meetings/<id>/` for the record the operator has selected on the left, and copies files from the
file system into `meetings/<id>/attachments/`. It is ADR 0054's decisions 18 and 19, and the second
of those is the more important half: the tree **shows and imports, and nothing else**. Letting a
model read an attachment is a separate decision with security consequences — the repository's
standing invariant is that only text crosses the public network, and an operator's dropped contract
or drawing is not text this tool produced. Nothing in this change hands a file to a provider.

Three things were decided where the ticket was silent.

**The tree lists the whole meeting folder, `meeting.json` and `audio.wav` included, rather than
just `attachments/`.** A file tree that quietly omits files is worse than no file tree: the operator
who opens the same folder in Finder sees more than Kanal showed them and has to work out which of
the two is lying. Everything that is there is listed, folders first, each nested level indented, and
each file carrying its size — which is also the quickest way to answer "did the recording actually
happen?" without leaving the window.

**An import never overwrites.** Two suppliers send `quotation.pdf` in the same week; the second
import lands as `quotation (2).pdf` and the first is still there. This follows the same reasoning as
decision 23 for record imports — an overwrite button promises merge semantics we have not built, and
one mis-click costs a file the operator may not have a second copy of.

**A linked folder is listed but not walked.** A symlink inside the meeting folder can point at an
ancestor of itself, and a recursive walk into it never returns.

The tab strip needed a retemplated `TabControl`. Fluent's has no `ScrollViewer` around its header,
so a right column dragged down towards its 180 px floor wraps the tabs onto a second row — and with
German chrome it does so with only three tabs, well before the Agent tab that decision 18 leaves
room for. The strip now scrolls horizontally inside its own `ScrollViewer` with a horizontal
`StackPanel` in place of Fluent's wrapping panel. The one non-obvious part is the strip's bottom
padding: Avalonia overlays the horizontal scrollbar on the bottom edge of its `ScrollViewer`, which
put the thumb on exactly the line the selected tab's pipe occupies, so a scrolled strip appeared to
have two tabs selected. The padding gives the bar a lane of its own below the pipes.

### A meeting has one timeline, and it is not the clock on the wall

`docs/design/meeting-evidence.md` has carried the same warning since the design review: nobody had
checked whether an ASR timestamp and an offset into the WAV still agree after a pause, a reconnect,
or a second file. Two features are about to depend on that agreement — speaker attribution needs the
samples of a sentence that just finalised, click-to-replay needs the byte range of a sentence spoken
an hour ago — and answering it twice would have produced two inconsistent wrong answers.
`MeetingTimeline` is the one answer, and [ADR 0055](adr/0055-speaker-attribution.md) makes it the
first slice for exactly that reason.

The unit it counts in is bytes of *accepted* audio. Wall-clock time is the obvious unit and the
wrong one: the operator steps out of the negotiation, `MeetingSession.PushAudioAsync` drops the next
minute at the door, and a timeline keeping time would have to remember to subtract that minute — in
the same second place the pause promise already refuses to live. Counting only what the session took
makes the gap not exist at all. `AudioAccepted` already fires for precisely that audio, which is why
the recorder hangs off it; the timeline hangs off the same fact one layer earlier.

The other clock in play is the transcriber's, and it is only trustworthy inside one ASR session —
reconnect and it restarts at zero. `AsrClockRestarted()` records where on the timeline the new zero
sits, and the offset is pinned to a sentence the first time that sentence is seen rather than looked
up fresh on every partial. Without the pin, a restart landing between a sentence's last partial and
its final would move that sentence forwards by the length of the meeting so far.

There are two lookups because there are two questions. `LocateInRecording` answers with a path and a
byte range inside that file's PCM data; it works for any sentence the timeline ever saw, and a
recording that started ten minutes in, stopped on a full disk, or restarted into a second file gives
each sentence the segment that was actually running when it was spoken — and `NotRecorded` for the
ones spoken between segments. `TakeRecentAudio` answers with the samples themselves, out of a
bounded ring of the last sixty seconds, which is what the per-utterance embedding of slice 4 will
consume. A final arriving after its audio has been overwritten gets `AgedOut` — an answer — rather
than a plausible byte range from somewhere else in the meeting. Spans are clamped to the audio
actually accepted, which is what leaves the ring with exactly one failure to report instead of two.

`TEndMs` is nullable, and partials never carry it. Those resolve to a span ending at everything
accepted so far, flagged `EndIsOpen`: a sentence cannot have ended after audio that had not arrived
yet, so it is an honest upper bound, and the flag stops a consumer reading it as a measured end.
The recorder is what tells the timeline where its file begins, rather than the view model computing
that at the call site — `MeetingRecorder` is already the single place that knows when a recording
starts and the single place that knows a failed write ended one.

Two things this does not fix, written down before they are rediscovered the expensive way.
`GladiaAsrSession` reconnects to the same session URL and *drops every frame pushed while it is
reconnecting*, silently: Core hands those bytes to the timeline, the transcriber never hears them,
and nothing in `IAsrSession` lets a session report the audio it refused. A reconnect therefore
introduces a bounded drift that no amount of care on this side can correct; the fix belongs on the
contract. And nothing restarts an ASR session today, so `AsrClockRestarted()` is called exactly once,
at start — it is tested directly anyway, because the day something does restart is not the day to
discover the timeline never handled it.

Also settled here: `GladiaAsrProvider.Caps.Diarization` is `false`. It was `true`, and had been
false in fact since it was written — the live request body has no diarization parameter to set, live
transcripts carry no speaker, and `GladiaWire` falls back to a single tag for the whole meeting.
`FakeAsrProvider` keeps `true`, which is what holds the "the provider brings its own" branch under
test.

### A meeting now writes itself down while it is still happening

Slice 1 of [ADR 0054](adr/0054-meeting-record-lifecycle-and-storage.md) (decisions 5–8). Until now
a real meeting was never written into a meeting record: `TranscriptPath` was set only by import and
read only by export, the live transcript reached disk only when the operator remembered to press
Export, and the recording went to a different global folder under `{RoomId}.wav`. `StartedAt` and
`EndedAt` had sat in the schema since #68 with no code on either side. A Start now opens a record,
writes `StartedAt`, and hands both artefacts one folder: `meetings/<id>/transcript.jsonl` and
`meetings/<id>/audio.wav`. Stop writes `EndedAt`.

**The transcript is appended, not batched.** The recording has patched its RIFF lengths every two
seconds since it was written, on the grounds that an hour held in memory means one crash costs all
of it; a transcript batched at Stop would have made the same host crash leave a playable recording
next to an empty file. `TranscriptLogWriter` writes one JSON object per line and flushes each one,
so the worst a kill can cost is the sentence in flight. The reader is deliberately forgiving in one
specific way: a line that will not parse is skipped rather than failing the read, because the last
line of a killed host is a line stopped in the middle of itself and every completed line above it
is still something somebody said. Two smaller things fell out of writing it. Only finals are logged
— a partial is superseded within seconds, and the export has never carried them either — and
because translations arrive after the final they belong to, the same id is written more than once
and the reader is last-write-wins by id, ordered by first appearance.

**The room id left the file system, and the title row with it.** Getting `{RoomId}.wav` out of the
audio folder was the stated goal, but the export dialog was still offering `kanal-224813-….md`, and
`MeetingTitle` was still falling back to `LoadedRoomId` when nothing else named the meeting — which
is where that suggested name came from, and which also put a bearer capability in the heading of a
transcript that gets mailed to a supplier. Both are gone. The row reads "New meeting" until a
record or a generated title names it, which is what decision 9 asks for anyway.

**Two judgement calls the ticket left open.** With no workspace open there is no folder, so nothing
is written and the status line says so, rather than the host inventing a folder or refusing to
start; slice 2 closes that hole by creating a default workspace at first launch. And a write
failure is handled the way `MeetingRecorder` already handles it for audio: `Append` never throws,
the first failure stops the log and is reported once, and every line after it is dropped silently —
retrying against a dead disk would only overwrite "disk full" with "cannot access a disposed
object". A meeting that cannot be written down is still a meeting worth holding.

The binding rule from decision 3 had to land here rather than in slice 2, because a Start needs
something to bind to: an untouched record (`StartedAt` null) is written into, anything else gets a
new record beside it. What slice 2 changes is the moment it fires — the consent dialog's "confirm
and start" — not the rule.

### The diarization catalog and its licence gate ([#107](https://github.com/TONiiV/Kanal/issues/107), [PR #127](https://github.com/TONiiV/Kanal/pull/127))

Speaker attribution needs two models. The segmentation model finds where the speaker changes. The embedding model decides whether two segments have the same voice.

`DiarizationModelCatalog` lists pyannote segmentation 3.0 as the segmentation model. It lists four embedding candidates: 3D-Speaker CAM++, 3D-Speaker ERes2Net base, WeSpeaker CN-Celeb ResNet34 and NeMo TitaNet small.

[ADR 0055](adr/0055-speaker-attribution.md) decision 16 sets the default embedding model. Measured DER on Chinese, German and Polish decides it, not parameter count. The catalog therefore offers candidates and does not rank them.

Sizes come from the GitHub releases API. We recomputed every SHA-256 from the downloaded file on 2026-09-08. The four embedding hashes also match the upstream `checksum.txt`.

**The licence gate is a constructor.** sherpa-onnx publishes Rev's Reverb diarization models in the same GitHub release as the segmentation model. Section 3.2 of the Rev licence forbids use in a commercial activity. The DiariZen weights are CC-BY-NC-4.0. NLLB and Seamless also have non-commercial licences.

A review checklist depends on attention. A constructor does not. `ModelLicense` records whether it permits commercial use. `DiarizationModelInfo` rejects a licence that does not. The two banned licences exist as named values only, so a test can prove the rejection. If someone lists Reverb, the catalog throws on first use and the test suite fails.

**Readiness never throws.** `DiarizationModelCatalog.Readiness` reads the disk. It returns `Ready` when both a segmentation model and an embedding model are present. It returns `NotDownloaded` for an unset choice, an unknown id or two models of the same role.

The catalog reports only *not downloaded* and *ready*, as [PR #126](https://github.com/TONiiV/Kanal/pull/126) does for the transcription catalog. The disk decides these two states. `DiarizationModelDownload` owns *downloading* and *failed* for one file. This follows [ADR 0053](adr/0053-local-transcription-model-and-runtime.md) decision 5. The post-meeting pass needs only "both files on disk".

`DiarizationModelDownload` holds the state of one file. A 404 or a hash mismatch ends in `Failed`, with the message on the object. It never throws. The host has no reason to show a dialog over a running meeting.

Headless tests start a demo meeting with an empty models directory. The transcript arrives. No mode status mentions a speaker model.

[Issue #107](https://github.com/TONiiV/Kanal/issues/107) asked the shared downloader to accept a full URL. That work already existed. `IDownloadableFile` has had a full `DownloadUrl` since the downloader became shared. `LocalModelInfo` builds the HuggingFace path for its own entries. The diarization records build a GitHub releases URL. The download needs no token. No repository is gated. A test asserts that the downloader receives the URL unchanged.

The embedding release tag is `speaker-recongition-models` upstream. A test pins this spelling. The correct spelling gives a 404 for every embedding URL, and the error shows only at download time.

Three items are open.

1. The segmentation asset is a `.tar.bz2` that holds `model.onnx` and `model.int8.onnx`. The BCL has no bzip2. Unpacking needs a new dependency, so it ships with the slice that loads the model. Until then, `Ready` means that the verified archive is on disk.
2. [ADR 0055](adr/0055-speaker-attribution.md) decision 14 puts the diarization models in the Settings catalog. This PR adds Core types only. [Issue #179](https://github.com/TONiiV/Kanal/issues/179) owns the Settings work. [Issue #180](https://github.com/TONiiV/Kanal/issues/180) owns the duplicate download state machine in `TranslationModelItemViewModel`. That issue also covers a race in `DiarizationModelDownload.Cancel`, which can touch a disposed token source.
3. A licence check before release. The weights are Apache-2.0, but the training data is separate. WeSpeaker trained on VoxCeleb and CN-Celeb, and both datasets tend towards research use. Check them once before a public release ([issue #107](https://github.com/TONiiV/Kanal/issues/107)).

No operator can reach these models yet, so this PR adds no CHANGELOG entry.

### The transcription catalog, and what a model turned out to be ([#72](https://github.com/TONiiV/Kanal/issues/72))

`AsrModelCatalog` lists Nemotron 3.5 ASR Streaming 0.6B in sherpa-onnx transducer format. It has
three models, one for each chunk size: 560 ms (default), 160 ms (lower latency) and 1120 ms
(higher accuracy).

The three models differ only in the encoder file. The decoder, the joiner and the token table are
byte-identical in all three. For this reason, chunk size is a catalog entry and not a setting on
one model. A new chunk size means a new encoder, which is a new download.

The catalog omits 80 ms and 320 ms. Both are published. No measurement asks for latency below 160 ms.
The 320 ms size sits between sizes the operator can already pick. One more catalog entry adds either size.

We read the sizes and hashes from the HF API on 2026-09-08. The exception is `tokens.txt`: it is
not an LFS object, so we computed its hash from the downloaded file.

Two facts follow from the four-file format:

**Local file names carry the model id.** All three models publish a file named
`encoder.int8.onnx`, and one models directory holds them all. `AsrModelFile` therefore keeps the
local name and the remote name apart. A test checks that local names stay unique across the
catalog. Without that test, a collision shows up as a model that loads and transcribes badly, not
as an error.

**Progress is weighted by bytes.** The encoder is 96% of a model. A progress bar that counts files
would stay at 25% for 600 MB and then jump to done. `ModelDownloadManager` has new overloads that
take a list of files: `IsDownloaded`, `MissingParts`, `Delete` and `DownloadAsync`. The download
overload skips files that are already on disk and counts their bytes as done. It forwards progress
through a synchronous relay, because `Progress<double>` can deliver reports out of order.

Readiness in this slice is what the disk shows: all files present, or not. The states
*downloading* and *failed* exist only while a download runs, so the view model of the Settings
*Transcription* section owns them (C-3).

`AppSettings.ActiveTranscriptionModelId` holds the choice. Null keeps transcription on the cloud
provider, the same as `ActiveTranslationModelId` does for translation. Both catalogs now build the
HuggingFace URL and the size label with one function each.

The operator cannot reach any of this yet, so there is no CHANGELOG entry.

### One downloader, not two ([#72](https://github.com/TONiiV/Kanal/issues/72))

The transcription-model catalog needs everything the translation catalog already has: a file
fetched to a models directory, streamed with progress, verified against a published SHA-256, and
left absent rather than half-written when the operator closes the dialog mid-download. That code
exists once, in `ModelDownloadManager`, and it was typed against `LocalModelInfo` — the GGUF record
of the translation catalog.

So the manager moved to `Kanal.Core.Models` and now takes an `IDownloadableFile`: file name,
download URL, expected size, expected hash. Four members, which is all it ever read off the record.
`LocalModelInfo` implements it and nothing about translation changed.

The interface is named for **a file rather than a model**, which is not pedantry. A translation
model is one GGUF; every runnable export of a streaming transcription model is an encoder, a
decoder, a joiner and a token table — so the transcription catalog record will own a list of these,
and the progress the operator sees will be the sum. An `IDownloadableModel` would have been the
wrong shape for the caller that is about to arrive, and the name is what stops it being reintroduced.

No behaviour changed and no CHANGELOG entry is owed. The download tests moved into their own file
alongside the type they exercise.

### Who said it: a decision, at last ([ADR 0055](adr/0055-speaker-attribution.md))

[#13](https://github.com/TONiiV/Kanal/issues/13) has been open since July with a "decision needed"
nobody answered, and `docs/design/meeting-evidence.md` has carried an unanswered **S1** since the
design review. Meanwhile `GladiaAsrProvider.Caps` declares `Diarization: true` — a claim that has
been false the whole time, because Gladia's `/v2/live` request body has no diarization parameter at
all. The right sidebar's speaker tab, the rename, the non-destructive merge, and the mobile page's
`Speaker.MergedFrom` resolution are all built and all have exactly one tag to work on.

The survey turned up three things worth recording beyond the choice itself.

**Two of the obvious candidates are licensed out of reach.** Rev's Reverb diarization models —
which sherpa-onnx conveniently packages alongside the one we can use — and DiariZen's weights are
both **non-commercial only**. Same shape as the NLLB/Seamless trap: attractive, well-benchmarked,
and unusable. Caught at selection time rather than before a release, which is the only time it is
cheap to catch.

**Streaming diarization is genuinely possible now, and still the wrong buy.** NVIDIA's Streaming
Sortformer has an official ONNX export in NeMo main, community ONNX weights, and a Rust
implementation proving it runs outside Python — 1.04 s latency at 15.09% DER. But its speaker count
is fixed at **four** by training (≥5 speakers degrades to 42.56% DER) against a product spec that
says 3–8 participants, and its speaker cache is deliberately left *outside* the ONNX graph: the
cache-update rules and the 128-dim log-mel front end are ~1300 lines of Rust numerics that would
have to be re-derived in C# with no reference vectors to check against. Thirteen hundred lines whose
failure mode is silently attributing a sentence to the wrong person.

**The chosen path turns a documented weakness into a product advantage.** sherpa-onnx's clustering
is markedly less accurate when it is not told how many speakers there are, and upstream's own answer
to that is "tune the threshold yourself". But the number of people in the room is something the
operator can see by looking up. A streaming model cannot accept that hint; this one can.

So: **provisional tags live, authoritative re-run afterwards.** Per-utterance embeddings clustered
online during the meeting, then a full offline pass over the recording once it ends — the second
overwriting the first through the non-destructive merge semantics that have been sitting unused
since #68. It costs a step at the end of the meeting (measured RTF 0.12–0.30, so roughly 7–18
minutes per recorded hour) and it needs one shared meeting timeline aligning ASR timestamps to
recorded audio across pause gaps and reconnects — which is also exactly what
[#63](https://github.com/TONiiV/Kanal/issues/63) needs, so the two stop being separate problems.

Also settled, and written down rather than discovered later: **overlapping speech is not solved**.
The segmentation model detects it internally, but sherpa-onnx's output carries one speaker label
per segment, so overlap collapses into a cluster. And `Utterance.SpeakerConfidence` gets no real
value yet — per-segment confidence exists only on sherpa-onnx's unreleased main branch, so the UI
shows nothing rather than a number that was made up.

### A meeting record finally gets a life ([ADR 0054](adr/0054-meeting-record-lifecycle-and-storage.md))

The workspace sidebar shipped in #68 and the meeting titler in #82, and between them sat a hole
nobody had named: **a real meeting was never written into a meeting record at all.**
`MeetingRecord.TranscriptPath` is only ever set by import and only ever read by export. A live
meeting's transcript went to a global folder when the operator remembered to press Export, its
audio went to a different global folder named after the room, and the workspace stayed empty
however many meetings were held. `StartedAt` and `EndedAt` have been in the schema since #68 with
no code on either side of them.

Two things fell out of writing this down that were not obvious going in.

**The record/session cardinality was already decided, in the relay layer, for a reason that has
nothing to do with workspaces.** Every Start mints a fresh `RoomId` deliberately — ASR utterance
ids restart at zero, so reusing a channel would let a new meeting overwrite the old one's records
by id. "Resume recording into an existing record" would have carried that id collision into the
file system. It is not a feature that was skipped; it is one the transport already rules out. What
the operator actually wants from it — a break in the middle of a meeting — is the pause/resume
that has existed since #62.

**Making the workspace the only copy changes what deletion means.** `WorkspaceStore.DeleteMeeting`
has existed, unwired, since #68, and today it destroys almost nothing: the transcript is not in
that folder and neither is the audio. After this ADR the same `Directory.Delete` call destroys the
only copy of an hour of speech — for a tool whose stated reason to record at all is that "the
recording is the only artefact that can settle a disagreement about what was actually said". Hence
the second confirmation and the explicit wording, decided as part of the same contract rather than
discovered later.

The design also removes something. A storyline panel was proposed for the right column, and then
dropped: it and "Points and decisions" describe the same meeting from the same evidence, and the
part of it that was genuinely different — the shape of the meeting over time — is better served by
the transcript's navigation ruler, whose semantic ticks reuse the topic boundaries that panel
already produces. One model pass, two renderings, no way for the two to disagree.

Superseded by this: [#64](https://github.com/TONiiV/Kanal/issues/64)'s open item "工作空间内活动会议与浏览记录关系",
and the acceptance line in `docs/design/meeting-workspace.md` that asks for the two not to be
confused now has a contract to be checked against.

### The macOS Alpha rollout plan, out of a local folder and into the repo

`docs/release/macos-alpha-rollout.md` was written on 2026-09-02 and had been sitting untracked on
the laptop since. It is the operational half of shipping the host: the signing and notarization
order, the pre-release checklist, what goes to the testers and what must never go with it, and a
five-minute withdrawal procedure. PR #27 owns the scripts; this owns the procedure, and the two
should be read together.

It arrived in a folder called `docs/04-风控管理` — risk-control management — which describes neither
the content nor anything else in `docs/`. It now sits under `docs/release/` beside the layout the
repo already uses.

Two things in it had gone stale and are corrected or flagged rather than left to be discovered on
release day. The pipeline said "install the .NET 9 SDK" while every csproj targets `net10.0`; that
is now right. And it proposes `0.1.0-alpha.1` while `Kanal.Host.csproj` carries `<Version>1.0.1</Version>`
and `CHANGELOG.md`'s newest heading is `## 1.0.1` — which the application itself displays. That one
is a decision, not a typo, so it carries a note in the document instead of a silent edit: the DMG
filename and the version the application reports must not disagree, because the version a tester
quotes in a bug report is the one they can see.

### The local ASR model was re-verified, and it changed the plan ([#72](https://github.com/TONiiV/Kanal/issues/72))

[ADR 0053](adr/0053-local-transcription-model-and-runtime.md) records the whole check. Three things
came out of it that were not assumptions anyone had made:

**Nemotron 3.5 ASR Streaming 0.6B covers the room.** Its own `processor_config.json` carries
`de`, `pl` and `zh-CN` prompts plus an `auto` prompt, and takes 16 kHz mono audio — the format
`PcmConvert.Float32ToMonoPcm16` already emits. Bare `zh` is *not* in the dictionary, so the provider
owes a `zh` → `zh-CN` mapping instead of a lookup that quietly falls through to auto.

**It streams natively, so the streaming layer #49 planned is not built.** #49 committed Kanal to VAD
segmentation plus LocalAgreement-2 because Whisper is a batch model and someone had to make it look
live. This model is a cache-aware FastConformer-RNNT: caches carry across strictly non-overlapping
chunks, and chunk size is a runtime dial (80/160/320/560/1120 ms). Writing an agreement layer over
it would add latency and a second opinion about what was said.

**There is a .NET runtime, and there is only one.** sherpa-onnx supports this model upstream and
publishes `org.k2fsa.sherpa.onnx` on NuGet. The official repo's other artefacts are `.nemo`
(PyTorch) and a GGUF for `transcribe.cpp` — the Rust runtime Handy uses, which has no .NET binding.
The ONNX Runtime GenAI export is a different runtime with an unproven .NET speech path and licence
metadata that disagrees with the base model. CoreML and MLX are macOS-only.

Two smaller facts with consequences: the licence is **OpenMDW-1.1**, not Apache — permissive in
intent, not OSI-listed, so it needs a review note in the catalog the way Gemma does. And a
transcription model is **four files** (encoder, decoder, joiner, tokens; ≈682 MB for the 560 ms int8
package), not one GGUF, which is why the shared downloader was widened to describe a file rather
than a model.

---

### The icons become files, and stop drifting off centre

Every mark in the chrome was a `StreamGeometry` in `App.axaml` — path data in a resource dictionary,
sized by hand at each of its call sites. They are 21 SVG files under `src/Kanal.Host/Assets/Icons/`
now, each a single `<path>` on a `0 0 16 16` view box, loaded through `Icons.Of(name)` and written
in XAML as `{c:Icon record}`. They stay `Path` geometry rather than becoming `SvgImage`: a `Path`
inherits the `Fill` its style sets, which is what makes hover and press invert a glyph to paper.

**Why they looked off centre.** Avalonia measures a `Path` by its *ink*, then pins the uniformly
scaled result to the top-left of the control's box — it does not centre it. A mark whose drawing is
10 units wide in a 16-unit view box therefore lost the view box's own margins and sat 3 px left of
where the drawing put it, differently for every icon. `Icons.Load` prefixes the path data with two
draw-nothing move-tos at the view box corners, so the measured bounds *are* the view box and the ink
lands where it was drawn. `IconTests` asserts `Bounds == 0,0,16,16` for all 21 files, which is the
property that keeps a future icon from reintroducing the drift.

The second half of it was arithmetic: an odd glyph box inside the 34 px transport disc cannot be
centred, so every mark rounded half a pixel one way. The `Button.mark Path` box is 18 px now — even,
8 px of slack on each side — and a test measures each glyph's centre against its disc's centre.

**The mode box says where each half runs.** The chip glyph is deleted, not restyled: a CPU says
"computer", which is true of both halves of every mode. A cloud mark and a laptop mark, drawn side
by side, say which service transcribes and which one translates. The dropdown rows keep their
availability square and their full sentence — the marks are the collapsed box's shorthand, and a
row that already reads *Cloud transcription · Local translation* has nothing to abbreviate.
`PipelineModeOption` exposes the pair as `TranscriptionMark`/`TranslationMark` so the view has no
mapping of its own to drift out of date. The labels are `Cloud · Local` rather than
`Cloud · local` in every language that has case, which needed the `de` short label added to the
existing same-word-in-target-language exemption — capitalising it made it identical to English.

**The capture picker keeps its chevron.** `LeftCluster` is a `Grid` rather than a `StackPanel`: a
`StackPanel` hands every child its desired width and clips whatever runs past its right edge, which
was always the capture picker. The mode box is the only star column, so it is the only thing that
gives up width — and it can, because it has a label to trim, whereas the picker beside it is a glyph
and a chevron with nothing to shorten. The picker is 68 px, the smallest width whose template leaves
a content slot (`width − 50`) wide enough for a 16 px glyph. `TheModeLabelGivesUpWidthBeforeTheCapturePickerDoes`
runs en and pl at 1320 px with a meeting running and asserts the mode box never overlaps the picker;
it goes red against a fixed-width mode box.

## 2026-09-07

### Auth, feedback, relay hosting and recording import documentation PR

- Product scope confirmed through Q1–Q16: accountless verified-email feedback to private issues, cloud accounts and invitations, a one-time 120-minute Gladia allowance, free local features and BYOK, mainland end-to-end availability, and consented cloud recording import (WAV/MP3/M4A, at most 60 minutes and 500 MB). Payments and paid listening-agent features are deferred.
- Archived the [52-story specification](https://github.com/TONiiV/Kanal/issues/161), the 11-ticket breakdown (now GitHub issues #162–#172, listed in the specification), individual tickets, design interview, glossary and ADR-0052 on an isolated documentation branch, as requested. Ticket granularity and testing seams are reviewable in the PR; no new tracker issues are created by this delivery.
- Reuse existing settings/workspace tasks #67/#68/#69 and mainland gateway work #41. Provider compatibility, VibeVoice measurements, mainland-network tests and production configuration remain implementation/release prerequisites.
- Documentation validation covers story numbering, per-ticket acceptance criteria, dependency order and local links. No application code or runtime behaviour changed.

### The transport marks become discs, and the capture picker stops cutting its own glyph off

Three complaints from the bar as #66 shipped it, all about the middle of the row.

**The capture picker was 62 px and needed 64.** A `ComboBox` at a fixed width narrower than its
template's minimum does not shrink gracefully: the frame border is laid out at 64 px and then
clipped away at 62, so the picker lost its left and right edges, and the content slot behind the
chevron came out 12 px wide, which cut 2 px off a 14 px screen mark. It is 76 px now — the glyph
gets its full width and the box draws all four sides. `MainWindowCompositionTests` measures the
glyph against the first clipping ancestor above it, which is the assertion that failed before.

The picker also drew one screen mark for both profiles, so a picker that fit would still not have
said which of the two was selected. In-room now carries a two-person mark and online the screen,
in the collapsed box and in the dropdown rows alike.

**Record, pause and stop are discs.** Each mark is a 34 px circle carrying a paler wash of its own
colour — `RecordWash` under the red marks, `HoldWash` under the ochre pause — with the mark itself
at full strength on top. The wash is the colour the glyph already had, not a new one: the transport
still owns the only two non-speaker hues on screen, and the pause mark still may not read as red.
Hover and press flood the disc with that full colour and flip the glyph to paper, which is the
inversion every other button in the chrome already does. Disabled drops the whole button to 0.45
opacity rather than falling through to the base `Button:disabled` rule, which would have drawn a
grey ring around a circle that never had one.

**The microphone is redrawn.** The old glyph was a rectangle, two brackets and a stem assembled
from axis-aligned segments. It is a rounded capsule in a cradle arc on a stand now, which is what
the mark means everywhere else, and it survives being read at 16 px from a metre away.

### The language that was spoken, not the one that was picked ([#28](https://github.com/TONiiV/Kanal/issues/28))

The room's language columns were being sent to Gladia as `language_config.languages`, which does not
hint at recognition — it restricts it. An English sentence in a zh/de/pl room therefore came back
tagged as one of those three, and the column that never heard it was labelled ORIGINAL over text
nobody had said in that language. In a meeting where a part number is read out in the one language
everybody happens to share, that is the worst place to be confidently wrong.

Recognition is now unconstrained: `code_switching` stays on, the `languages` field is gone, and what
comes back is what was heard. Translation targets are untouched — those are the columns on screen,
and they were always a separate list. The cost is that Gladia no longer has the room's languages as
a prior; the benefit is that the label under an utterance is now a fact rather than a projection.

`AsrSessionOptions.ExpectedLanguages` went with it. Nothing else read it, and a field that exists to
be ignored is the one a later reader wires back up. A local ASR provider that genuinely wants a
prior can reintroduce it with a consumer attached.

When the recogniser cannot place a language at all it answers `und`, and upper-cased raw that reads
like an ISO code the operator has never heard of rather than an admission. Host and phone both now
name it as unknown, in the reader's own language.

The rest of the display half turned out to be right already, and now has a guard: `UnexpectedLanguageTests`
starts a zh/de/pl room, has one English sentence spoken into it, and asserts every column shows `EN`,
no column claims to be the original, and the English words stay on screen under each translation.

### A meeting names itself, and the operator has the last word ([#73](https://github.com/TONiiV/Kanal/issues/73))

The ticket asked for three contracts to be fixed here rather than left open. They are:

**When the first title generates.** Once the room holds six finalised utterances, and once only.
Six is roughly the first minute of a meeting — enough for a model to see what the meeting is about,
early enough that the row is named before anyone screenshots it. It never fires again on its own,
however long the meeting runs: a title that changes under the operator mid-sentence is worse than a
dull one.

**Whether a generated title overwrites a hand-typed name.** Never automatically. `NamedByHand` is
set the moment the operator commits a rename, and an automatic suggestion is refused from then on.
The one exception is the operator pressing the regenerate control, which is a request, not a guess.
A result that was already in flight when the operator typed is *dropped* rather than applied late —
that race is the only way an unasked-for overwrite could otherwise happen.

**What is shown in flight and on failure.** The title row keeps whatever title it already has and
puts a muted `Naming…` beside it. On failure — a thrown provider, a cancelled request, an empty or
essay-length answer — the title is left exactly as it was and the note reads `Could not name this
meeting.` There is no dialog and no blank row; the regenerate control is right there.

`MeetingTitling` (`Kanal.Core/Meetings`) holds that policy and nothing else. The model behind it is
`IMeetingTitler`, a one-shot `SuggestAsync(lines, ct)` — deliberately not an agent runtime, no loop,
no tools, no state between calls. `GeneratedMeetingTitler` is the production implementation: it
sends the meeting's first forty finals to the same `ITextGenerator` the local translator already
uses, and refuses anything longer than eight words rather than truncating a sentence into a name
the meeting does not have. `PipelinePlanner` builds **one** `LlamaSharpTextGenerator` and hands it
to both the MT provider and the titler — a second one over the same file is a second multi-gigabyte
model in memory. Where there is no local model there is no titler, and the regenerate control is
absent rather than dead.

Every title reaches the record, whoever asked for it — a generated name the operator never touched
is exactly the one that has to survive the app being closed, so the write-through sits on the
titling change rather than on the two operator commands. Renaming updates the meeting item in place
rather than rebuilding the list; a fresh item instance reads as the operator selecting a different
meeting, and the sidebar would have reset the title it had just been given.

Renaming is durable: the title row's text becomes an editor in place (Enter commits, Escape
abandons, clicking away commits), and the committed name is written through `WorkspaceStore` onto
the selected meeting record. "Meeting title" stays distinct from the workspace name — the workspace
picker is in the sidebar and this touches only `MeetingRecord.Title`.

### The meeting title takes the top of the transcript ([#69](https://github.com/TONiiV/Kanal/issues/69))

#66 had already put the room's overlapping circular language flags at the top of the transcript.
This gives that row its left half: the meeting title, set at 22 px semi-bold, sharing one grid row
with the flags. The starred column is the title, so a long German compound truncates and the flags
keep every pixel they asked for.

There is no project-name header above it and there never was — #64's story 31 asks for its absence,
and nothing in the host had built one. The transcript/summary/decision tabs of story 38 are the
same: never built, so there was nothing to remove. Both are recorded here rather than silently
counted as delivered.

The title names whatever transcript is on screen: `SelectedMeeting.Title` when the operator is
browsing a record, otherwise the id of the room that is loaded, otherwise a placeholder — never
blank. `LoadedRoomId` is cleared when the *next* room opens rather than when this one stops,
because `Stop` deliberately leaves the session in place for rename, merge and export; a row reading
"New meeting" above a finished transcript would name the wrong thing. Generating a title with a
local model and renaming it by hand are [#73](https://github.com/TONiiV/Kanal/issues/73); this is
the row that displays whatever those produce.

One existing guard moved rather than weakened. `SettingsTheJoinCodeAndTheFlagsMovedOutOfTheirOldHomes`
asserted the flags button was docked to the top of the transcript; the flags are now inside the
title's row, so the assertion is on that row instead. What it defends is unchanged — the flags
belong at the top of the transcript, not in the toolbar or the side panel.

### The left sidebar becomes a workspace ([#69](https://github.com/TONiiV/Kanal/issues/69))

#65 left the left sidebar as a header and a settings button. It now reads top to bottom: the brand
lockup and collapse control, a search box with the new-meeting button beside it, the workspace
picker with its add menu, the meeting list, and settings at the foot. `WorkspaceSidebarViewModel`
sits on #68's `WorkspaceStore`, so nothing here invents a second idea of where records live.

The new-meeting button is the one solid control in the sidebar. It began as a ghost `+` like the
add menu beside it and the two were indistinguishable at a glance, which is the failure the
criterion names — creating a meeting has to be one clear action, not something the operator hunts
for. Weight, not colour, separates them.

Selection is styled off Fluent's accent onto ink and paper: a selected meeting takes a paper fill
and a two-pixel ink bar down its left edge. An accent-blue row would be the only chrome on screen
carrying colour, and colour here belongs to people.

Import and export are file moves, not parsers. The add menu's "import meeting record" makes a new
meeting named after the file and copies it into the meeting's folder; a meeting's own ellipsis menu
does the same into that record, and exports by copying the transcript back out. Reading a foreign
transcript into `RoomState` is a different job, and neither #69 nor the record model asks for it
yet — a parser written now would have no consumer.

Search filters the list held in memory and never touches disk; `Refresh` is the only path that
re-reads. A meeting folder that cannot be read is counted in a note above settings rather than
swallowing the meetings that still read — the store already separates the two, and the sidebar
keeps that separation instead of collapsing it into an empty list.

**What this does not do yet.** Selecting a meeting sets `SelectedMeeting` and nothing else. The
criterion "selecting a meeting shows its transcript and summary" needs an answer to a question the
design has not settled — what happens to a running meeting when the operator browses a past one —
and summaries do not exist until [#34](https://github.com/TONiiV/Kanal/issues/34). The meeting
title row and the language flags, the other half of #69, are their own change.

### The assistant sidebar becomes points and speakers ([#71](https://github.com/TONiiV/Kanal/issues/71))

The right sidebar held one list — speakers, plus the merge box. It now carries two tabs, "Points and
decisions" and "Speakers", the second being what was already there. The tab header names the list,
so the pane's own `SPEAKERS` heading and its rule went with the move.

`MeetingInsights` (`Kanal.Core/Insights`) is a plain aggregate over `RoomState`, not a provider
interface. #34 will bring a model; inventing an `IMeetingAnalyst` now would be an abstraction with
one imaginary implementer, and the panel would still have nothing to show. What the panel does
instead is state the absence: with no model connected it prints that sentence where the items would
go, rather than an empty list an operator would read as "no decisions were made". `Nothing raised
yet` is a *different* message, shown only once something is connected — the two states must not
collapse into one blank pane.

Two rules hold the record honest:

- **An item that leads back to nothing said is refused, not shown.** `Record` filters the source
  utterance ids against the room and drops the item entirely if none survive. The candidate state
  exists to stop a guess reading as a commitment; an item with no source behind it is that same
  failure with nothing left to check it against.
- **A decision arrives as a candidate and only a person makes it a commitment.** Every item renders
  its state beside its kind, and the confirm control is present only while it is a candidate. The
  supporting utterances are printed under the item, so "leads back to what was said" is something
  the operator reads rather than something they have to trust.

Two Avalonia notes, both cheap to re-break:

- The selected pane is a logical child of *both* its `TabItem` and the `TabControl`'s presenter, so
  an unfiltered walk of the logical tree meets the same control twice. The tests de-duplicate.
- Fluent's selection marker sits flush under the header content, and `TabItem.Padding` moves the
  marker with the text rather than away from it. The clearance comes from a bottom margin on each
  header instead; without it the rule strikes through the descenders of "Points".

Dismissing takes an item off the panel without deleting it — `MeetingInsights` keeps it in the
dismissed state, and a dismissed item can never be confirmed afterwards. The third tab the design
sketches, the listening agent itself, is not built here; `docs/design/meeting-intelligence.md` is a
discussion document and its open branches are not decided.

### Settings becomes six tabs ([#67](https://github.com/TONiiV/Kanal/issues/67))

The settings window was one 640 px column of eight stacked sections, so finding the log level meant
scrolling past every API key and both folder pickers. It is now a `TabControl` with
`TabStripPlacement="Left"`: General, Audio input, Transcription, Translation, Summarisation,
Workspace. Nothing was dropped — a test walks every tab and asserts each of the eighteen named
controls has exactly one home, so a setting cannot be lost or accidentally duplicated into two panes.

**The tab list departs from the ticket in one word.** #67 names the third tab "Local transcription".
The only transcription settings that exist today are the Gladia cloud keys, and the ticket gives them
no other tab; putting them under "General" would file the most-used setting in the drawer for
odds and ends. The tab is therefore **Transcription**, holding the cloud keys now and a `LOCAL MODELS`
section that says local transcription is not built yet — which is the home #72 will fill. The
alternative, keeping the ticket's name and moving the keys, buys literal compliance at the cost of
the arrangement the rest of the tabs follow: one pipeline stage per tab.

Summarisation is a pane with no controls at all, only a sentence saying it is not built and what will
be chosen there when it is. A test finds every pane that offers no interactive control and requires
it to say something instead, so an empty tab cannot ship by accident.

Two Avalonia notes worth keeping. A `TabItem`'s content stays a **logical** child of the tab whether
or not the tab is selected, so `GetLogicalDescendants` sees all six panes at once - which is why the
existing `SettingsWindowBindingTests` still find their controls without selecting anything, and why
the test that asserts selection actually swaps the pane has to read the **visual** tree instead.
Fluent draws the selected tab's marker in the system accent colour; the host is ink and paper, so
`Border#PART_SelectedPipe` is restyled.

Settings opening from the foot of the workspace sidebar was already done in #66; this ticket's first
acceptance criterion was met there.

### The centre toolbar becomes marks, and the two status bands go ([#66](https://github.com/TONiiV/Kanal/issues/66))

The bar #65 left behind was the old labelled row moved into a 766 px column, and it scrolled
sideways at the default window size to reach export and settings. [The approved
design](design/meeting-workspace.md) forbids both the scrolling and the wrapping, and its
prototype settles the arrangement: processing and capture pickers at the left, transport with the
microphone beside it in the middle, join QR at the right, and nothing else.

**The narrowing rule is three column definitions.** The bar is `*,Auto,*`. A starred column gives up
width when there is not enough; an `Auto` one does not. So the transport keeps every pixel it asked
for at any window size, and the two side clusters — which are `ClipToBounds` and aligned outward —
lose their innermost controls instead. There is no `ScrollViewer` left in the bar. The two expand
chevrons stay docked outside the three columns, because a collapsed sidebar is reachable only
through them and they may not be what gets clipped.

**One control per choice, not three.** The mode picker was a 300 px combo box plus a `?` flyout. It
is now a 160 px combo whose `SelectionBoxItemTemplate` shows a chip mark and two words
(`Local · local`), while its dropdown carries the full name and the privacy consequence per row.
Capture mode is the same trick at 62 px — a screen mark, with the two profiles and their guidance in
the dropdown. The `?` flyout stays: `modes.intro` is where the operator learns that captions always
reach the phones as text through the relay, and that is a paragraph, not a tooltip.

**Colour enters the chrome, once.** `Record` (`#C42B22`) and `Hold` (`#C08A12`) are the only
non-ink brushes on a control. The design fixes them — a red record dot idle, a yellow pause and a
red stop while running — and the worktree's `CLAUDE.md` says the approved design supersedes the
older chrome-colour guidance where they conflict. Both sit off the speaker palette so a transport
mark is never mistaken for a person, and both marks carry a shape, a tooltip and an accessible name,
so colour is never the only signal. They keep their brush through hover and press: which mark is
record and which is stop is the last thing that may change under the pointer mid-meeting.

**`CompactState` replaces `LiveNoticeText` and `ShowProcessingNotice`.** The two full-width Ink bands
are gone. Their strings were written to be shouted across a band — `RECORDING, TRANSCRIPTION AND
TRANSLATION ARE LIVE` — and none of them fits a line beside the transport, so the seven
`*.notice` keys and `paused.band` were replaced by six short `state.*` ones. Every branch is spelled
out rather than collapsed: a line that says `Live · saving audio` while nothing is being written is
the one failure the property exists to prevent.

**Three controls left the bar, and each had to land somewhere real rather than nowhere.**

- Settings is at the foot of the workspace sidebar, where story 19 and the design put it. #67 still
  owns what the dialog looks like inside; this is the button and its new home.
- The room's language flags are at the head of the transcript, where the design puts them next to
  the meeting title. #69 adds the title beside them. Leaving them in the bar was the alternative,
  and it did not fit: at 1320 px with both sidebars open the left cluster has about 310 px, and mode
  plus capture plus flags is closer to 340 — the flags would have been clipped in the default state.
- Export is behind an ellipsis in the right cluster. It belongs on the meeting record's own menu
  (#69), and this is the same affordance parked one place early rather than two labelled buttons.

The join QR moved out of the assistant sidebar into the bar, which #71 needs anyway — that sidebar
becomes points, decisions and speakers.

**What this deliberately does not do.** The capture picker and the `?` flyout are the first things
clipped when the window narrows or the status line grows; both are set before a meeting rather than
during one.

The three paused variants the bands used to distinguish - held while recording, held while recording
only, held while transcribing - collapse into one `state.paused`. The line describes what is
happening now, and while paused nothing is being written whichever of the three preceded it; naming
the suspended activity would put "saving audio" on screen at the one moment it is false. The cost is
that the line no longer says whether a WAV was open before the pause.

The marks also shift sideways when the status line changes length, because the line shares the
transport's `Auto` column: pressing pause swaps "Live" for "Paused - nothing captured" and the marks
slide about 68 px left. Reserving a fixed width for the line would hold them still, but at the
default 1320 px window the bar has only about 50 px of slack per side, and reserving the widest
state's 135 px would clip the capture picker permanently. Holding the marks still is worth less than
keeping a control reachable, so this stays. Should the marks need to be fixed, the answer is a
narrower bar budget - a sidebar collapsed by default, or the state line moved off the bar
entirely - not a spacer paid for out of the left cluster.

The recording state machine is untouched — start, pause/resume, stop, load cancellation
and the stop-in-progress guard are the same code, and `MeetingSessionTests` still holds the line
that a paused session reaches neither the ASR provider nor the WAV writer.

### An expired room says so once, instead of refusing 2000 times

- Reader tickets last 12 h. Past that the phone's backoff loop retried forever at its 15 s cap,
  collecting a 401 each time and showing "reconnecting" — a tab left open overnight made roughly
  2000 pointless requests and never told the participant the room was simply over. Item 3 of #40,
  now #70.
- The room object closes an expired socket with **4001** rather than 1000. A tidy normal closure is
  indistinguishable from every other tidy closure, so the phone had nothing to reason about and
  reasonably guessed "reconnect". 4001 is in the application-private range and is terminal.
- The phone acts only on that authenticated gateway decision. A failed upgrade still appears as
  1006 and keeps the existing retry behavior; it is never reclassified from an unverified ticket
  timestamp or the phone clock.
- Every other close code keeps the existing backoff. A locked phone, a lost cell and a roamed
  network all still have a live room to come back to, and must still come back to it. The
  transcript stays on the page either way.
- Tests: the gateway side is driven through the room object directly, because a 12 h ticket cannot
  be aged out through `?action=stream` inside a test — the Worker refuses it long before the room
  sees it. Both paths that can close a socket are covered: the expiry **alarm**, which is the only
  one that fires in the real overnight case where nobody is publishing, and `publish()`. The page
  test reads the close code from the shipped HTML rather than restating it, so the two cannot drift
  apart.

### Meeting records get a home on disk ([#68](https://github.com/TONiiV/Kanal/issues/68))

- `WorkspaceStore` is the single seam between the application and meeting records on disk. Layout,
  under a folder the operator picks: `kanal-workspace.json` for the workspace's identity, and
  `meetings/<id>/meeting.json`, one folder per meeting holding its own artefacts. Every file
  carries a schema version.
- The list of *which* folders are workspaces lives outside them all, in the application's own
  profile. A workspace on a drive that is not plugged in has to keep its row in the sidebar, so the
  list cannot be a scan of folders that happen to be reachable.
- Meeting folders are named by id, never by title. Two meetings about the same thing on the same
  day is the ordinary case in this room, not the odd one, and neither may land on the other.
- Failures are reported next to whatever could still be read, never instead of it. An empty list
  where a year of meetings used to be is the one outcome the store may never produce, so a vanished
  workspace or meetings folder, an unopenable file, a corrupt payload, an orphaned meeting folder,
  and an unsupported schema each produce a `StoreProblem` while the surviving records still list.
  `StoreProblem` distinguishes what the operator can act on: `Invalid` (a blank name), `NotFound`, `FolderMissing`
  (plug the drive in), `Unreadable`, `Unwritable`, `UnsupportedVersion`.
- Three things a JSON deserializer does quietly that this store refuses. A missing or unsupported
  schema version is not half-parsed, because the next save could write unknown fields back as loss.
  A record whose id or title is simply absent is not a record: `System.Text.Json` fills a missing
  field with null, which would list a phantom meeting whose folder no later operation could open.
  And a record has to agree with where it is: an id becomes a folder name, so a hand-edited
  `"id": ".."` would otherwise have listed as an ordinary meeting whose Delete button took the
  workspace and every transcript in it with it. Ids are plain `[A-Za-z0-9_-]` tokens, and the folder
  a record sits in is the id that counts — which also stops a duplicated folder from listing one
  meeting twice, where only one of the two could ever be renamed or deleted again. Stored artifact
  locations are portable file names inside that folder; the public meeting record resolves them to
  full transcript and audio paths and refuses any path that escapes its meeting folder.
- Adding a folder that already holds a workspace adopts it under the name already on disk — picking
  last year's folder means "open this", so the stored name outranks the one typed into the box. A
  *copy* of such a folder — a restored backup, a share mounted twice — carries the original's id, so
  it is reported rather than adopted; registering it by id alone would silently repoint the one row
  at the copy and leave the original's meetings unreachable. A workspace that has simply *moved* is
  not that: the copy is only a copy while the folder already listed is still there. Paths are stored
  canonical — absolute, without a trailing separator, and with every symlink on the way down
  resolved, because on macOS `/tmp` and `/var` are themselves links and one folder reached by two
  spellings would otherwise become two workspaces over one set of files, and the second could delete
  the first's meetings. One folder holds one row, checked on both routes in — a `kanal-workspace.json`
  restored into the wrong folder cannot take it over. The list, not the folder's own marker file,
  holds the workspace's name: a rename made while the drive was out could not reach the marker, and
  reconnecting must not undo it.
- `ForgetWorkspace` is the workspace-removal operation: it removes the row and touches no file. The
  folder is the operator's, may be a share, and may hold the only copy of the transcripts; removing
  it from the sidebar must stay reversible. Meetings, which Kanal itself created, do delete.
- One limitation, taken deliberately. A registry file that cannot be parsed at all blocks every
  operation, including `ForgetWorkspace`; there is no repair from inside the application. A single
  unreadable *row* is reported and skipped, so it cannot hide its neighbours, but the file as a
  whole is refused rather than replaced. `SettingsStore` copies an unreadable file aside and carries
  on with defaults; doing that here would answer "you have no workspaces", which is the one thing
  this store may not say.
- Nothing is wired to the UI yet. This is the model the workspace sidebar ([#69](https://github.com/TONiiV/Kanal/issues/69))
  and meeting titles ([#73](https://github.com/TONiiV/Kanal/issues/73)) will sit on.

### The window becomes three declared regions ([#65](https://github.com/TONiiV/Kanal/issues/65))

The host window was one `DockPanel`: a top bar, a bottom status line, a fixed 272 px assistant
panel, and a transcript that was whatever remained. Batch 1 of
[#64](https://github.com/TONiiV/Kanal/issues/64) needs a workspace sidebar as well, and a
leftover-space transcript cannot survive two collapsible neighbours — that is precisely how the
prototype failed, and [the approved design](design/meeting-workspace.md) rules it out.

`MainWindow` is now a five-column grid: workspace sidebar, splitter, centre, splitter, assistant
sidebar. Only the centre column is starred, and it carries a `MinWidth` of 320 px, so no
combination of collapse and drag can squeeze the transcript to nothing — the grid refuses before
the layout does. The toolbar and status line moved inside the centre column with the transcript,
which is why they now stop at the sidebar edges rather than spanning the window.

Collapse and width live in one `SidebarViewModel`, instantiated twice — the left and right
behaviours are identical, and a mirrored `Left*`/`Right*` pair would be the same code written twice:

- A width is clamped to 180–480 px on the way in, so a drag cannot leave a sidebar at a width the
  next expansion has to inherit. The prototype's range is a calibration start, not an acceptance
  number, and the constants are one edit away.
- Collapsing sets the column to zero but keeps the chosen width, so re-expanding returns to it.
  The grid writes a collapsed column back as zero on every layout pass; the setter ignores that
  write rather than clamping it up to 180 and losing what the operator chose.
- The bounds are published to the `ColumnDefinition` as well, because `GridSplitter` takes its drag
  limits from the definition rather than from the binding source. Without that the pointer would
  keep travelling past 480 while the column snapped back — the handle and the edge coming apart.
  Those column bounds fall to zero while the sidebar is collapsed, or a `MinWidth` of 180 would
  hold the column open against the collapse.
- `CanExpand` gates the two expand affordances in the centre toolbar. They sit *outside* the
  toolbar's scroller: a collapsed sidebar is reachable only through them, so they may not be the
  part that scrolls out of sight.

The three header rules land on one line because the two sidebars **follow the toolbar's measured
height**, rather than all three sharing a constant. A constant lines them up only while the bar fits
it: with a microphone mode selected and no local model downloaded, the mode picker's description
wraps and the bar measures 96 px against the sidebars' 76 — a five-to-twenty pixel step in the one
rule that runs across the whole window. `Grid.IsSharedSizeScope` was tried first and does not
equalise these rows. So the bar reports its own height to the shell and the sidebars bind to it,
which also survives whatever #66 does to the bar's contents.

The window's floor is computed from the widths the sidebars currently hold, not fixed. Two sidebars
dragged to 480 demand 1290 px; against a fixed 690 the window could be shrunk until the assistant —
and the only control that reopens it — was off the right of the screen with no way back. The two
splitter columns are pinned rather than `Auto` for the same reason: `Auto` measured a pixel wider
than the handle, and a floor cannot account for a column whose width it does not set.

The two sidebar headers are mirrored rather than parallel. Each collapse control sits on the edge
its sidebar shares with the meeting and each title on the outer margin, so the two chevrons flank
the centre and point away from it. The assistant header previously carried both on the left, which
read as an accident rather than a choice once the workspace header stood beside it.

Deliberate limitations, all for the ticket queue rather than this PR:

- The workspace sidebar is a header and nothing else. Its contents — search, project selector,
  meeting list, settings — are [#69](https://github.com/TONiiV/Kanal/issues/69) and
  [#67](https://github.com/TONiiV/Kanal/issues/67). The header reads `WORKSPACE` as a placeholder;
  the design puts the brand lockup there, and #69 replaces it.
- The two full-width status rows are still present. The design removes them in favour of a compact
  state beside the transport, which is [#66](https://github.com/TONiiV/Kanal/issues/66)'s
  acceptance criterion, not this one's.
- **The centre toolbar's horizontal scrollbar is now visible at the default 1320 px window**, where
  before it appeared only on a narrow one: the bar has 776 px instead of the whole window. The
  design asks for clipping with the transport held visible instead, and #66 carries that same
  criterion — but it gets there by replacing every labelled control in the bar with an icon mark.
  Fitting the labelled bar into 776 px would be work the next ticket throws away, so this ships as
  a known regression rather than a silent one. The expand affordances are outside the scroller, so
  neither sidebar becomes unreachable in the meantime.

### Meeting workspace prototype approved and archived

- `/to-spec` synthesis published as [#64](https://github.com/TONiiV/Kanal/issues/64), labelled
  `ready-for-agent`. The [specification](https://github.com/TONiiV/Kanal/issues/64) contains 60 user stories,
  implementation/testing decisions and explicit unresolved future scope. Its prototype viewing
  instructions were subsequently updated to the design-document location.
  It links the existing speaker, replay, local-ASR and summary work items; no further interview
  is required to begin the confirmed UI scope.

- User confirmed the final B-based UI design. The authoritative specification is
  [Meeting workspace design](design/meeting-workspace.md); it replaces the iterative layout notes
  formerly collected here. Approval covers the visual direction, not completion of production code.
- At the user's request the approved [HTML prototype](https://github.com/TONiiV/Kanal/blob/8783e2c7d31c554fe4427ebe6acc3a2b0b15593c/docs/design/obsolete/meeting-ui.prototype.html) now lives
  beside the design documents and opens directly in a browser. The CMD launcher is removed.
  The earlier archive commit `4c4d3db` remains historical; the temporary viewing worktree is retired.
- [ADR 0051](adr/0051-peer-meeting-workspaces.md) records the accepted peer-workspace ownership
  boundary. [CONTEXT.md](../CONTEXT.md) captures domain terminology.
- Newly requested local-model titles (manual rename/regenerate) and a future listening-agent tab
  are captured in [Meeting intelligence design](design/meeting-intelligence.md). Lifecycle, context,
  proactive-action and sharing policies are still under interview; no provider implementation
  choice is implied by these notes.
- Prototype verification to date: JavaScript syntax and HTTP availability only. Production tests,
  visual validation, persistence, ASR integration and Agent functionality remain outstanding.
- Existing unrelated worktrees and production code were preserved. Documentation changes require
  no changelog feature claim.
- Speaker recognition updates the existing [#13](https://github.com/TONiiV/Kanal/issues/13);
  sentence audio replay is tracked in [#63](https://github.com/TONiiV/Kanal/issues/63). Confirmed
  goals and open scope are recorded in [Meeting evidence](design/meeting-evidence.md).

## 2026-09-04

### Native meeting audio, slice 2: operating-system sources

- Windows enumerates active render endpoints, keeps the multimedia default first, and captures
  the selected stable endpoint with WASAPI shared loopback. Microphone and loopback now share one
  float/PCM downmix and resampling path to the existing 16 kHz mono PCM16 contract.
- macOS 14.2+ uses a private global Core Audio process tap bound to the selected output, a private
  aggregate device, and an IOProc; teardown stops and destroys the IOProc, aggregate device, then
  tap. macOS 13–14.1 uses an audio-only ScreenCaptureKit stream anchored to the current display.
- A small C ABI wraps the Apple APIs in a source-built universal Swift dylib. The managed boundary
  owns bounded delivery, resampling, cancellation, actionable permission errors, and stale-output
  rejection.
- The existing device watcher now observes output topology/default changes as well as microphone
  changes. Headless tests inject the native boundary and never trigger a real permission prompt.
- No `CHANGELOG.md` bullet. Nothing in `src/Kanal.Host` consumes `ISystemAudioCaptureService` yet
  and the online profile still reports `capture.online.unavailable`, so an operator reading the
  changelog inside the application would be told about a capability they cannot reach. Slice 3
  carries the bullet.

### Three defects the slice-2 review found

- `emitMonoPcm16` guarded on `bytesPerSample == 2 || bytesPerSample == 4`, then only summed float32
  and int16 — while still counting the channel. A 32-bit integer tap format therefore produced a
  full-rate stream of digital silence with no error on any channel: the worst failure shape
  available, because it looks like a quiet room. Int32 is now scaled like the others, and the
  int16 branch is the `else` rather than a second condition that can fall through to nothing.
- The managed bridge bound its resampler to the first sample rate it ever saw
  (`resampler ??= new LinearResampler(sampleRate, …)`), while `ScreenCaptureKitSession` reassigns
  its format on every buffer. A rate change would have been resampled by the old ratio,
  undetectably. The rate is now tracked and the resampler rebuilt when it changes.
- `StopAsync` awaited the native stop completion with no bound. A session that never called back
  would have hung the enumerator's `finally` — that is, the operator's Stop, mid-meeting. Stop now
  gives up after five seconds and leaks the native session rather than freezing the host.

`SystemAudioCaptureFactory.TryCreate` no longer repeats the version cascade that `DescribeSupport`
already owns; it reads `Support.Backend` and keeps only the guards the platform analyzer needs.
The app-bundle target copied `$(TargetDir)*`, which matches files and not directories, so the
bundle it produced was missing `runtimes/` and could not have launched — the point of building it.

### Three managed defects a second review found

- A native session that never reports teardown is deliberately leaked rather than allowed to hang
  the operator's Stop. It keeps the function pointers it was handed, and a marshalled delegate's
  thunk dies with the delegate — so `GC.KeepAlive` in the `finally` rooted the callbacks only up to
  the moment the iterator became unreachable, after which the audio thread could call into freed
  memory. A leaked session now leaks its callbacks too. The test holds a `WeakReference` to them,
  forces a collection, and fails if either is gone.
- `WasapiPcmCapture` chose its conversion on `BitsPerSample` alone, so a device reporting 32-bit
  **integer** PCM was read as float32: noise around silence, which sounds like a room nobody is
  speaking in rather than a format the host declined. The encoding is now read as well as the width.
  This logic predates the refactor, but the refactor pointed the loopback path at it too.
- `PcmConvert` — the downmix and float conversion both capture paths now share — had no tests at
  all. It has value assertions now, including the clamp that keeps the loudest moment in the meeting
  from coming out with the opposite sign.

### One plist, written twice, would have shipped the wrong half

This slice started life with its own `src/Kanal.Host/Info.plist`, because a `dotnet build` artifact
has no bundle and therefore no way to ask macOS for system audio. The installer work
([#27](https://github.com/TONiiV/Kanal/pull/27)) landed first and brought a second declaration of
the same bundle — `installers/macos/Info.plist.template` — and the two disagreed on three things:
the bundle identifier, the minimum system version, and, fatally, whether
`NSAudioCaptureUsageDescription` existed at all.

Only the second copy is shipped. So the developer who tested the permission flow would have been
granted computer audio, and the operator running the notarised dmg would have been refused it with
no prompt and no error — the same silent-denial shape the microphone string exists to prevent,
reintroduced by having two files where the system reads one.

The duplicate is gone. `CreateMacAppBundle` now writes the development bundle from the installer's
template with the same `__VERSION__` substitution the release path uses, and stages the same
`lproj` strings, so the prompt a developer sees is the prompt the room sees. The identifier
disagreement resolves to the installer's `io.github.toniiv.kanal`: TCC keys its grants on the
bundle identifier, and changing it after the first signed build looks to macOS like a different
application. The minimum system version stays at 12.0 — .NET 10's own runtime is built to load
there, and `DescribeSupport` already degrades computer audio to an explained refusal below macOS
13, so raising the floor would lock out microphone-only operators for a capability they were never
offered.

### The control bar reads as two groups

- The toolbar is a `DockPanel` with a left cluster (transport, mode, languages) and a right cluster
  (microphone, export, settings) rather than one undifferentiated horizontal run. What the operator
  reaches for mid-meeting is now separated from what is set up once and left alone.
- The horizontal `ScrollViewer` is unchanged and still stretches the bar to the viewport, so the
  right cluster holds the edge at normal widths and the whole row scrolls when a long locale makes
  it too wide to fit. Nothing wraps and no control is dropped.
- The left cluster is declared first. Avalonia navigates the tree, not the laid-out position, so
  declaring the right cluster first put Export and Settings ahead of Start in Tab and screen-reader
  order while looking identical on screen.
- A 16 px margin holds the two clusters apart. Once the bar overflows, the `DockPanel` arranges at
  its extent and the clusters would otherwise meet at zero — at 1280 px, the documented minimum
  host width, the language flags sat flush against the input label with no space and no rule.
- Headless tests assert which cluster each control belongs to, that the clusters are declared in
  reading order, and the two measurable claims the arrangement rests on: the right cluster ends at
  the viewport edge while the bar fits, and the clusters keep their gap once it does not. Each
  width states which of the two halves it exercises, so a metric change cannot quietly push every
  case into one of them.
- The capture profile joins the left cluster beside the mode it qualifies; the computer-output
  selector joins the input selector on the right, and the JSON export sits beside the Markdown one.

### Language rows sit on one centre line

- Fluent pins a checkbox's tick box to the top of whatever height the control is given — as a local
  value inside its template, so no style can override it. The language rows set `MinHeight="42"` on
  the checkbox itself, which left the tick box five pixels above the flag and the name it belongs
  to. The offset was the same five pixels on every row, `(42−32)/2`; what varied was nothing, which
  is why it read as a systematic mistake rather than a glitch.
- The height now belongs to the row border and the checkbox keeps its natural height, centred
  inside it. Tick box, flag and name share one centre line. The band is `MinHeight="43"`, because
  Avalonia counts the hairline inside it: 42 px of content over a 1 px rule, the pitch the rows
  already had.
- The row's click target is the checkbox rather than the full band — the full width still toggles,
  the outer five pixels above and below no longer do. This is a choice, not a constraint: a style
  putting `Margin="0,5,0,0"` on the tick grid aligns the rows while keeping the full-height target.
  It was not taken because it depends on the internal shape of another library's template and would
  fail silently, and without a layout test in the suite nothing would say so.
- The fix holds while the row's content stays within the tick grid's fixed 32 px; the comment in
  the view names that dependency, since no test can.
- No test: this is layout, which `CLAUDE.md` keeps out of the suite. It was verified by measuring
  the rendered row geometry headlessly, before and after, on all twelve rows.

### Native meeting audio, slice 1: capture intent and informed Start

- Capture is now an explicit choice independent of the cloud/local speech pipeline: an in-room
  microphone profile and a discoverable online-meeting profile with separate microphone and
  computer-output selectors. Online Start remains visibly unavailable until the native adapters
  land, rather than opening a room that cannot hear the remote side.
- Every real room requires a fresh all-participant consent attestation. Online guidance says that
  remote participants cannot see Kanal and must be told verbally or in meeting chat; headphones
  and Do Not Disturb are stated alongside the whole-output capture choice.
- Live transcription has its own host and phone notice even with WAV recording disabled. Recording
  replaces it with stronger wording, pause changes both to held, and snapshots/cache preserve the
  state for late joins and reconnects. The two phone pages remain byte-identical.
- Markdown and JSON exports carry the capture profile and confirmation timestamp. In-room WAV
  recording retains its existing default; online WAV recording has a separate, off-by-default
  opt-in in Settings.

### Native online-meeting audio is the accepted path

- ADR 0050 replaces the proposed BlackHole/VB-Cable primary path with native microphone plus
  system-audio capture. Virtual drivers remain fallbacks; they do not solve the local-microphone
  half of an online call and leave machine-wide routing behind after the meeting.
- The work is split into three independently reviewed slices: capture profile and disclosure,
  Windows/macOS native system-audio adapters, then bounded synchronisation and mixing into the
  existing 16 kHz mono speech interface. Preserving local/remote channels is explicitly later.
- Windows uses WASAPI loopback. macOS 14.2+ uses a Core Audio process tap, while macOS 13 retains
  online capture through a ScreenCaptureKit compatibility adapter; older systems keep in-room
  microphone capture only.

### Open-source acknowledgements have their own window

- Settings now links to the open-source project index instead of rendering the entire index at the
  bottom of its already long form. The owner-modal window follows the changelog's dimensions,
  typography, rules, scrolling and guarded single-instance interaction, while retaining every
  project name, licence and source URL.
- The entry point is available in English, Chinese, German and Polish. Headless UI tests hold both
  sides of the change: every notice is visible in the dedicated window, and none remains embedded
  in Settings.

### A warm rounded app-icon tile

- Desktop, dock and browser icon derivatives now place the unchanged multicolour mark on a clean
  warm-beige rounded-square tile, with transparent outer corners and no border, shadow or lettering.
- The splash remains the standalone transparent mark, keeping the startup lockup visually light.
  Both treatments are generated deterministically from the same checked-in PNG source.

### One mark, generated for every surface

- The user-supplied 1536 × 1024 transparent PNG is now the single brand source. Its five incoming
  routes and three outgoing arrows retain the original gradients and edge treatment; no wordmark,
  font or generated replacement lettering is included. This is a deliberate, tightly scoped
  exception to the speaker-colour rule: the combination exists only inside the standalone mark.
- `design/kanal-icon.py` centres that PNG on a transparent square before deriving the splash mark,
  platform PNG, ICO, ICNS and two inlined web favicons. No SVG is generated or shipped, and the
  README displays the PNG directly.
- ICNS generation no longer depends on running `iconutil` on macOS. The script writes its modern
  PNG-backed chunks directly, which makes the full suite reproducible on every development and CI
  platform. A generator contract test checks the source dimensions, formats, absence of SVG,
  transparent canvas and byte-for-byte idempotence; CI rejects any generated-asset drift.

### A real startup surface

- Kanal now opens on a small, undecorated splash window while the main host view model and its
  device watcher are constructed. The main window is shown before the splash closes, so the
  desktop lifetime never sees a last-window gap; there is no artificial delay.
- The splash follows the reference's vertical hierarchy: application mark, lowercase `kanal`, a
  short rule and the README's canonical line: `One room. Every language.` The mark comes from the
  same packaged resource as the application window rather than a second embedded asset.
- A headless UI test holds the lowercase name and exact tagline and verifies that the packaged icon
  resolves.

### The meeting window has one control bar and four focused views

- Removed the duplicate `KANAL` wordmark from the window content and combined transport, mode,
  language, microphone, export and settings controls into one compact horizontal icon bar. The bar
  scrolls instead of wrapping, so German, Chinese and Polish labels never hide a meeting control.
- Split the 500-line main window into `IconBarView`, `MeetingRoomView`, `SidePanelView` and
  `StatusBarView`. Dialog ownership stays with the icon bar, column following and reordering stay
  with the meeting room, and `MainWindow` now owns only the shell, export picker and lifetime.
- Added a headless composition test that holds the four-region boundary and the absent in-content
  wordmark. Existing view-model tests continue to own room and column-order behaviour.

### Host, tools and tests target .NET 10

- Moved all eight projects from `net9.0` to `net10.0` and CI's `setup-dotnet` from `9.0.x` to
  `10.0.x`. No source change was needed: Avalonia 12.1.1, LLamaSharp 0.27.0, NAudio.Wasapi 2.3.0,
  CommunityToolkit.Mvvm, QRCoder and xunit.v3 all resolve unchanged, the solution builds with zero
  errors, and the 191 core + 108 UI tests pass. The 132 `xUnit1051` analyzer warnings are unchanged
  from the net9.0 baseline — the bump introduces no new diagnostics.
- `Directory.Build.props` keeps `RollForward=Major` for the same reason it was added, now stated
  against 10.0: a machine carrying only a newer runtime should still launch the host.
- Dropped the `DOTNET_ROLL_FORWARD=Major` workaround from `CLAUDE.md`: the SDK on the dev machines
  and the target framework now agree, so plain `dotnet test` works.
- `docs/PRD-v0.3.md` keeps its transcribed ".NET 9 + Avalonia" line — it is a dated transcription,
  not a living document — but now carries an inline note that the implementation moved to .NET 10,
  so the repo's authoritative requirements reference cannot be read as current on that point.

### VS Code debugging is configured in-repo

- Added `.vscode/` with F5 targets for the host (demo mode, and a live mode reading a gitignored
  `.env` for `GLADIA_API_KEY` / `KANAL_RELAY_*` / `KANAL_WEB_URL`), a prompted-argument launch for
  `tools/Kanal.Doctor`, and process attach; build/test tasks over `Kanal.slnx`; C# Dev Kit and
  Avalonia extension recommendations; and search/watch exclusions for `.worktrees/`, `bin/`, `obj/`.

## 2026-09-02

### The installer chain, aimed at a private alpha (`feat/installers`)

The 2026-08-01 packaging work was written for a public, tag-driven release. The first release is
not that: `docs/04-风控管理/上线执行方案.md` sends `0.1.0-alpha.1` to named testers over a private,
revocable link. Rebased onto main and amended for that, rather than rewritten.

- **Nothing installable leaves CI.** `gh release create` on a public repo is public even for a
  Pre-release — and so is an Actions artifact, which is the trap the first attempt at this fell
  into. Measured on this repository: the artifact list is readable with no login at all, and
  downloading one needs only a GitHub account, because public means everyone has read access.
  Swapping a Pre-release for an artifact changed the shape and not the exposure. So the release
  gear is `workflow_dispatch` with a version input, it proves the chain works, and it discards the
  package; the dmg testers get is built locally and distributed over a link GitHub never sees. That
  is also the only version of this where "pull the download" is a thing that can be done.
- **Signing is mandatory on that gear, not best-effort.** It used to fall back to an unsigned build
  when the secrets were absent. A release that quietly comes out unsigned is worse than one that
  fails: it looks shippable, and Gatekeeper refuses it on every Mac except the one that built it.
  Any unset secret now fails the job before the build starts. The PR gear stays unsigned, which is
  what lets fork PRs exercise the same path.
- **`runtimes/` is pruned to the target RID.** LLamaSharp ships a backend for every platform it
  supports and a RID-specific publish still carries all of them. The bundle drops from 207 MB to
  119 MB and the dmg from 88 MB to 53 MB; on macOS it also stops asking Apple to notarise `osx-x64`
  dylibs for an architecture the package does not target.
- **Staging wipes the bundle first.** Staging copies into `Kanal.app`, it never removed anything, so
  a file from an earlier build survived into the next dmg — which is how a bundle ends up carrying
  binaries the current run never signed. It does not reproduce on a fresh runner, only on the
  maintainer machine that packages twice, and it was found exactly that way: the first local dmg
  after the pruning change was still 88 MB, carrying August's `runtimes/` tree.
- **The microphone prompt speaks the operator's language.** `NSMicrophoneUsageDescription` is the
  one piece of Kanal's text macOS renders rather than the app, asked in a room whose premise is that
  nobody shares a language. zh-Hans, de and pl `InfoPlist.strings` are staged beside the icon.
- **The signing path was wrong, and the first run with a real certificate is what said so.** It
  signed the Mach-O files it could find and left the ~200 managed `.dll` assemblies beside them
  alone — but `codesign` treats all of `Contents/MacOS` as nested code, so sealing the bundle failed
  with `code object is not signed at all` naming a `.dll`. Everything in that directory is signed
  now, batched through `xargs` so 240 files do not each pay a timestamp round-trip, with the apphost
  excluded because signing the main executable alone makes codesign seal the bundle prematurely.
  `sign.sh` also asserts the Authority, timestamp and runtime flag afterwards: `codesign --verify`
  passes on an ad-hoc signature, which is exactly the one Gatekeeper refuses.
- 4 new test cases (12 total in `InstallerLayoutTests`, now under `Kanal.Core.UnitTests` after the
  test split): the three localised prompts, and staging clearing what an earlier build left behind.
- **The chain is no longer unrun.** A dispatched release build signed 250 nested binaries, got
  `Accepted` from the notary service for both the `.app` and the dmg, and stapled both. Verified on
  a second machine from the downloaded file: `stapler validate` passes, `spctl` reports
  `source=Notarized Developer ID`, the app inside the mounted dmg validates on its own, and the
  bundle carries no credential-shaped files. Local signing steps in the design note. What is still
  unrun is everything a human has to look at — first launch on a clean Mac, the microphone prompt,
  and whether the hardened runtime lets llama.cpp load a local model.
## 2026-08-05

### A comment now has to earn its place

- `CLAUDE.md` gains a comment policy under **Working practices**: the default is no comment, and one
  survives only by carrying what the code cannot — a trap that would be "fixed" back if unrecorded,
  an external constraint or licence attribution, or a counter-intuitive decision whose rejected
  alternative looks better at a glance. XML doc that restates a signature, narration of the lines
  below it, atmospheric description, divider banners, and commented-out code go.
- Rationale that needs a paragraph now has a stated home: this log and the PRD, where design history
  is already kept and maintained, rather than a source file nobody re-reads on the next edit.
- No project sets `GenerateDocumentationFile` or `DocumentationFile`, and none escalates warnings to
  errors, so removing XML doc cannot break the build; no test asserts on comment text or doc
  presence. `RelaySecurityTests` scans `src/**/*.cs`, but only for the absence of credential
  strings.
- Documentation only. The codebase sweep the rule will be judged against is a separate PR; no
  comment was deleted here.

---

## 2026-08-04

### What Kanal is built on, named on screen (issue #35, 3 of 3)

An index at the bottom of Settings: project, licence, and where to read it. The people running this
in a meeting are the ones handing the binary around, so it belongs in the application rather than
only in a repository.

- Each notice carries the NuGet ids it covers, so the list can be read against the project files by
  hand. References excluded from the shipped build are left out — they are not distributed, so they
  carry no obligation. **Nothing enforces this**: a coverage test was written and then dropped on
  the owner's call, so adding a dependency means adding its entry in the same PR, and the list goes
  stale silently if that is forgotten.
- What no package scan can see is listed by hand and marked as such: code that arrives inside
  another package (Skia, HarfBuzz, ANGLE, llama.cpp) and OpenCC's conversion table, which is
  compiled into `Kanal.Core`. ANGLE ships in every Windows build and its licence is explicit that a
  binary redistribution reproduces the notice.
- One entry was removed rather than guessed at: a debugging aid whose package carries no licence
  file, no `<license>` and no `<licenseUrl>` — only a commercial copyright. Naming a licence that
  cannot be substantiated, on a screen headed "open source", is worse than omitting the entry. It
  is excluded from Release builds anyway.

Open, and a call for the repository owner rather than a defect: this is an index, and MIT and BSD-3
ask for the notice *text* to travel with the binary while Apache-2.0 asks for a copy of the licence.
Discharging that means shipping a `THIRD-PARTY-NOTICES.md` of a few hundred lines and somewhere to
read it. Until that is decided the wording here, in the README and in the code describes an index
and claims nothing more.

### A changelog you can read in the room (issue #35, 2 of 3)

The question "did something change since last week?" is asked in the room, by the person who
noticed — and the laptop running a meeting is not the machine anybody browses a repository on.

- `CHANGELOG.md` is embedded in the executable and parsed for a dialog behind Settings → Version.
  The file stays plain Markdown, readable on GitHub and in a diff, rather than becoming a data
  format only this parser understands: `## <version> — <date>` headings with ordinary bullets.
  Wrapped lines fold into their bullet, sub-bullets lose their markers, and inline code and
  emphasis are stripped — a dialog is a TextBlock, not a renderer, and the first cut put
  half-sentences and stray backticks on screen.
- `<Version>` in the host project is what the About section shows, and a test holds it against the
  newest changelog heading, so releasing is "write the entry, bump the version" and cannot be
  half-done. Dates are ISO and invariant: against the ambient culture a Thai or Umm al-Qura locale
  printed a year matching nothing in the repository.
- The changelog is a host surface like any other, so the unbranded rule reaches it: a test fails if
  a release entry names a vendor.
- **A version is not a release.** Nothing has shipped yet, so the file carries one heading —
  `1.0.1`, everything Kanal does on the day it ships — rather than a history reconstructed from
  commits that no operator ever received. The heading stays undated until the release is cut, and
  the dialog says so in the operator's language instead of leaving the line blank. From here each
  PR that adds a feature, fixes a bug or makes something measurably better appends its own bullet;
  refactors, tests and docs append nothing. The convention is in `CLAUDE.md` next to the progress
  log, and only the newest heading is allowed to be undated.

Left for the repository owner to decide: the entries are English on every language setting.
Translating release notes into four languages is a standing cost on every release, not a bug fix.

### The host keeps a record of itself (issue #35, 1 of 3)

A meeting cannot be replayed. Whatever went wrong happened once, in a room, with the other side of
the table waiting — and until now the only trace was a status line that the next status line
overwrote.

- **A log facade in the core, NLog in the host.** `Kanal.Core.Diagnostics` defines four levels, an
  `ILogSink` and a static `Log` — the same rule as the provider abstractions: the core states the
  capability, the host names the vendor. Nothing is written until a host installs a sink, so tests,
  `Kanal.Doctor` and any future embedder stay silent by default, and a sink that throws never
  reaches the caller. `LogSetup` builds the configuration in code rather than from `NLog.config`:
  the level has to change without a restart, and a config file beside the executable is one more
  thing that can go missing from a published build.
- **One file a day, rolled over at a size the operator sets.** `kanal-<date>.log` under the
  application-data directory keeps a stable name all day, so "send me today's log" names one file;
  rollovers are numbered beside it. Age is the retention policy (14 days) and a count derived from
  the file size is a runaway backstop only, bounding the folder at roughly 2 GB without standing in
  for the days — a fixed count silently undercut the promise, and no count at all let one loud day
  write 65 MB with nothing yet old enough to delete.
- **Changing the level mid-meeting keeps what is already written.** Handing NLog a fresh
  `FileTarget` over the open file made the new one open at a stale offset and overwrite a
  contiguous block of what had been flushed; the target is updated in place instead.
- **What actually gets logged.** Startup with version and OS, unhandled and unobserved exceptions,
  rooms opening and closing with their mode and languages, a session that ends on its own, a
  refused Start with the reason, a model that will not load, a relay that cannot be set up, relay
  publishes that fail, capture that stops under a live room, a recording that cannot be opened, an
  export that cannot be written, and a settings file that could not be read. Debug adds capture
  running, a frame count and snapshot publishes — counts, never content.
- **Nothing said in the room reaches the file.** Every line is capped, message and exception alike:
  a gateway behind a captive portal was writing its whole 20 KB error page per failure, retried
  every 15 seconds. And the transcription wire no longer falls back to putting a whole error
  *frame* into the error message — that frame quotes the request that caused it, which is an
  utterance.
- **One click to the folder**, because the person who has to send a log is on a call and will not
  be typing an `%APPDATA%` path into a file manager. `SystemFolders.Open` is the one line of
  platform branching, injected so a headless test never launches Explorer. If the folder cannot be
  written at all the panel says so — NLog defers file creation and swallows that failure, so the
  alternative was an empty directory under a promise of one file a day.
- **A hand-edited settings file no longer costs the operator their API key.** The level reads
  leniently, and anything else unreadable is copied to `settings.json.unreadable` before the
  defaults replace it — logged, which is why the sink is installed before settings are read.

Two of three: the changelog viewer and the open-source list follow on their own branches, since
they are independent of this one beyond sharing a dialog.

### A reconnecting phone gets the room state at once, not at the next heartbeat

- The room Durable Object now keeps the most recent `room.snapshot` envelope **and every frame
  published after it**, and sends that sequence to a reader immediately after `gateway.session`. A
  phone that locks, roams, or joins late used to render its `localStorage` copy and then wait up to
  15 s for the host's next snapshot heartbeat before the live meeting appeared; that gap is now ~0.
  Issue #40, item 1.
- The tail is what makes the replay safe. The phone's `applySnapshot()` clears its speakers,
  aliases, and utterances before repopulating, and every incremental frame is cached as it
  arrives — so a phone reconnecting between heartbeats holds *newer* state than the snapshot, and a
  snapshot replayed on its own would visibly delete up to 15 s of transcript mid-meeting. Replaying
  snapshot → tail in the original order gives a reconnecting reader exactly the sequence a reader
  connected the whole time saw.
- The buffer is bounded: 256 frames and 1 MiB, four times the per-frame `MAX_PAYLOAD_BYTES`. On
  overflow it is dropped **whole, snapshot and tail together**, never truncated — a snapshot
  without its tail is precisely the rollback above, whereas an empty buffer only degrades to no
  replay at all, which is what the phone did before. The next `room.snapshot` starts a fresh buffer.
- Headroom under those caps is ~3–7×, not the order of magnitude first claimed here. Every relay
  message is one publish (`MeetingSession.PublishSafeAsync`), partials included and nothing
  coalesced, so 15 s of continuous speech is roughly 35–80 frames at a streaming ASR's usual 2–5
  partials/s, plus one `translation.upsert` per final — one per final, not per language, since
  `TranslateAsync` sends every target in a single message. The frame cap binds before the byte cap:
  256 partial envelopes at 0.4–1 KB is about a quarter of 1 MiB. Overflow is a degrade rather than
  a failure, so 256 stands for now, but raising it is nearly free in memory and worth doing once
  the mobile page serialises `onmessage` — until then a larger cap only enlarges a burst the client
  cannot yet apply in arrival order.
- `room.closed` and `room.moved` are appended to the buffer and make the room terminal: no ordinary
  frame is buffered afterwards. The first cut of this change dropped the buffer on both, and
  had the rationale exactly inverted — dropping is what produced the outcome it was trying to
  avoid. The host publishes a final snapshot, then the announcement, then stops
  (`MainViewModel.StopAsync`), so a phone locked when the meeting ended reconnected, got only
  `gateway.session`, and rendered its own `localStorage`: truncated to `CACHE_LIMIT` = 50
  utterances and flagged `closed:false`, which makes `lifecycleStatus()` return `""` and hides the
  status bar entirely. A finished, truncated meeting presented as live, with the host stopped and
  nothing ever arriving to correct it — and the room was holding the two frames that would have
  fixed it. Replaying snapshot → tail → announcement now puts the phone in "ended" via
  `applyClosed()`, or follows the relocation via `moveToRoom()`, which re-subscribes to the new
  room and receives a fresh snapshot there.
- A later announcement supersedes an earlier one instead of stacking on it, because a closed room
  can legitimately receive one more. `MainViewModel` keeps `_relay` alive past `StopAsync` — the
  field's own comment says "Outlives its session: the next Start uses it to redirect phones to the
  new room" — so a restart publishes `room.moved` on the room it already closed. Gating that frame
  out would leave a phone locked across a stop-then-restart sitting on "ended" permanently while
  every phone that stayed awake followed the move. The buffer still holds at most one terminal
  frame per dead room: `_relay` is disposed immediately after the move is published.
- A terminal announcement is the one frame exempt from the overflow rule: if it does not fit, the
  snapshot and tail are dropped and it stands alone. Safe where a lone snapshot is not, because
  neither client handler rebuilds the transcript from the announcement's own contents —
  `applyClosed()` sets a flag and leaves the records untouched, `moveToRoom()` clears deliberately
  and resubscribes. A lone announcement can only add the true fact that the room ended or moved.
- Nothing on the wire changed for either client. The replayed frames are ordinary `{type:"relay"}`
  frames carrying the exact bytes the host published, so the phone verifies and applies them
  through the path it already uses, and the desktop is not involved at all.
- To recognise a snapshot the gateway base64url-decodes the envelope's `data` and reads the `type`
  discriminator. Envelopes are signed, not encrypted — this reveals nothing the gateway was not
  already forwarding — and the gateway does not have to trust what it reads, because the phone
  verifies the host's P-256 signature on every frame regardless. A mislabelled envelope costs one
  discarded frame; it cannot inject content.
- The buffer lives in the object's memory rather than in Durable Object storage. A hibernated
  object can be evicted and lose it, but the host republishes a snapshot every 15 s and each
  publish wakes the object, so it refills within one heartbeat and the worst case is exactly the
  behaviour being replaced. Storage would instead add a write to the fan-out path of every frame
  for the whole meeting.
- The replay loop is wrapped like the fan-out loop it mirrors. A `send()` that throws mid-replay
  would otherwise escape `fetch()` and turn the 101 into a 500 — the reader would fail to connect
  at all rather than merely miss its replay.
- Known residual: the buffer is in memory, so an eviction between `room.closed` and a phone's
  reconnect still leaves that phone on a stale cache with no correction coming. Persisting the
  terminal frame would close that gap, and an earlier draft of this entry gave the wrong reason for
  not doing it — it claimed reading the frame back would reintroduce the `await` between accepting
  the socket and replaying. It would not: the Durable Object idiom is to hydrate in the constructor
  under `ctx.blockConcurrencyWhile()`, which completes before any `fetch()` or RPC is delivered, so
  that window stays await-free. Nor does the write-on-the-fan-out-path objection apply — a terminal
  frame is one `storage.put` per room, at close, not one per frame. The real reason is scope: the
  in-memory buffer is the right shape for the live path, and persistence is a separate concern that
  deserves its own design and tests rather than being appended to this one.
- `scheduleExpiry()` now runs *before* `acceptWebSocket()`. It was the only `await` between
  accepting the socket — which puts it in `getWebSockets()` immediately — and finishing the
  session and replay sends, so a concurrent `publish()` resuming across that yield could reach the
  new reader ahead of `gateway.session`. Nothing in `scheduleExpiry()` needs the socket, and with
  it moved there is no yield point left in that window.
- Gateway suite: 25 → 39 vitest cases.

### Activation codes expire, and the one anonymous route is bounded

Two hardening changes to the gateway's device-authorization flow (issue #40, item 2). Neither
touches the `create`/`publish`/`stream` wire protocol.

- **Codes are valid for 24 hours.** An unused code used to live in the registry forever, so one
  that leaked through shell history, a pasted message or a note stayed redeemable months later —
  and the operator had no way to know. `redeemCode` now refuses a code whose `created_at` is
  older than 24 h. Enforcement is at redeem time and reads the `created_at` the `codes` table
  already stored, so the **deployed registry needs no migration**: the Durable Object constructor
  runs `CREATE TABLE IF NOT EXISTS`, which would silently not add a column to the table that
  already exists on `kanal-relay.toniiv.workers.dev`. An expired code returns the same
  `401 Invalid activation code` an unknown code does — a distinct status would tell someone
  holding a leaked code that it was once real.
- **`?action=activate` is rate limited**, 10 attempts per 10 minutes per `CF-Connecting-IP`,
  answered with `429` over the budget. It is the only route an anonymous caller may reach and
  therefore the only one on which an anonymous caller can make the registry Durable Object do
  work; the limit bounds that, and bounds how fast a stolen-but-unspent code can be paired with
  guesses. The counter lives in a new `activation_attempts` table inside the existing
  `DeviceRegistry` — a new table is created by the existing `IF NOT EXISTS` block, unlike a new
  column. It is durable rather than in-memory because a caller pacing requests slowly enough for
  the object to be evicted would otherwise reset the counter for free. Rows expire with their
  window. Chosen over the Workers `ratelimit` binding because the binding's local simulation is
  process-memory-scoped and its periods are fixed at 10 or 60 s, i.e. not something the suite
  could assert on honestly.
- **The bucket key is the /64, not the address.** An IPv4 caller is counted per address, but the
  smallest prefix an ordinary IPv6 subscriber is handed is a /64, so keying IPv6 on the exact
  address would give one caller 2^64 budgets and leave the limit inert against every IPv6 source.
  `clientKey` normalises IPv6 to its first four hextets, accepting the forms Cloudflare can emit:
  fully expanded, `::`-compressed, leading-zero, and zone-suffixed. The three prefixes that carry
  an IPv4 client in their low bits are the exception and bucket on that IPv4 — mapped
  (`::ffff:a.b.c.d`), compatible (`::a.b.c.d`, deprecated) and translated (`::ffff:0:a.b.c.d`,
  RFC 2765) all sit in the same all-zero /64, so prefix-bucketing them would push every such
  caller — unrelated IPv4 clients, plus `::` and `::1` — into one shared budget. It also makes
  every spelling of one IPv4 caller a single bucket. `64:ff9b::/96` (NAT64) and Teredo
  `2001:0::/32` collapse the same way and are recorded in the source as known and accepted:
  neither is realistically emittable as a *source* address at the Cloudflare edge.
- **The window sweep is indexed.** `activation_attempts` gained
  `CREATE INDEX IF NOT EXISTS activation_attempts_window ON activation_attempts (window_start)`,
  provisioned on the deployed registry for the same reason the table itself is. Without it the
  sweep is a `SCAN`: measured inside a real Durable Object, one attempt read 1 000 / 10 000 /
  50 000 rows against a table of that size and usually deleted nothing. That is the wrong shape
  entirely, because the table's size belongs to the attacker — a caller rotating source /64s (a
  routed /48 hands out 65 536) never trips the limit and inserts a fresh row per request, so cost
  per request would grow linearly with a table he is filling and total work would be quadratic,
  on a store that bills per row read. Indexed, the same sweep reads **1** row and the plan becomes
  `SEARCH ... USING INDEX activation_attempts_window (window_start<?)`. Precisely: it reads one
  row per row it *retires*, so the cost is amortised-constant rather than constant — each row is
  read and deleted exactly once in its life, total work linear in rows created instead of
  quadratic, with a burst worst case where one attempt pays off a whole expired window. What
  matters is that it is not proportional to a table the caller keeps growing. Chosen over scoping
  the `DELETE` to `client = ?` and sweeping the rest from an alarm: smaller, and no new machinery.
- **What this does not close.** Neither change reduces the raw request count against the Workers
  free-plan budget — an in-Worker limit still costs a Worker request to answer. Only an edge WAF
  rate-limiting rule rejects before the Worker runs; the free plan allows one such rule and it
  remains available as a dashboard-side complement, not a substitute. And an attacker who does
  obtain a fresh code within its 24 h window still gets a device credential — what that buys is
  the ability to create *their own* rooms, never to read anyone else's, because reader tickets
  are room-scoped and every envelope is verified against the host's P-256 key on the phone. That
  is the per-device design working as intended, and revocation (`?action=admin.revoke`) is the
  answer to it.
- **The limiter costs the registry one extra write on every attempt.** Before this change, an
  attempt with an invalid code cost essentially a read: the single-use `UPDATE ... WHERE` matched
  no rows and wrote nothing. Now every attempt performs a guaranteed row write — the window row
  inserted or incremented — *before* the limiter can engage. With the index above that cost does
  not grow with a table the caller controls, which is what makes it an acceptable trade rather
  than a regression. Against one address hammering the route the limiter
  wins decisively after the first N attempts; against a caller rotating across many addresses it
  never trips and each request costs one constant extra write more than it used to. That is the
  price of a *durable* counter and it is written down rather than discovered later: an in-memory
  counter would cost nothing extra and be reset for free by an eviction. Deliberately *not*
  mitigated with an in-memory pre-check, which would re-introduce exactly the eviction hole the
  durable counter closes. The bucket key is also capped at 64 characters before parsing — an
  unparseable address is used verbatim as a durable primary key, and Cloudflare overwriting
  `CF-Connecting-IP` is an assumption the code should not depend on silently.
- 16 new vitest cases (suite 25 → 41): an expired code that enrols nothing and cannot be revived
  by retrying, a code just inside the window that still burns on first use, a caller cut off at
  the budget without spending a neighbour's, the budget returning once the window passes, one
  budget shared across three spellings of a single /64 while a neighbouring /64 keeps its own,
  plain / mapped / compatible / translated IPv4 callers each keeping their own budget while every
  spelling of *one* IPv4 caller shares a single one, a bucket key that stays capped however long
  the header is, and room creation, publishing and streaming proven untouched by the limit.
  `Date.now()` advances in real time inside workerd, so the TTL and window cases age the specific
  row through `runInDurableObject` rather than sleeping. The suite imports
  `ACTIVATION_CODE_TTL_MS`, `ACTIVATE_WINDOW_MS` and `ACTIVATE_MAX_ATTEMPTS` from the Worker
  instead of restating them — a constant kept in step by a comment drifts.
- The sweep's cost has its own regression guard. Rather than restate the sweep's SQL in the test
  (which would drift from the query it is meant to pin) or assert on an `EXPLAIN QUERY PLAN`
  string (which pins the plan's wording, not the cost), the case wraps the registry instance's
  own `SqlStorage` handle and sums `rowsRead` across every cursor one `allowActivationAttempt`
  opens. It then asserts that serving an attempt against 5 000 open windows reads no more than a
  handful of rows, and no more than serving one against 200 — a flatness assertion that fails
  loudly at 5 000 if the index is ever dropped, whatever the statements look like by then. The
  guard also checks its own premises before trusting that comparison: that the seed really left
  5 000 rows behind (a collapsed seed would let the flat assertion pass over an empty table —
  demonstrated, not hypothesised) and that all three statements still ran through the wrapped
  handle (a refactor onto `ctx.storage.sql` would otherwise measure nothing and stay green).

### Kanal traffic is behind an authenticated gateway

- Removed all Supabase project URLs and client API keys from the desktop source, compiled defaults,
  GitHub Pages, and invitation format. The operator now provisions `KANAL_RELAY_URL` and the secret
  `KANAL_RELAY_HOST_TOKEN` at runtime; the public URL identifies the gateway but grants no project
  access. Relay stays disabled rather than silently falling back to a shared public credential when
  either setting is absent.
- Added the `kanal-relay` gateway as a **Cloudflare Worker with Durable Objects** (`gateway/`).
  An authorised desktop can create a room and receives two signed, 12-hour HMAC capabilities: a
  publish-only host ticket and a receive-only reader ticket. Fan-out happens inside one Durable
  Object per room over hibernated WebSockets; reader sockets cannot send relay messages. The
  first draft of this PR was a Supabase Edge Function, rejected on a measured platform limit:
  Edge Functions cap wall clock at 150 s on the free plan (400 s paid), which would have forced
  every phone to reconnect every 2.5 minutes of a 90-minute meeting, and `EdgeRuntime.waitUntil`
  does not lift that cap. Vercel was rejected because its functions cannot hold WebSockets at
  all. Hibernated Durable Object sockets have no wall-clock limit and are on the Workers Free
  plan — and once a Durable Object does the fan-out, Supabase Realtime became a redundant hop,
  so no Supabase (or any backing-store) credential exists anywhere in the system any more.
- Replaced the single shared host bootstrap token with **per-device credentials**: the operator
  mints a one-time activation code (`?action=admin.code`), the desktop trades it for its own
  token (`?action=activate`), and a lost laptop is revoked alone (`?action=admin.revoke`)
  without rotating anyone else. The registry is a SQLite Durable Object storing only SHA-256
  hashes of codes and tokens. The wire protocol toward the desktop and the phone is unchanged.
- The gateway has its own test suite: 25 vitest cases running in real workerd via
  `@cloudflare/vitest-pool-workers` (`gateway/npm test`, wired into CI) covering the device
  lifecycle, role separation, envelope filtering, size limits, per-room isolation, subprotocol
  negotiation, ping/pong, receive-only enforcement, and the browser origin policy.
- Known reachability caveat, recorded in the README: `*.workers.dev` is blocked in mainland
  China, and a participant roaming through a Chinese carrier tunnels through the Chinese
  network even abroad — for that participant the Worker must sit on a custom domain.
- Replaced direct Realtime access in `GatewayRelayPublisher` and both copies of the static mobile
  page. The QR fragment now carries the gateway endpoint, reader ticket, 128-bit room capability,
  and ephemeral P-256 verification key. GitHub Pages opens the ticketed WebSocket, checks that the
  gateway's room/key claims match the invitation, then verifies every signed payload before
  touching UI state.
- Room rotation now includes the next reader ticket inside a message signed by the old room key, so
  connected phones can follow a restart without receiving a reusable host credential. The bearer
  invitation remains readable by anyone who obtains it until expiry; tickets are stateless and are
  not individually revocable before their 12-hour expiry.
- Added regression coverage for repository/build credential absence, gateway role separation,
  invitation shape, signature verification and tampering, room rotation, and byte-for-byte
  parity of the two static mobile pages.
- Fixed the first integration regression: relay configuration was optional in the UI but a missing
  gateway was treated as a fatal Start error. Relay setup now fails closed to a signed null
  transport, keeps the meeting running without a QR code, and shows a localized degraded-mode
  warning. No public Supabase fallback was reintroduced.

### Unit-test projects now follow the Core/UI boundary

- Replaced the former mixed test assembly with `tests/Kanal.Core.UnitTests` for core,
  audio, provider, serialization, orchestration, and non-visual service tests, plus
  `tests/Kanal.UI.UnitTests` for deterministic view-model and host application-state behavior.
- The UI suite no longer treats Avalonia rendering as a unit-test contract. Tests for palette
  values, control geometry, visual-tree content, icon resources, automation labels, and synthetic
  pointer/keyboard input were removed; mixed tests now drive commands and observable view-model
  state directly.
- Solution membership, provider friend-assembly declarations, CI commands, and contributor docs
  now name the two projects explicitly so either boundary can be built and tested independently.

---

### README is now the open-source project entry point

The root README was a compact architecture inventory followed by milestone checklists, relay
deployment notes, and a live risk log. That made it useful to the project owner but left a new user
to reconstruct what Kanal is, which modes work, what crosses the network, and how to try it.

- Reframed it around the user problem, working features, a keyless demo, live-room setup, and the
  desktop/mobile experience. Detailed milestones, measurements, and decision history remain here
  and in the PRD instead of being duplicated on the project landing page.
- Made the two privacy boundaries explicit: a mode describes where speech processing runs, while
  captions and room state still use the Supabase relay in every production mode. The README also
  documents the default local WAV recording, plain-JSON key storage, and self-hosting overrides.
- Derived the availability table, configuration names, settings locations, project map, supported
  capture platforms, and contribution invariants from the current code and CI configuration. The
  quick-start and `Kanal.Doctor` examples now use the executable command shape actually accepted by
  the projects.
- Added a concise limitations/roadmap section linking back to this log: local ASR and standalone
  cloud MT remain missing, Linux has no live-capture backend, and real Chinese↔Polish terminology
  validation remains the go/no-go gate.

---

## 2026-08-03

### Every `{l:T}` string now follows the language switch, and the tables live in JSON

- **Bug — `{l:T}` bindings never refreshed on a language change.** `Localizer` raised
  `PropertyChanged("Item[]")`, which is **WPF's** indexer notification name; Avalonia's reflection
  binding listens for `CommonPropertyNames.IndexerName` — `"Item"` — and never matched it. Every
  string set straight from XAML (Start, MODE, section headings, window titles) stayed frozen in
  the language its window opened in, while every view-model INPC property switched correctly,
  which left one screen speaking two languages. One-line fix: raise `"Item"`, now the
  `Localizer.IndexerName` constant, shared by the two view models that were string-matching
  `"Item[]"` on their own. Guarded by a headless test that opens `MainWindow`, flips
  `Localizer.Instance.Current`, and asserts the rendered `TextBlock` re-reads. The three
  localisation tests that switch the language off the UI thread became `[AvaloniaFact]`s — with
  the fix in place a switch genuinely reaches live bindings, so it must happen on the thread the
  bindings live on, exactly as in production.
- **Last hard-coded operator string.** The export status ("Exported to …") was composed inline in
  `MainViewModel`; it now uses the `status.exported` / `status.exported.audio` keys that already
  existed in all four languages. An audit of every remaining literal in `src/Kanal.Host` found
  nothing else user-visible outside the tables.
- **Tables migrated to `Localization/i18n/{en,zh,de,pl}.json`** — flat JSON, one file per
  language, embedded resources loaded once by `Strings` through `System.Text.Json` (no new
  package). `Localizer`'s API — indexer, `Format`, fallback to English then to the key — is
  unchanged, and all existing guards (identical key sets, placeholder parity, nothing left in
  English, no vendor names) keep running against the loaded tables.
- **Two new guards.** A repo-scanning test forbids literal user-visible text in `.axaml`
  (`Text=`, `Content=`, `ToolTip.Tip=`, `Title=`, …) outside a small whitelist of glyphs and the
  product name, so a hard-coded string can no longer slip past the language switch unnoticed; and
  `HelpNeverOverstatesPrivacy` gained a four-language twin — no translation of the mode help may
  promise "不联网", "nichts wird gesendet" or "bez sieci" any more than English may promise
  "no network".

### Input device hot-plug

The device dropdowns (main window and Settings) enumerated once at construction, so a USB
microphone plugged in after launch — the normal order of events when the mic lives in the
meeting-room drawer — never appeared without reopening the window.

- **`IAudioDeviceWatcher`** (Kanal.Audio): raises a payload-free `DevicesChanged` when the input
  set may have changed; the one correct reaction is to re-enumerate, and a device list on the
  event would invite acting on a stale one. `AudioCaptureFactory.TryCreateDeviceWatcher()` picks
  the platform implementation, and returns null rather than throwing when registration fails —
  a dropdown that misses a hot-plug is degraded, a start-up that dies over it is broken.
- **macOS**: `CoreAudioDeviceWatcher`, an `AudioObjectAddPropertyListener` on
  `kAudioObjectSystemObject` for `kAudioHardwarePropertyDevices` ('dev#') and
  `kAudioHardwarePropertyDefaultInputDevice` ('dIn ') — the default matters because
  `CoreAudioCapture` floats it to the top of the list. Removed symmetrically on dispose.
- **Windows**: `WasapiDeviceWatcher` via NAudio's `IMMNotificationClient` — no degradation
  needed, NAudio.Wasapi 2.3.0 already ships the interface. Add/remove/state/default-changed all
  refresh (a USB unplug often surfaces as a state change, not `OnDeviceRemoved`);
  `OnPropertyValueChanged` deliberately does not — it fires per property on every volume move.
- **View models**: both `MainViewModel` and `SettingsViewModel` re-enumerate on the event,
  marshalled through `Dispatcher.UIThread.Post` (callbacks arrive on CoreAudio/COM threads).
  The selection survives a refresh by its stable device id — enumeration builds fresh instances
  every time — and an unplugged selection falls back to the list head, which the backends order
  default-first. A capture already running keeps the device it opened: the dropdown updates, the
  meeting does not switch microphones mid-sentence. Listeners are released with the window that
  shows the list (`MainWindow.OnClosed` → `MainViewModel.Dispose`, `SettingsWindow.OnClosed` →
  `CancelDownloads`), since a native listener firing into a dead dialog would live forever.
- **Tests** (`DeviceHotplugTests`): the refresh/keep/fall-back logic runs against a hand-fired
  fake watcher over a mutable fake device list. The native wrappers are deliberately thin; the
  headless suite proves only that real registration and removal survive
  (`TheRealWatcherRegistersAndUnregistersCleanly` — a wrong P/Invoke signature dies there, not
  in a meeting). Firing them is a manual test: plug and unplug a USB microphone while the main
  window and Settings are open, on each platform.

### Chinese comes out Simplified, wherever it was produced

**Finding.** Chinese transcripts (and translations into Chinese) reached the room in Traditional
characters, but the primary Chinese participant is a mainland supplier who reads Simplified.
Gladia offers no knob for this: both `TranscriptionLanguageCodeEnum` and
`TranslationLanguageCodeEnum` know a single `zh` — no `zh-Hans`/`zh-Hant`, nothing in
`language_config` or `translation_config` selects a script. So the fix cannot live in the request
body; it has to live on the host.

**Fix.** `SimplifiedChinese` (`Kanal.Core/Text`): Traditional→Simplified normalization applied by
`MeetingSession` — the host is the single authority, so text is normalized once, before it enters
`RoomState` or the relay, and clients never convert. It covers all three ways Chinese text is
produced: transcript partials/finals with `SrcLang: zh`, translations arriving inside Gladia
transcript events, and `IMtProvider` results. The local-MT prompt now also asks for "Simplified
Chinese" outright — steering word choice at the source (信息 not 資訊), which character mapping
cannot fix after the fact.

**Trade-offs.** No dependency: OpenCC's `TSCharacters.txt` (Apache-2.0, ~5 000 single-character
mappings) is embedded as a resource instead of pulling in an OpenCC binding (OpenCCSharp is
prerelease and its trie/data packages are more moving parts than this needs). Conversion is
character-level and pure dictionary lookups; text below the CJK range skips the lookup entirely and
unchanged strings return the same instance, so the Latin/Polish path and the already-Simplified
common case allocate nothing — safe at partial frequency. **Limitation:** one-to-many characters
(乾/幹/干, 髮/发…) take OpenCC's first, most common mapping, and there is no phrase-level
disambiguation — acceptable here because the input is overwhelmingly machine-emitted Traditional
forms of Simplified-intended speech, not literary text.

### UI polish (fix/ui-polish)

Four small host-UI fixes from screenshot review, one PR:

- **Transport buttons share one width.** Start/Pause/Stop sized independently, and the Pause
  label carried a `Width="50"` hack that fit English only. The three buttons now sit in a
  `SharedSizeGroup` (scope on the transport StackPanel), so the widest label in the current
  chrome language sizes all three — "Zakończ" and "Weiter" included. This was originally guarded
  by a headless geometry assertion, removed when unit tests were split by the Core/UI boundary.
- **Masthead no longer repeats the pipeline status.** The `Transcription: … | Translation: …`
  pair duplicated what the mode selector already says, so the block is gone; the old
  corresponding rendering checks went with it. The `TranscriptionStatus` / `TranslationStatus`
  view-model properties stay — their label logic is still covered by
  `TranslationStatusTests` and mode-switch tests, and a future surface (status line, tooltip)
  is the likely place they resurface.
- **Settings scrollbar takes layout space.** The overlay scrollbar sat on top of the rightmost
  controls and section rules; `AllowAutoHide="False"` puts it in the layout, plus a 14 px right
  margin on the content so the ragged right edge clears the bar.
- **Model-row Delete matches its neighbours.** It was the only `ghost` (borderless) button in a
  row of outlined ones (Download / Cancel); it now wears the default outlined face. The last
  two are style-only changes verified by the existing suite.

---

## 2026-08-01

### Installers

The host now ships as a double-clickable install on both platforms, driven by
`installers/Kanal.Installers.csproj`. Design and rationale in
[`docs/design/installers.md`](design/installers.md).

**No Homebrew.** A cask is not an alternative to a dmg but a layer on top of one, and its only real
advantage — stripping quarantine so an unsigned app opens — is worth nothing once the app is
notarised. The audience is a meeting operator, not a developer, and homebrew-core does not take
internal tools, so it would mean a private tap and a hand-updated `sha256` per release. Revisit only
if Developer ID turns out to be unavailable.

**One machine cannot build both artefacts.** `codesign`/`notarytool` are macOS-only and WiX is
Windows-only, so the csproj packages for whichever OS it runs on and `release.yml` fans out over a
two-entry matrix. Signing is a switch (`-p:SignBuild=true`), never a branch: an unsigned build must
always succeed, or fork PRs — which cannot read secrets — could not exercise the chain at all.

Three things that only fail once the app is a real bundle, and so are covered by
`InstallerLayoutTests` rather than left to a rehearsal:

- `NSMicrophoneUsageDescription` missing → macOS denies the microphone with no prompt and no error,
  and the host captures silence. `dotnet run` inherits the terminal's permission, so it never shows.
- `com.apple.security.cs.allow-jit` missing → the .NET JIT cannot map executable pages under the
  hardened runtime (which notarisation requires) and the app dies at startup.
- `CFBundleExecutable` not matching the apphost filename → the bundle does not launch at all.

The bundle and the dmg are **both** notarised and stapled. Stapling only the dmg leaves the `.app`
without its own ticket, so its first launch needs a network round-trip to Apple — unacceptable for a
tool whose premise is running a meeting on local models with no connectivity.

Measured: unsigned `PackDmg` takes ~25 s and yields an 88 MB dmg. The bundle carries **36 dylibs**
(LLamaSharp plus the .NET runtime), which is why `sign.sh` finds Mach-O binaries with `file(1)`
instead of trusting a list of extensions — missing one makes the notary service reject everything.

**WiX is pinned to 5.0.2 for licensing reasons.** Taking the newest version instead fails the build
with `WIX7015: You must accept the Open Source Maintenance Fee (OSMF) EULA` — WiX introduced a paid
EULA for commercial use in v6, and an internal tool counts. 5.0.2 is the last release before it, on
the same schema. Do not let a dependency bump carry this past 5.x without deciding to pay.

CI green on both platforms: 54 s for the dmg, 2m03 s for a well-formed 75 MB MSI (`Template: x64`,
`WiX Toolset (5.0.2.0)`). Getting there took two red runs, and both failures were the kind that
*only* show up on a real Windows runner — the OSMF licence gate, and an icon `SourceFile` whose
relative path resolved against the wix process's working directory rather than the `.wxs` file, so
it pointed outside the repository. All paths are now passed in absolute via `-d`. One diagnostic to
ignore off Windows: `WIX0389` on a plain `Directory/@Name` is a platform artefact and does not
appear on the runner.

Unrun so far, stated rather than discovered later: the signing/notarisation path (needs a
`Developer ID Application` certificate — the only local identity is an `Apple Development` one,
which notarisation rejects), what the MSI does when actually *run* (per-user install location,
shortcut, uninstall, launching from an installed copy — CI proves it builds, not that it works),
and the release job (fires only on a tag).

---

## 2026-07-31

### Findings

**Gladia capability boundary.** One live-v2 WebSocket session transcribes *and* translates to
multiple target languages simultaneously (`realtime_processing.translation_config.target_languages`);
zh/de/pl are all supported for both. Kanal already uses this. Boundaries: translations for multiple
targets are processed **sequentially** (latency accumulates per language; keep the set small);
translations arrive only for **finals** — partials never carry them; code-switching needs the
expected-language list, never an empty one. Transcription latency ≈300 ms partial / ≈600 ms final.

**Local-model direction.** The only local ASR family covering zh+de+pl is **Whisper**
(whisper.cpp / faster-whisper, MIT). Every 2025/26 true-streaming model misses a leg: Voxtral
Realtime has no Polish, kyutai only en/fr, NVIDIA Canary/Parakeet no Chinese. MT licence
minefield: NLLB-200, SeamlessM4T, Tower+ are CC-BY-NC (no commercial use, internal tools
included); Hunyuan-MT excludes the EU — unusable with a German participant. Clean path:
**Qwen3.5-4B** (Apache 2.0).

**Measured on Apple M4 (24 GB):**

| What | Result |
|---|---|
| whisper.cpp large-v3-turbo, 84 s Polish audio | 6.5 s (≈13× real-time); de/pl near-perfect, zh readable with homophone slips + sparse punctuation |
| Qwen3-4B translate, per target language (ollama) | avg 0.85 s |
| Qwen3.5-4B, same cases (ollama, think off) | avg 1.41 s — slower but visibly better terminology (支架→wsporników correct) |
| Qwen3.5-4B on MLX (same 4-bit quant) | avg 1.10 s — ≈22 % faster than ollama, macOS-only |
| Qwen3-1.7B | avg 0.59 s but **unusable**: leaks Chinese characters into Polish output |
| One final → two target languages, sequential | avg 1.7 s (1.1–2.6 s) |

Perceived cross-language delay ≈2–3.5 s after the speaker stops (endpointing + final + MT).
The structural bottleneck is "translate only on final", not MT speed.

No audio ever touches disk locally: capture backends stream PCM in memory (`PushAudioAsync`);
the only deliberate file write is `Kanal.Doctor mic`'s `mic-check.wav` diagnostic.

### Fixes

- **Local translation produced nothing at all, and Stop took twenty seconds.** Both were the same
  cause. Qwen3.5 reasons by default; given the 512-token budget a translation needs, the whole
  budget went to `<think>` and the block never closed, so `MtOutputCleaner` correctly found no
  translation in it and every column sat on `…` for the whole meeting with nothing printed
  anywhere. Measured against the 2B on this machine: **40 s per call, empty string out.**
  Prefilling an already-closed think block skips the reasoning turn: **1 s per call, and a usable
  sentence.** (Qwen's documented `/no_think` marker was tried first and did not work — the model
  reasoned anyway.) The prefill is data on the catalog entry (`LocalModelInfo.AssistantPrefill`),
  not a switch, so a new model family declares its own convention and nothing branches on a
  vendor. End-to-end through the shipping path afterwards: **2.0–5.3 s per utterance for two
  target languages**, part numbers (`KX-4402`) and standards (`ISO 7599`) preserved.

  Stop was slow because those 40-second decodes were exactly what shutdown waited for:
  `MeetingSession.DisposeAsync` awaited every pending translation with no cancellation at all, so
  the operator's Stop button belonged to the translator. There is now a bounded grace
  (`DefaultTranslationGrace`, 2 s) for a translation that is nearly done, after which the token
  is cancelled and the decode unwinds — measured cancel-and-dispose: **0.7 s**. The masthead says
  `Stopping…` for the duration and both transport buttons are refused, since a second press used
  to race the first.

  Two further defects surfaced while fixing this. Translations were registered as pending *after*
  the call had already entered the provider, so a shutdown landing in that window saw no pending
  work and abandoned a translation that had in fact begun; registration now happens before the
  work starts. And a translator returning nothing for *every* target was silent — indistinguishable
  on screen from a slow one — which is what made this a rehearsal-length mystery rather than a
  warning line; total failure is now reported through the existing non-fatal error path. Partial
  failure stays quiet on purpose: the languages that worked are worth more than a warning about
  the one that did not.

  Review of the fix found a third window of the same shape: the pending snapshot is taken while
  the pump may still be draining finals buffered before Stop, so a translation tracked during the
  grace was cancelled with the rest but awaited by nobody — disposal could return, and the caller
  free the native weights, while that decode was still unwinding, with the freshly disposed
  cancellation source firing a spurious "Relay publish failed" behind it. Once the pump has
  exited nothing can register any more, so disposal now takes the pending list a second time at
  that point and waits for the stragglers; they are already cancelled, so Stop stays bounded.

- **Multi-room isolation.** Two hosts starting in the same second used to land on the same
  broadcast channel (room id was `kanal-HHmmss`); ids now carry a random 4-char suffix
  (`RoomIds.New`, e.g. `kanal-093005-x7kq`). The mobile page's localStorage cache is now keyed
  per room, so a phone joining meeting B no longer opens on meeting A's history; other rooms'
  caches are pruned on load. Concurrent meetings were otherwise already independent — one
  Supabase channel per room, stateless static page.

- **Room lifecycle is visible to clients.** Stop and restart were silent on the wire: a phone
  held the channel it scanned into, so after Stop it sat on a dead room still looking connected,
  and after a restart (new room id → new channel) it was stranded until someone rescanned the QR.
  Two new wire messages close that: `room.closed` (transcript stays readable, page stops
  presenting itself as live, survives reload via the cache) and `room.moved` carrying the new
  room id, published on the **old** channel so already-joined phones re-subscribe themselves,
  rewrite their URL and cache key, and drop the previous meeting's records. A fresh room id per
  Start stays deliberate — ASR utterance ids restart at zero, so reusing a channel would let a
  new meeting overwrite the old one's records by id.

- **Transport: Start · Pause/Resume · Stop, with icons.** The host had two buttons and no way to
  take the room off the record without ending the meeting. Pause is designed as a **privacy
  control** first — in a negotiation the operator steps out to talk to their own side — so it
  stops the audio at the door (`MeetingSession.PushAudioAsync` returns early while paused) rather
  than hiding the transcript afterwards. Dropping the transcript while still streaming the room to
  a cloud transcriber would mean the private conversation left the building and only the record of
  it was hidden, which is worse than offering no pause at all. A provider that generates its own
  audio (the scripted one) is handled at the other end too: nothing it says while paused is
  recorded.

  Pausing is announced to the room (`room.paused`) and carried in `room.snapshot`, so a phone
  joining mid-pause lands in the same state as everyone else. A column that simply stops is
  indistinguishable from a broken connection, and "is my next sentence being recorded" is not a
  question to answer by inference. On the host the same state is an inverted ink band across the
  full width — the heaviest statement available without spending colour, which belongs to
  speakers. The bottom status line alone was not enough: at a metre it is easy to miss, on exactly
  the state where being wrong is expensive.

  Icons are drawn as geometry rather than set as characters (▶ ❚❚ ■). The font stack here is
  chosen to carry three scripts at once, and which face ends up supplying a symbol out of it is
  not worth leaving to chance on the one row of controls used mid-meeting. Settings is three
  sliders rather than a gear, drawn from the same rules-and-blocks vocabulary as the rest of the
  screen. A glyph is not text and does not inherit `TextElement.Foreground`, so every button state
  states what its icon is painted with — an icon left ink-on-ink during a hover fill disappears.

  Review follow-up: while paused, a sentence that **began on the record may still finish on it**.
  The pump originally dropped every transcript during a pause, including the final of a sentence
  whose partial was already on every phone — and the audio gate means a real transcriber can only
  be flushing pre-pause, on-record audio at that point, so the last sentence before the pause was
  left a muted partial forever and its translation never requested. Nothing new may begin while
  paused; that unchanged rule is what still keeps the scripted provider off the record.

- **Mode availability was invisible.** Whether a mode could run was carried only by the row's
  contrast — the same signal the grey second line already uses — so five unequal choices read as
  five equal ones and the operator found out at Start. Each row now carries a marker (filled
  square = runs now, hollow = blocked) and states its status in words, and a **help flyout** next
  to the dropdown lays all five out side by side with what each one does, what it sends off this
  machine, and what is blocking it. The flyout is generated from the same `Modes` collection the
  dropdown binds to, so the help cannot drift from the list. Three of five modes cannot run yet;
  the list is as much roadmap as control, which is why a row nobody can pick still explains itself
  — and, like every other string here, without naming a company.

  Rendering it caught a defect the assertions could not: `FlyoutPresenter`'s default `MaxWidth` is
  narrower than a readable measure of body text, and content wider than it is **clipped, not
  wrapped** — the first version lost the right-hand third of every line, and ran past the bottom
  of the window. Both are now set explicitly, as with every other Fluent default here, and the
  flyout content sits in a `ScrollViewer` so growth past `MaxHeight` scrolls instead of silently
  clipping.

  Review then caught the help **overstating privacy**: Demo promised "no network" while the demo's
  stated purpose — checking the join QR and the phones — runs over the relay, and local · local
  promised "nothing is sent anywhere" while the captions themselves cross the network in every
  mode. The relay fact now lives once in the flyout's introduction, each mode's help claims only
  what its *pipeline* sends out, and a test bans the false absolutes outright. The same review
  closed a hermeticity hole the PR itself had documented: the mode list read the ambient
  `GLADIA_API_KEY`, so "unavailable without a key" was untestable on a machine that has one —
  the key resolver is now injected like the other two test seams.

- **A meeting now produces both artefacts, where the operator chose.** Export wrote to
  `Documents\<roomid>.md` and printed the path in a status line nobody was looking at. It now
  opens a save dialog on the configured transcript folder with the room id as the name — both
  only suggestions. A cancelled dialog writes nothing; a failed write (read-only folder, full
  disk) is reported rather than thrown out of a command nothing awaits, because losing the
  transcript at the last step is the worst possible moment for that.

  The room's audio is written to disk as the meeting runs (`WavWriter`, one file per meeting
  named after the room, ~115 MB an hour). Streamed rather than assembled at the end — an hour in
  memory means a crash costs all of it — and the RIFF lengths are patched every ~2 s, so a host
  that dies mid-meeting still leaves a file that plays. A WAV with zero lengths is not a
  truncated recording; it is one most players refuse to open.

  **Recording hangs off `MeetingSession.AudioAccepted`, a tap that only fires for audio the
  session actually took.** Reading `IsPaused` a second time in the capture loop would have worked
  today and given the pause promise a second place to quietly stop being true. Pause says nothing
  said in that minute is kept; that is now structural. The status bar states `RECORDING` while it
  runs and `RECORDING HELD` while paused — the file outlives the meeting, and nobody should find
  out about it afterwards. Settings carries both folders and an off switch.

  Review then asked the question the host-side indicator could not answer: the operator knows,
  but the people whose voices are in the file read a phone, and two of the three languages in
  the room are spoken where recording a private conversation without the other side knowing is
  a criminal matter, not an etiquette one. Recording is now a room state like pause —
  `room.recording` on the wire, carried in `room.snapshot` because a phone that scans the QR ten
  minutes in never saw the announcement, and cached, because the notice has to survive a
  lock-screen reconnect. The mobile page states it in all four languages, and says where the
  audio stays.

  Rendering it caught the defect the assertions could not: the notice was in the flow, and the
  feed follows the newest utterance, so a participant spends the meeting scrolled to the bottom
  with the notice a few thousand pixels above them. It lives inside the sticky masthead now.
  During a pause it is held rather than hidden — the file exists and resumes, and a notice that
  vanished would read as "it stopped". It is ink on paper with a hairline, not the alarm wash:
  a standing fact about the room, not an error.

- **Microphone test in Settings, and an honest answer about noise suppression.** There was no way
  to find out whether the room's microphone worked until the meeting had started and the columns
  were filling with nothing. Settings now opens with an `INPUT` section: pick a device, press
  Test, speak from where people will sit, and get a verdict — *nothing is arriving* / *too quiet*
  / *clipping* / *the room is nearly as loud as the speaker* / *good* — each with what to do about
  it. Level logic lives in `LevelMeter` and is tested against generated audio rather than a room.

  The measurement that earns its place is the **margin**: how far speech sits above the room's own
  noise floor, taken as the 10th percentile of recent frames (between sentences a meeting room is
  at its floor). A loud microphone in a loud room passes every single-number check and still
  transcribes badly; only the distance between the two predicts that.

  On noise suppression the answer is **Kanal has none**. `WasapiAudioCapture` opens a plain shared
  -mode stream, so whatever the device and Windows do — suppression, echo cancellation, automatic
  gain — happens before Kanal sees a sample and is configured per device in Windows. A level
  slider here would have controlled nothing, so the panel states this and measures the result
  instead.

  Rendering it caught a misleading number: with digitally silent gaps the panel reported *"speech
  sits 81 dB above the room"*, a margin measured against the dB clamp rather than against
  anything real. Digital silence between sentences means a device delivering zeros or gating
  hard, not a very quiet room, and it is now reported as such.

  Review fixes, after the fact. Every piece of advice named Windows, on a tool whose development
  machine is a Mac — and macOS answers a denied microphone permission with exactly what a dead
  device answers, zeros, so the one actionable cause was the one cause never mentioned. The
  wording now follows the platform and names Privacy & Security where it applies. A second fix:
  the capture loop wrote into the meter *field*, so a frame the old device still had in flight
  when the operator pressed Stop landed in the next test's meter — one full-scale straggler and
  a perfectly good second microphone was condemned as clipping until yet another restart. The
  loop now writes only into the meter it was started with, and every update back to the UI
  checks it still speaks for the current session.

- **The host speaks four languages.** Chrome, messages and mode descriptions in English, 简体中文,
  Deutsch and Polski, chosen in Settings and remembered. Separate from the room's languages by
  design: the person driving the laptop is often not one of the people the meeting is being
  translated for, and a German buyer running a session between a Chinese supplier and a Polish
  contractor should not have to read English labels to do it.

  A `Localizer` singleton with an indexer, reached from XAML through an `{l:T key}` markup
  extension that produces a *binding* rather than a value. Switching therefore reaches windows
  that are already open — mid-meeting, without restarting a room. Modes carry keys rather than
  text for the same reason: built once at construction, they would otherwise have stayed in
  whatever language the application started in. Missing keys fall back to English and then to the
  key itself, so a gap shows up as a visible identifier rather than as a blank control.

  Three tests keep it honest: the other three languages must carry **exactly** the English key
  set, no string may still be the English one (bar a handful that genuinely are the same word —
  "Start" and "Pause" are ordinary German), and `{0}` placeholders must survive translation, since
  a format string that loses one drops the path or the decibel figure it was carrying and
  `string.Format` says nothing. The unbranded rule is now checked in all four languages.

  Two defects this turned up. A `Strings.Tables` map declared **above** the dictionaries it
  indexes was built out of four nulls — static initialisers run in declaration order — so every
  lookup threw instead of falling back. And a test that switched the language never put it back:
  the language is a global singleton, as it must be for a desktop application, so a leak changed
  what every other test's window said, and xunit's parallel classes turned that into failures that
  moved between runs. Parallelisation is now off for the assembly, with the reason recorded.

  Rendering all four caught the layout defect i18n always produces: `Merge` is one short word in
  English and `Zusammenführen` in German, and on one row the German ran off the edge of the
  speakers panel. The button now sits under the two tags, which fits any language rather than the
  four that exist today.

  Review fixes, after the fact. The German and Polish had promoted "the mode that sends audio
  out" to "the *only* mode that sends audio out" — false, CloudLocal sends it too, and exactly
  the fact this tool exists to keep straight; a test now refuses the claim. The Settings window,
  where the switch happens, half-stayed in the old language: the env-var note, the processing
  note, the folder note, the untested verdict and the model rows were all built at construction,
  and the model rows were still hard-coded English besides. All of it now follows the change,
  the two file dialogs use the keys that already existed for them, and the "same word in the
  target language" exemptions are per language, so a Chinese 开始 reverted to "Start" fails.

  Merging the two brought out a conflict worth naming: the microphone panel had just been made
  platform-aware in English while this branch was turning the same strings into keys, so taking
  either side alone would have silently reverted the macOS permission advice. The platform
  difference lives in the language tables now — `settings.sound.mac` / `settings.sound.win` fill
  a placeholder in the three sentences that name a settings panel, and the silent verdict has a
  macOS detail of its own, because a denied permission there sounds exactly like a dead device.

### Design changes

1. **Column rendering rule** (PR #2): each language column carries *only* its own language.
   Source column shows the transcript tagged **· ORIGINAL** (mobile localises: 原文 / Original /
   oryginał); other columns show a muted ellipsis until their translation lands — never the raw
   source text. `FakeMtProvider` now ships real translations for the demo script.
2. **Flag-disc language picker** (PR #3): toggle chips + free-text extras replaced by an
   overlapping stack of circular vector flags (custom `FlagIcon`, no emoji/bitmaps) that opens a
   modal catalog with an add-by-ISO-code row. *Deliberate deviation* from ".impeccable.md — the
   only colour on screen is people": flags are confined to the masthead tool area and the ISO
   codes are always printed beside them, so colour never carries meaning alone.
3. **TDD + PR discipline** written into `CLAUDE.md` (this PR).
4. **App icon** (PR #10): a level meter over three lines of translation — sound in, three languages
   out. The host shipped Avalonia's template logo and the mobile page had no favicon, so every phone
   that scanned the QR also fired a 404 at `/favicon.ico`. `design/kanal-icon.py` is the single
   source of truth: SVG, `.icns`, `.ico`, the 1024 px PNG and the inlined favicon are all generated
   from one geometry table, and the script now rewrites the `<link rel="icon">` line in both
   `web/index.html` and `docs/index.html` itself rather than printing a "paste this" instruction —
   CI's byte-identity check compares the two pages to each other, so it cannot see them go stale
   together. *Deliberate deviations* from `.impeccable.md`: rust/ochre/pine are spent on the three
   languages (in a Dock there is no speaker to confuse them with, and there are exactly three), and
   the tile is warm paper `#F5F0E6` rather than the interface's `#FCFCFD`, which reads cold among a
   row of colourful icons. Below 64 px the five meter bars smear into one grey block, so small sizes
   switch to a three-bar geometry — the 3-against-3 reading is what has to survive, not the bar count.
   `<ApplicationIcon>` carries the mark into Explorer, pinned shortcuts and Alt-Tab; the window icon
   alone does not. The ICO container is hand-written, so a test parses its directory table
   byte-for-byte: headless Avalonia has no image codec, and its `Icon` property is a
   `HeadlessBitmapStub` that a truncated file would satisfy.
5. **The active translation engine is named on the main screen** (PR #7): a persistent
   `Translation: Gladia (cloud)` / `Translation: Qwen3.5 4B (local)` label sits beside `KeyStatus`
   in the masthead, separated by a hairline rule, refreshed by `RefreshKeyStatus()` and after the
   Settings dialog closes. Nothing previously distinguished the two paths before Start — the
   engine was inferable only from latency. It also names the two failure shapes
   (`— not downloaded`, `unknown model "…"`), which closes a quieter hole: demo mode discarded
   `plan.Error` and substituted `FakeMtProvider`, so an operator who selected a model they had
   never downloaded read plausible scripted translations with no hint their choice was inactive.
   Demo mode now says so in the status line as well. The mode dropdown deliberately still offers
   only Demo and Gladia: mode is the *audio* source, Settings is the translation engine, and a
   "Local" mode entry would reintroduce the vendor branching the capability model exists to
   avoid — plus there is no fully-local path to select until `WhisperCppAsrProvider` exists.
   *Superseded by 6.*
6. **The mode names the pipeline, not the vendor** (PR for #14). `Demo (scripted)` /
   `Gladia (live)` became five modes spanning both stages — demo; cloud·cloud; cloud·local;
   local·cloud; local·local — each stating in the row what it sends off the machine (nothing /
   audio / only text). Two things were wrong with the old pair: it named a company, which
   `.impeccable.md` rules out ("Precise. Calm. Unbranded."), and it hid half the pipeline —
   `Gladia (live)` meant cloud or local translation depending on a setting several clicks away,
   so the one question that has to be answered before a meeting with a Chinese supplier ("does
   audio leave this machine, does text leave this machine") was the one the UI would not answer.
   `TranslationPlanner` generalised into `PipelinePlanner`: one resolver mapping mode + settings
   to a provider *pair*, an availability reason, and both stage labels. **No new branching
   reached `MeetingSession`** — the mode is a preset, and cloud·local still works by the #7
   mechanism (`GladiaOptions.EnableTranslation = false` drops `Caps.Translation`, which is what
   makes the orchestrator route finals through `IMtProvider`). `MainViewModel` no longer holds a
   vendor-typed field at all: it keeps `IAsrProvider`/`IMtProvider` and disposes whichever pair
   the planner returned. The masthead's `Translation: …` label grew its missing half —
   `Transcription: … | Translation: …` on the same hairline rule and the same `Ink3` chrome ink —
   and the vendor-named `Gladia key: …` folded into the transcription label as
   `key “meeting-room”` / `key from the environment`, since the env var's own name is a brand.
   Settings is now grouped by stage (Transcription: the named key list, plus "Local transcription
   — not built yet"; Translation: the local-model catalog, plus a line saying there is no
   standalone cloud MT provider yet). The former `Gladia cloud` radio in the model list became
   `None`: cloud-vs-local is the *mode's* choice now, and that row only picks which local model
   the local-translation modes load.

   *Deliberate deviations.* (a) The issue's table has demo translating with a fake; demo instead
   keeps #7's behaviour — a downloaded model translates the scripted transcript, since with no
   local ASR that is the only way to rehearse a model without a key, and a model that was chosen
   but never downloaded still falls back loudly rather than silently. "Nothing leaves this
   machine" holds either way, which is what the table's column is actually about. (b) Unavailable
   rows recede in contrast (`Ink2`) but keep their reason at full legibility, and `ComboBoxItem`
   selection moved off FluentTheme's system accent onto a `Rule`-grey block — the mode list was
   the largest patch of non-speaker colour on the screen. (c) The mode combo is a two-line row
   (name over consequence) in *both* the popup and the closed box: `.impeccable.md` says nobody
   will hover for a tooltip, and Avalonia has no separate selection-box template, so the
   consequence is either always shown or effectively hidden.

   *Not built, still blocking `local · cloud`*: a standalone cloud `IMtProvider`. Gladia is a
   speech API with no text-only translation endpoint, so that row is unavailable for two reasons
   at once and says both.

7. **The four-column limit is enforced where it is chosen** (PR for #15). `.impeccable.md` freezes
   the host at four columns and `StartAsync` truncated with `Take(4)`, but the *selection* was
   unbounded: six ticked languages silently became four columns while all six were still requested
   as translation targets — and Gladia processes targets **sequentially**, so the two invisible
   ones cost latency on every final. The cap now lives in one place, `MainViewModel.MaxLanguages`,
   read by both the selection and the column loop, so `Take(…)` cannot drift from the picker.
   At the cap the remaining catalog rows are disabled and recede in contrast, the add-by-ISO-code
   row refuses and keeps what was typed, and the reason — *four columns maximum — deselect one to
   add another* — is printed between the two, because a click that does nothing and says nothing
   is exactly the failure this replaces. The refusal is enforced on `LanguageOption.IsSelected`
   itself rather than in the view, so a fifth cannot arrive by any other route; nothing persists a
   language list today, and a future restore path hits the same rule.

   *Consequence worth naming*: capping the selection also caps what phones can choose. The mobile
   page renders one column from a dropdown and could until now offer a fifth language that the host
   never displayed. That is a real reduction in reach, taken deliberately — a language the operator
   cannot see is a language nobody can correct — and it buys latency back on every final.

   *Fixed in passing*: a language typed as an ISO code reached the catalog but never
   `SelectedLanguages`, because the option arrived already selected and its `PropertyChanged`
   handler was attached afterwards. The flag stack, the summary and the room config all missed it
   until some other checkbox was toggled.

8. **Columns can be moved, mid-meeting** (PR for #15). The operator drags a column head to put the
   language they are actually reading where they are looking; the head is the grab handle, so the
   transcript under it stays scrollable. `MoveColumn` moves the `ColumnViewModel` itself, so every
   utterance already rendered travels with it — nothing is rebuilt, nothing re-resolved, and
   `ApplyUtterance` addresses columns by language, never by index, so a move during a live
   utterance cannot misroute it. One order is authoritative: a private list of codes that both the
   columns and the flag stack read, so the two can never disagree; a language selected after a
   reorder joins at the end, and the order survives Stop/Start.

   **Nothing goes on the wire.** `RoomConfig` carries the language *set*, phones render a single
   column chosen from a dropdown, and column order is host-local presentation — no `room.config`
   republish, no snapshot change, no client-visible effect at all.

   *Design.* The drop target is a 3 px ink rule standing in the gutter the column would be
   inserted into — the same rule vocabulary as the live record, not a coloured highlight, and no
   drag ghost. It overlays rather than occupying layout, so marking a target never reflows text
   under the operator's eye. Keyboard focus on a head is marked the same way (a rule down its
   left), after a first attempt using a `Paper` fill turned out to be invisible against `Sheet` in
   a headless render — a 4 % lightness step is not a signal at a metre.

9. **Chrome accents are ink, not the OS accent.** FluentTheme paints checked boxes, radio dots and
   list selection from `SystemAccentColor`, which on this machine is `#0078D7`. Reviewing the
   renders for changes 6-8, that blue was the most saturated thing on screen in both dialogs —
   four bright checkboxes in the language catalog out-shouting the speaker hues they sit beside,
   directly against ".impeccable.md — the only colour on screen is people". The accent ramp is now
   redirected onto the ink palette in `App.axaml` (`SystemAccentColor` → `Ink`, the Light steps →
   `Ink2`/`Ink3`/`Rule`), so hover and pressed states still differ, but by weight rather than hue.
   A test asserts every accent resource resolves to a palette colour, so the next control that
   reaches for the system accent fails the suite instead of the design review.

   *Deliberate addition.* Alt+← / Alt+→ on a focused head performs the same move. Drag stays the
   primary gesture, but a modal OLE drag on a trackpad mid-meeting is a poor single route, and it
   is unverifiable here: Avalonia's headless platform registers no `IPlatformDragSource`, so
   `DoDragDropAsync` returns `None` and a real drag cannot be simulated. The keyboard route is the
   one path a headless test drives end to end (real key event → handler → view model → order); the
   pointer handler is covered by a smoke test proving the gesture is harmless without a drag
   source, and the drop geometry is tested through `BeginColumnDrag`/`UpdateColumnDropTarget`/
   `DropColumn`, which is all the handler computes.

### Fixes in review (PR #7)

- **Native use-after-free on Stop.** `LlamaSharpTextGenerator.Dispose()` freed the llama.cpp
  weights without synchronising against an in-flight `GenerateAsync`. A translation tracked after
  `MeetingSession.DisposeAsync` snapshots `_pendingTranslations` can still be decoding when
  `MainViewModel.StopAsync` disposes the provider — freeing native memory under a live decode is
  an AccessViolationException and process death mid-meeting, with the transcript unexported.
  Disposal now acquires the same gate the decode holds and sets `_disposed` under it, and a
  `DisposeAsync` path keeps that wait off the UI thread. The `SemaphoreSlim` is deliberately never
  disposed: a caller parked in `WaitAsync` has to resume into a clean `ObjectDisposedException`,
  not a disposed-semaphore failure inside `Release()` that reaches the operator as "Translation
  failed". To make the lifetime rules testable at all, llama.cpp moved behind `ILlamaBackend`
  (`LlamaCppBackend`), so the generator's load-once/one-at-a-time/never-free-under-a-decode
  discipline is exercised by a fake instead of requiring a multi-gigabyte model.

- **A second download deleted the first one's file.** `ModelDownloadManager` derived its `.part`
  path from the model id alone and deleted it unconditionally in `finally`, so a second
  `DownloadAsync` for the same model destroyed the part file a still-running first download owned
  — the first then died at `File.Move` after however many gigabytes had transferred (on Windows
  the delete itself failed with a sharing violation and masked the original error). Each call now
  streams into its own `<file>.<guid>.part` and only removes the one it created; `Delete` sweeps
  any leftovers. The reachable trigger was fixed too: `SettingsWindow.OnClosed` cancelled outstanding
  downloads. That rule is replaced: a download now survives the window (see "Downloads survive the
  Settings window", 2026-10-13).

- **`MtOutputCleaner` mangled two quoted spans.** A quote at each end is not the same as a quoted
  line: `"ISO 7599" gilt auch für "KX-4402"` came out as `ISO 7599" gilt auch für "KX-4402`,
  rewriting exactly the standard and part numbers the class promises to leave alone. Stripping now
  requires that nothing between the ends closes the span first.

- **Hermetic UI tests.** Demo-mode tests reached the developer's real
  `%APPDATA%\Kanal\settings.json` through `TranslationPlanner.Plan`, so a developer with a model
  downloaded had headless tests load a multi-gigabyte LLM. `MainViewModel` now takes settings and
  a `ModelDownloadManager` as constructor seams, in the shape of `RelayPublisherFactory`.
  `ModelDownloadManagerTests.CancelRemovesPartialFile` was also vacuous — it cancelled before the
  response existed, so `GetAsync` threw and the mid-stream cleanup path it claimed to cover never
  ran; it now cancels from inside the response body. `MainViewModel` also no longer leaks
  `plan.Mt` when Start returns early on a missing Gladia key.

### Plan

- [x] Gladia capability research
- [x] Local ASR/MT feasibility research + benchmarks
- [x] Column rendering fix — PR #2
- [x] Flag language picker — PR #3
- [x] App icon + mobile favicon — PR #10
- [x] **Local translation LLM support** — `LlamaSharpMtProvider` (in-process llama.cpp, no
      ollama/Python dependency) + Settings section to download/select a translation model
      (catalog: Qwen3.5-4B default, Qwen3.5-2B, Gemma 3 4B with licence note; A/B-tested); TDD.
- [x] **Modes describe the pipeline, not the vendor** — five modes over both stages,
      `PipelinePlanner` resolving mode → provider pair, unavailable modes shown/disabled with the
      reason and the privacy consequence in place, Settings grouped by stage (#14).
- [x] **Operator control over the language columns** — selection capped at four with the reason
      stated where it bites, and columns reorderable by drag (Alt+←/→ as the keyboard route),
      order host-local (#15).
- [x] Standalone cloud `IMtProvider` — DeepL first, other vendors later behind the same interface
      (ADR 0060). `local · cloud` runs when a DeepL key exists.
- [ ] Local ASR (`WhisperCppAsrProvider` via Whisper.net, VAD + LocalAgreement streaming) — after MT.
- [ ] Measure Gladia translation latency precisely once an API key is configured
      (`Kanal.Doctor -- gladia <wav>` dumps timestamped raw JSON).
- [ ] Streaming/segmented translation to cut the 2–3.5 s cross-language delay.

### In flight (other sessions)

- macOS audio capture (`feat/macos-audio-capture`): CoreAudio backend, `AudioCaptureFactory`,
  cross-platform mic list.

## 2026-08-03

### Local model warm-up on Start (`fix/local-mt-warmup`)

Start with a local translation model opened the room first and let the weights load lazily on
the meeting's first final — so the opening sentences sat untranslated for however long llama.cpp
took to map a multi-gigabyte file, with nothing on screen saying why. Start now loads the model
to a working state *before* transcription begins, and the first sentence's translation delay is
plain inference latency.

- **Capability, not vendor.** A new `IWarmupProvider` in `Kanal.Core.Providers` declares
  "my backing resources load slowly and can be loaded ahead of use" — idempotent, cancellable.
  `LlamaSharpTextGenerator` implements it by pulling its existing lazy load forward (same gate
  as decodes, so warm-up can never race one); `LlamaSharpMtProvider` forwards to its generator.
  `MainViewModel.StartAsync` checks the interface, never a vendor: the scripted demo translator
  implements nothing and starts exactly as before.
- **The loading phase is visible and abortable.** While the model loads the masthead says so
  (`status.loadingmodel`, en/zh/de/pl; indeterminate wording — llama.cpp reports no progress),
  `IsStarting` refuses a second Start, and Stop stays offered: pressing it cancels the load via
  a `CancellationToken` that runs the whole way into `LLamaWeights.LoadFromFileAsync`. The load
  itself runs on a background thread, so neither the UI nor Stop blocks on it (the PR #20
  guarantee holds). A load that fails reports `status.modelloadfailed` and disposes the planned
  providers instead of opening a room that cannot translate; a cancelled load unwinds to Idle.
- **Ordering.** Warm-up completes before the relay is created, the previous room is redirected,
  or the ASR session starts — a room is never live, and no audio is ever captured, while the
  translator is not yet ready. Tests drive this through a new `PlanFilter` seam on
  `MainViewModel` (the `RelayPublisherFactory` shape): a gated warmable fake holds the load
  open while a wrapper records that ASR never started; plus generator-level tests for
  load-once, cancel-then-retry, and warm-up-after-dispose. 10 new tests, suite at 269.
