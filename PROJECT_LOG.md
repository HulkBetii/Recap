# PROJECT_LOG.md

## 2026-11-10 - Parallel stages no longer overwrite each other in run.log

- `run.py` runs `shots` (and `visual_index`) beside `ingest`/`review`/`tts`, and every stage appends to `run.log`. Each stage handed the child process its own append handle; on Windows append mode is a C-runtime feature that the child's inherited OS handle does not carry, so the children wrote over each other.
- In both `Đêm Thánh` runs the `shots` command and output were missing from `run.log`. The error of the first run's failed `shots` stage (exit 1 after 5.7 s) was lost, so its cause remains unknown.
- A reproduction with a 20-line and a 200-line child in parallel lost 17 of the 200 lines, the same on three runs.
- `orchestrator.runner.run_subprocess` now reads the child's output through a pipe on a relay thread and writes each line, bytes unchanged, under one lock. The new test `test_parallel_stages_keep_every_line_of_the_shared_run_log` fails on the old code and passes on the new.
- A stage still ends when its own process exits. The relay then gets at most `LOG_DRAIN_TIMEOUT_S` (5 s) to drain, so a process the stage leaves running with the pipe open cannot hang the pipeline. A first version that read the pipe to end-of-file would have waited for such a process; `test_stage_returns_when_its_process_exits_even_if_a_child_keeps_the_log_pipe` covers this.
- `series_recap` already gives each parallel step its own log file, and the UI worker logs to its own launcher file, so neither changed.

## 2026-11-03 - Fixes from the e2e run on `Đêm Thánh: Đội Săn Quỷ`

- E2E with `config.movie.production.yaml` on a new 91.7-minute film (BiliBili source, 27% of shot time hard-subbed, RoPhim ad overlays): all stages exit 0 in 31.5 min, 1,449.6 s recap. Four defects found and fixed.
- G5 sentence fill (`MATCH_ALGORITHM_VERSION` 7 -> 8):
  - Unused-source pools now count only shots the fill can pick. Shots excluded for overlay text had counted as free source, so a sentence over an ad stretch kept a 0.6 s sliver and replayed it 8 times.
  - Sentences with no clean footage in their own window left holes, which the gap filler stretched to 0.24x.
  - Pool growth: forward near the window, backward near it, then evenly to the beat span, then the widened span.
  - Pools first leave later sentences' own moments alone. Without that, sentences over an ad stretch took the next sentence's footage: beat 18 sentence 5 landed 38 s off its moment.
  - Pools prefer pieces of at least half `min_clip`.
  - Up to 3 fill passes per sentence fill holes, so a rest of at least `min_visual_clip` never reaches the gap filler, which replays the previous clip's tail.
- Matcher comparison on identical inputs and audio (v7 = HEAD matcher from a temporary worktree):

  | Metric | `Đêm Thánh` v7 | `Đêm Thánh` v8 | `Quý Ông Số Đỏ` v7 | `Quý Ông Số Đỏ` v8 |
  |---|---|---|---|---|
  | Adjacent replay groups | 12 (61.3 s) | 0 | 5 (21.8 s) | 0 |
  | Repeated source | 4.9% | 0.0% | 1.4% | 0.0% |
  | Clips slower than 0.9x | 11 | 0 | – | – |
  | Clips under 1.5 s | 176 | 137 | 251 | 155 |
  | Grounded screen time within 2 s of the sentence's moment | 0.870 | 0.838 | 0.906 | 0.880 |
  | Mean distance from the moment | 1.83 s | 2.82 s | 0.49 s | 1.17 s |
  | Backward source jumps > 1 s inside a beat | 47 | 72 | 32 | 57 |

  - v7's precision partly came from replaying the moment's own footage.
  - Ablations on `Đêm Thánh`: without the reservation, on-ref 0.805; with preferred pieces at 2/3 `min_clip`, 0.817; with v7's forward-then-backward growth and no reservation, 0.819 with 190 short clips. A first version that allowed repeats only in the last pass and had no reservation or preferred pieces scored 0.823 with 190 short clips. Its judged A/B was 0.604 -> 0.580 (Gemini); 11 better / 11 worse on Gemini and 6 better / 11 worse on Claude for sentences whose footage changed.
- Judged A/B of the final v8 on `Đêm Thánh`:
  - Gemini 0.604 -> 0.610 (sentences with changed footage: 21 better / 18 worse).
  - Claude 0.637 -> 0.642 (14 better / 13 worse).
  - On sentences whose footage is identical in both EDLs, the judges flip 9-17% of their verdicts, so only sentences with changed footage and their better/worse counts are compared.
- VieNeu watermark:
  - The `.venv` had the unrelated PyPI `perth` and the extra never requested `vieneu[watermark]`. The SDK logged `Watermarker init failed` and wrote unwatermarked audio, so earlier VieNeu runs are unwatermarked.
  - The extra is now `vieneu[watermark]==3.8.3` plus `setuptools>=70,<81`, since resemble-perth 1.0.1 imports `pkg_resources`.
  - The runtime check reports `resemble-perth`/`pkg_resources`, the adapter refuses an engine without an active watermarker, and the TTS cache identity adds `watermark_version`.
  - Perth detector after re-synthesis: 1.0 on beats and on the voiceover, 0.0 on the human reference clip.
- G6 fps: the source's `avg_frame_rate` (9424000/393101) was used as is and rendered at 21696/905. `resolve_source_fps` now snaps to a standard rate within 0.1%; the output is 24000/1001.
- Opening black: shot 11 was bright on average (0.14) but opened on 1.71 s of black.
  - G4 now records `Shot.lead_dark_s` from the frames it already samples (`feature_schema_version` 3; 198/962 shots on this film).
  - The hook guard shifts the first placement past the lead, or replaces it with shots that do not open dark. blackdetect finds no black in the first 20 s.
  - One 1.6 s near-black stretch remains mid-video: shot 749, a night shot with average brightness 0.095, usable under G4 `min_brightness` 0.06. In v7 it was shown 4 times in a row.
- `scripts/av_sync_audit.py` cached frames by sentence only. Re-auditing a re-matched run reused the old EDL's frames while reading FILM_MAP lines from the new one; frame names now include the source time.
- Main run re-rendered with the final code: 1,445.7 s at 24000/1001, `duration_match=true`, 533 placements.
- Validation: 841 Python tests, Ruff, Tach, secret scan.

## 2026-11-03 - v1.0.3 release

- Bumped the package version from `1.0.2` to `1.0.3` and prepended release notes covering the 36 commits since `v1.0.2` (anime seasons, local UI, 9router, VieNeu 3.8, sentence-anchored footage).
- Stage JSON contracts are unchanged; GĐ2, GĐ5 and season-match cache identities changed, so existing runs rebuild those stages once.
- `v1.0.3` is tagged only after the clean local media gate and the GitHub Release Gate pass for the release commit; `v1.0.0`-`v1.0.2` stay immutable.

## 2026-11-03 - Release gate green on the current main

- Full local release gate with media smoke (`scripts/release_check.ps1 -MediaPath <benchmark film>`, run from the uv `.venv`) passed all 19 steps at `ff3a038`: secret scan, frontend install/typecheck/lint/test/build, pytest, Ruff, Tach, compileall, editable dry-run, wheel build/content/install/import, CLI help, production dry-run, real-media cache smoke (33 assertions) and enhanced render smoke.
- Fixes needed: the compile and wheel-import lists now include `shot_pick`; the wheel venv gets a `.pth` to the parent venv's site-packages when the gate runs from a venv, because `--system-site-packages` of a uv venv exposes only the bare uv Python without dependencies.

## 2026-11-02 - VieNeu batching, shot_pick (opt-in), season sentence anchors, anime tts_cps

- Anime VieNeu presets: `series_recap.tts_cps` 17.0 -> 16.0 (SDK 3.8 reads 16.1 chars/s at speed 0.9).
- VieNeu pytorch/CUDA now synthesizes uncached beats in `infer_batch` groups (`tts.vieneu_batch_size`, default 16); cached beats and cache keys are unchanged. Uncached benchmark TTS (62 beats): 192 s per beat, 129 s at 8, 117 s at 16.
- Shared helpers moved to `common/`: `sentence_windows.py` (sentence source windows) and `source_view.py` (`build_source_view`); `review` and `match` import them with unchanged behaviour.
- New optional stage `shot_pick` (VLM scores up to 6 candidate thumbnails per sentence; `sentence_shot_scores.json`), wired into the orchestrator, cost policy, recap_ui stage selection, packaging and tach. `match --sentence-shot-scores` uses the scores and widens the drift tier to the sentence window for scored sentences. A/B on the benchmark with identical script/refs/voiceover (`final6b` vs `final10`): Gemini judge 0.638 -> 0.668, Claude judge 0.610 -> 0.615 (paired 31 better / 34 worse). The gain shows only with the judge from the picker's own model family, so the production preset keeps it off. 126 s for 45 requests.
- Season path: `series_composer.sentence_refs` (ref index + episode segment ids per sentence), season TTS sentence timing, `series_match` sentence units (`plan_sentence_units` + existing `_ref_plan`), cached step `series_sentence_refs`, match identity `series-match-v5-sentence-units`. Off by default (`series_recap.sentence_anchors`); no season episodes were available on this machine, so it is verified by unit/integration tests only.
- `scripts/av_sync_audit.py --tag` keeps one report per judge; Claude needs `--batch-size 6 --concurrency 2` (batches of 12 were truncated).
- Full production run from review to render on cached ingest/shots (`bench-qods-final11`): 961 s (review 528, TTS 113, match 36, render 266), QA 1 -> 2 -> 0, 284/301 sentences grounded, 63/63 beats sentence-anchored, ref hit 0.90, recap 1,935.5 s = 100.5% of target, sync QA clean, Gemini-judged match rate 0.615 (new script with 50 commentary sentences versus 38 in final6b at 0.638; the gap is within script-to-script and judge variance, and same-script A/Bs showed no loss from the fast refs model or batched TTS). Validation: 832 Python tests, Ruff, Tach, secret scan.

## 2026-11-02 - Fast model for the sentence-refs pass

- Measured the G2 sentence-refs pass alone on the benchmark script (5 batches, all in flight at once): `ag/gemini-3.8-flash-high` 709.7 s, `-low` 12.3 s, non-reasoning `ag/gemini-3.8-flash` 13.0 s. Concurrency was not the bottleneck; each `-high` request reasoned for ~10 minutes. A second `-high` run agreed with the first at mean segment IoU 0.857; `-low` agreed at 0.762.
- Audited footage built from the `-low` refs (`bench-qods-final8-low`) against the `-high` refs (`bench-qods-final7-novisual`), same script and voiceover: 0.647 vs 0.642 duration-weighted match rate, paired 42 better / 38 worse, inside judge noise.
- Added `--sentence-refs-model` / `review.sentence_refs_model` (separate gateway client, main model as fallback, usage in `work/review/sentence_refs_gateway_usage.json`); the production preset uses `ag/gemini-3.8-flash-low`. Real run with cached narration (`bench-qods-final9`, `--only review`): the whole G2 stage took 107 s (648-781 s before), 5 requests, 0 fallback switches, 285/296 sentences grounded. Validation: 821 Python tests, Ruff, Tach, secret scan.

## 2026-11-02 - Per-sentence SigLIP shot ranking (opt-in, not enabled)

- Motivation: in `bench-qods-final6b`, mismatched sentences had source windows 3.4x their audio (median 5.5 shots) versus 1.6x for matched ones, so a better shot usually existed inside the right window.
- Added `match.visual.compute_sentence_visual_scores` (shared `load_frame_bank`), G5 `--sentence-visual --sentence-visual-weight` (per-sentence SigLIP scores, min-max within the beat span, replace beat-level visual scores inside sentence windows), G2 `--sentence-visual-queries` (`SentenceRef.visual_en`, short English camera description), orchestrator keys `review.sentence_visual_queries`, `match.sentence_visual`, `match.sentence_visual_weight`. Sentence-ref batches now retry once: one batch returned malformed JSON once the free-text visual field was added and left 55 sentences ungrounded.
- A/B on the benchmark with identical refs and voiceover (`bench-qods-final7` vs `bench-qods-final7-novisual`): duration-weighted match rate 0.652 vs 0.642 (match 115 vs 102, mismatch 37 vs 32), paired 36 better / 28 worse. That is inside the judge's +/-0.02 noise, so the production preset keeps it off and the refs prompt does not ask for visual descriptions by default. Visual Index cost 455 s GPU (parallel to review). Validation: 820 Python tests, Ruff, Tach, secret scan.

## 2026-11-02 - Sentence-anchored footage (audio describes what is on screen)

- Problem: G5 only knew each beat's whole source span (12-18 s of audio over 60-300 s of source) and spread it roughly linearly, so a sentence about a specific event was shown over whatever happened at that fraction of the span. The existing intra-beat alignment never fired on production beats (needs >= 45 s audio) and sync QA was structural only.
- Added: `common/text.py` shared sentence splitter; `SentenceRef`/`SentenceTimestamp` schemas; G2 `--sentence-refs` (`review/sentence_refs.py`, `review_script.sentences.json`); G3 `--sentence-timing silence` (`tts/sentence_timing.py`, letter-proportional estimate snapped to real pauses via `common.media.detect_silences`; WhisperX on TTS audio was tried and compressed every sentence into the first seconds); G5 `--sentence-anchors` (`match/sentence_fill.py`, per-sentence `fill_beat` restricted to unused source); orchestrator wiring and sidecar validity checks; `MATCH_ALGORITHM_VERSION=7`; `scripts/av_sync_audit.py` independent multimodal judge (sentence + mid-sentence frame + film-map lines at the shown source time). Production preset enables all three.
- A/B on the benchmark with the same script and voiceover (61/62 beats identical): beat-level matching `bench-qods-final6-legacy` 0.527 duration-weighted match rate (65 match / 131 partial / 56 mismatch); sentence-anchored `bench-qods-final6b` 0.638 (102 / 121 / 34). Paired per sentence: 81 better, 36 worse, 130 equal. Judge noise is about +/-0.02 (final5 vs final6-legacy, near-identical inputs: 0.503 vs 0.527). Grounded sentences 0.651 vs 0.532; 267/295 sentences grounded; 62/62 beats snapped to pauses; ref hit ratio 0.88; duplicated footage 17.6 s (0.9%) after the unused-source rule (153 s before it); sync QA 0 gaps/overlaps.
- Cost: the sentence-refs pass is 5 requests of 45-72k input tokens on the reasoning model and took most of the 13-minute review stage (adaptive limiter at 2 in flight). Remaining mismatches: 24/34 show a frame inside the cited segments (cutaway to another speaker or a wrong ref), which is where per-sentence visual rerank would help next. Validation: 818 Python tests, Ruff, Tach, secret scan.

## 2026-11-02 - Source-grounded GD2 QA loop (review-prompts-v5)

- Diagnosis on `bench-qods-final2..4`: (1) the outline assigned segment spans whose summaries told events from the next beat (final4: 10 `plot_desync` issues, e.g. beat 5 = seg 96-111 narrated the crash at seg 112-119), which also puts narration over the wrong footage in G5; (2) every beat rewrite was blind: the prompt held the old narration and the QA hint but no FILM_MAP text; (3) every QA round re-judged all ~55 beats, so each round surfaced new nitpicks on other beats (final4: 14 -> 5 -> 5 -> 4, mostly different beats) and the loop never converged. Two issues on one beat also ran as two rewrites where the second overwrote the first.
- Fixes: outline rule that a summary covers only its own span; each narration beat carries its `source` lines (220-char cap per segment); QA/style/length/opening rewrites get a `SOURCE` block with the span plus 3 `[other beat]` segments each side, and beat 0 of a movie gets the who/where/problem opening rule; QA rounds after the first re-check only the rewritten beats (one read-only neighbour each side, FILM_MAP limited to their spans) and drop issues for other beats; issues are merged per beat; over-cap or failed rewrites carry over. Prompt version `review-prompts-v5` invalidates GD2 caches.
- Measured with the production args on copies of final4's inputs (`runs/bench-qods-qa5a`, `qa5b`, run concurrently): G2 QA passed in both (qa5a after 3 focused rounds on beat 0, qa5b after one), 793-958 s each while sharing the gateway, 13-17 requests and 334-383k input tokens versus 35 requests and 738k for final4. Independent full-script audit with the iteration-0 QA prompt, 2 audits per script: old final2/3/4 = 0+4, 3+2, 3+2 issues; new qa5a/qa5b = 0+1, 0+0. The judge is noisy (final2 scored 0 and 4), so treat this as a direction, not a precise rate. Validation: 806 Python tests, Ruff, Tach, secret scan.
- Full rerun from review to render on final4's cached ingest/shots (`runs/bench-qods-final5`, production preset, `--force-stage review`): 19.6 min of stage time (25.8 for final4; review 11.5 min vs 19.9, TTS 3.0, match 0.8, render 4.4). G2 QA 1 -> 0 issues, independent audit 0+0, 62 beats, recap 2,042.6 s = 106.1% of the 1,925.5 s target (final4: 103.6%), sync QA clean (0 gaps/overlaps/warnings), 7 high-drift beats (final4: 5), source drift median 3.4 s / p90 9.3 s (final4: 3.0 / 9.8), 0 placements on overlay-ad shots.
- Docs: AGENTS.md sections 12, 36 and 46 and the README VieNeu section now describe the production VieNeu clone, SDK 3.8.3 and the pytorch/CUDA backend instead of CapCut / 3.2.3 / ONNX-only.

## 2026-11-01 - Gateway concurrency, fallback model, production trims

- Added `AdaptiveLimiter` to `GatewayChatClient`: in-flight requests start at 2, ramp by one after eight consecutive successes up to the configured cap, and halve on 429/quarantine/upstream rejection with a 60 s hold. Translation, vision, review rewrites (QA/style/length now run through `regenerate_beats` with `review.llm_concurrency`) and the series composer share this limiter; the `*_concurrency` settings are caps. Playwright stays at one request.
- Added in-gateway fallback models (`llm_fallback_model`, `translate_fallback_model`, `vision_fallback_model`): after two pool errors on the primary the client switches model for the remaining attempts; non-retryable errors never switch. Presets use `ag/claude-sonnet-4-6` (probed). Preflight probes the fallback and warns instead of blocking. No automatic fallback to Playwright or OpenAI was added.
- Production preset: translation cap 2 -> 4, vision cap 3 -> 6, `review.tts_cps` 20.5 -> 20.0, Visual Index off (`visual_index.enabled=false`, `match.visual_mode=off`, `w_visual=0`); `config.movie.visual.yaml` keeps it for experiments. The runner treats `match.visual_index: off/false/null` as "no index".
- From-scratch benchmark (`runs/bench-qods-final2`): 48.8 minutes versus 54.0 before this change and ~75 at baseline. Ingest 25.5 min (translation 7, vision 5), review 14.1, TTS 3.1, match 1.2, render 4.0. Recap 1,856.5 s = 96.4% of target (92% before), QA passed on the first pass, zero throttle events and zero model switches, 0 placements in the ad window, sync QA clean. The <= 45 minute goal was not reached: ASR (14 min) and the sequential outline/narration prompts are now the bulk of the critical path.
- Deleted the superseded benchmark runs `bench-qods-baseline`, `bench-qods-900s` and `bench-qods-900s-r2` (~3.2 GB). Validation: 800 Python tests, Ruff, Tach, secret scan.

## 2026-11-01 - Pipeline review R1-R8 (quality and speed)

- Reviewed the whole pipeline in eight segments on the benchmark film `Quý Ông Số Đỏ` (7,406 s, 1920x804, 25 fps, burned-in subtitles); reports with before/after measurements are in `docs/pipeline-review/`.
- Text LLM steps (GĐ1 translation and vision, GĐ2 review, `series_composer`) now run through the local 9router gateway with `ag/gemini-3.8-flash-high`; ChatGPT Playwright remains selectable with no automatic fallback. The gateway client classifies quarantine/rate-limit/upstream errors, honours reset hints, and preflight probes the chosen model before heavy stages.
- GĐ3 production/example presets use CapCut `BV074_streaming`; `review.tts_cps=20.5` for CapCut presets after measuring 20.6-21.6 characters/second.
- Runtime moved to an isolated `uv` virtualenv (torch 2.8.0+cu128, transformers 4.57.x, OpenCV 4.x) with a dependency-version preflight; CTranslate2 preloads torch's CUDA DLLs on Windows and GPU memory is released after ASR/WhisperX.
- GĐ2 batches narration (~8,000 characters), rewrites beats below 75% of target once, and requires at least `ceil(char_budget/700)` outline beats: the recap reached 1,832 s for a 1,926 s target (baseline 926 s) with QA passing.
- GĐ4 uses YuNet face detection (faces found in 1,108/1,527 shots versus 541 with Haar) and reruns when the loaded detector changes. A new overlay guard excludes shots under time-bounded burned-in overlays: the PhimMoi gambling ad at 176-201 s no longer appears in the recap (3 placements before). It also reports hardsub coverage (45% on the benchmark) and warns at 20% or more.
- GĐ6 renders with NVENC when available (`render.encoder: auto`) at the source frame rate (`render.fps: source`; enhanced stays 30): render time fell from 686 s to 226 s with equal SSIM. GĐ6 also deletes `video_only*.mp4` and stale temp clips after a successful render. Thumbnails and keyframes are written Unicode-safely, fixing broken review-page images for Vietnamese film names.
- Season flow: arc drafts and revisions run concurrently on 9router (`composer_concurrency`, default 2); oversized final stitches are replaced by per-seam stitches; `episode_concurrency: 2` (anime season presets except `localvision`) ingests two episodes at once while planners keep episode order (two 12-minute episodes: 399 s sequential, 272 s concurrent, 10.9 GB peak VRAM).
- Wall clock on the benchmark: the baseline full run took about 75 minutes including ASR; the post-R4 run took 40.8 minutes with ASR cached (so the two are not directly comparable), and the render change saves a further ~7.7 minutes. Validation: 796 Python tests, Ruff and Tach clean.

## 2026-07-30 - AI33 technical audio pack and real anime acceptance

- Added the approved one-time AI33 music/SFX generation workflow with environment-only credentials, a 10,000-credit guard for forecastable submissions, an explicit unknown-cost first-canary exception, partial/resumable output, media validation and test-only license metadata under `work/ai33-audio-library/`.
- Added the isolated Tensei acceptance workflow: full-season dynamic matcher/postprocess QA followed by a 90-second real-footage enhanced render using the generated test manifest without modifying production artifacts.
- Made `series_recap` stdout/stderr UTF-8-safe on Windows so dry-run command previews containing the VieNeu voice `Ngọc Linh` do not crash under inherited `cp1252` encoding.
- Hardened paid generation so ambiguous create-request network failures are never resubmitted, redirects cannot forward `xi-api-key` to public hosts, provider-echoed keys are redacted, lifetime credit spend survives force/spec changes, and CLI output remains under repository `work/`.
- Full validation passed: 685 Python tests, 15 frontend tests, Ruff, Tach, compileall, frontend lint/typecheck/build, wheel build/install/import/content inspection, secret scan, diff check, CLI help and production dry-run. Synthetic enhanced FFmpeg smoke passed all 17 assertions with the source tone suppressed by about 70.5 dB.
- The first real-footage render exposed a 20-frame black fade because a dynamic placement began exactly at a shot boundary. Dynamic matching now applies a 0.75s shot-edge inset only when the remaining candidate still meets its event profile minimum; the series cache identity was bumped to `series-match-v4-edge-inset` without changing the public `series-v3-dynamic-anime` QA profile.
- Fresh isolated Tensei validation with local synthetic test audio passed: 971 placements over 2539.127s, clip range 0.600-3.984s, zero non-story/end-credit selections, zero adjacent/contiguous fallbacks, 23 full-plan freezes/impacts, and a 90.000s 1080p/30fps/2700-frame render with zero black or isolated flash frames. The acceptance-only freeze override selected placement 35; push-in growth was 1.132, freeze MAD was 0.070 versus 24.241 moving MAD, music minimum five-second RMS was 0.04324, impact RMS was 0.00927, final AAC packets matched the cached master, and production hashes remained unchanged.
- Live AI33 generation completed with `status=partial`, `credits_spent=7500`, `credit_spend_complete=true`, `observed_music_credit_cost=3600`, and `minimum_pack_ready=true`.
- Completed assets were `music-default` (`220.019979s`), `music-tension` (`9.820167s`), three 1.0s whooshes (`sfx-whoosh-soft`, `sfx-whoosh-fast`, `sfx-whoosh-deep`), and three 1.0s impacts (`sfx-impact-tight`, `sfx-impact-heavy`, `sfx-impact-bright`). Every completed file passed ffprobe and SHA-256 validation recorded in `generation_report.json`; no signed URL or credential is copied into this log.
- The budget guard skipped `music-calm`, `music-mystery`, `music-suspense`, `music-action`, and `music-emotional`. `audio_assets.test.yaml` validates as a test-only manifest with eight assets: two music tracks, three whooshes, and three impacts.
- Final AI33-backed Tensei acceptance passed; the report is `work/enhanced-real-media-smoke-ai33-cue-correlation/report.json`. Full matching produced 971 placements over `2539.127s`, clip range `0.600-3.984s`, zero adjacent/contiguous fallbacks, and zero non-story/end-credit selections. Full postprocess planned 971 zooms, 23 freezes, 60 music cues, 23 impacts, and zero whoosh/speed-ramp cues; missing calm/mystery/suspense/action/emotional tracks correctly emitted default-track fallback warnings.
- The real-footage excerpt is exactly `90.000s`, 1920x1080 at 30fps/2700 frames, with zero black or isolated flash frames, one audio stream, and `original_audio_included=false`. Measured music RMS was `0.0235132` with cue correlations `0.015512` and `0.013283`; SFX RMS was `0.02958222` with correlation `0.035496`. Final AAC packets matched the cached master, production artifacts remained unchanged, and the recorded acceptance-only override selected placement 35.

## 2026-07-30 - Render cache interruption hardening

- Diagnosed the Tensei S01 concat truncation: two nonzero interrupted temp MP4 cache files lacked a `moov` atom, while FFmpeg concat logged the demux error but returned success after only the first 99 of 614 clips.
- Temp clips now render to unique partial paths and atomically replace cache entries only after success; cache hits are probed for expected media properties and frame count before reuse.
- Replaced duration-boundary trimming with time-transform-first FPS sampling, bounded clone padding and `trim=end_frame`; moved `-t` before `-i` so it limits source input instead of truncating the padded output. Real 127-frame and 149-frame placements had previously rendered deterministically one frame short.
- GĐ6 now compares concat frame count/duration with the quantized EDL before any audio tail padding, preventing a partial concat from becoming a multi-minute freeze frame while retaining legitimate short voiceover tail padding.

## 2026-07-30 - Storymap non-story boundary fix

- Bumped storymap cache identity to `storymap-v2` and split coarse story buckets at hard non-story gaps so manual OP/ED/preview ranges cannot produce overlapping story sections.
- Added the `end_card` anime non-story label across schema, episode planning, and series composition for terminal post-credit frames.
- Stopped series episode-planner rebuilds from implicitly adding `--force` to shots; GĐ4 now uses its own source/profile cache identity and preserves detection/features for profile-only OP/ED changes.

## 2026-07-30 - Tensei VieNeu duration calibration

- Measured the Tensei S01 VieNeu Ngọc Linh run at 63,107 normalized narration characters over 3,674.842 seconds, or 17.17 characters/second at `speed=0.9`.
- Calibrated only `config.anime.series.vieneu.yaml` from `series_recap.tts_cps=24.0` to `17.0` so Composer planning tracks the 35-45 minute season target more closely; `review.tts_cps=15` and generic anime presets remain unchanged.

## 2026-07-29 - Playwright JA-to-EN ingest translation

- Added a production ChatGPT Playwright translation provider for GĐ1 using the shared persistent-profile browser adapter, exact segment-ID validation, Japanese-echo rejection, and no paid API fallback.
- Added atomic per-batch translation cache/resume with 80-segment defaults and provider/model/prompt/parser-aware identity; source IDs, text, and timecodes remain code-owned.
- Switched `config.anime.series.vieneu.yaml` to browser translation with `api_budget_guard=block`; the practical OpenAI-translation preset remains unchanged.

## 2026-07-29 - Anime recap review fixes

- Added versioned per-stage cache identity for series Composer, TTS, chapters, match and render, with atomic manifests, output signatures, schema validation and selective invalidation that preserves beat/TTS and temp-clip caches. Composer identity tracks ordered episode content artifacts and excludes `shots.json`.
- Reworked series matching to `series-v2`: source-ref candidate pools, fair capacity-aware quotas, strict-window then same-episode fallback, explicit impossible-event failures, preferred `min_clip` with `min_visual_clip` hard floor, and additive event/short-fallback QA diagnostics.
- Centralized episode-number parsing in `common.episodes`, made local Qwen vision construction lazy/best-effort, and added the release-boundary `tts` dependencies for `recap_ui` and `series_recap` without coupling `series_composer` to TTS.
- Replaced browser execution-model responses with opaque plan/job/stage/event/health DTOs and placeholder previews; absolute paths, argv/config internals, process metadata, validator payloads and raw dry-run output stay server-side. Frontend wire types and fixtures use the sanitized fields.
- Validation: Python suite `572 passed`, frontend typecheck/lint/tests/build passed, Ruff/Tach/diff-check passed, and offline release gate passed with media smoke skipped.

## 2026-07-25 - VieNeu UI/backend synchronization

- Preset cards now show the configured VieNeu provider, voice (`Ngọc Linh`), style, speed and pronunciation-lexicon state without exposing model paths or secrets.
- Preflight details are preserved through the API and UI, including first-run model-download guidance and the safe lexicon filename; invalid locked VieNeu settings or missing lexicons block enqueue before the worker starts.
- The wizard requires a non-empty voice for VieNeu and removes auto-filled local voice/style overrides when switching back to the preset's provider, preventing stale provider fields from entering the CLI payload.
- Updated frontend unit coverage, backend preflight coverage and production static assets; public CLI/schema/cache contracts remain unchanged.

## 2026-07-24 - Optional VieNeu local TTS provider

- Integrated the Apache-2.0 `vieneu==3.2.3` SDK as an explicit `provider_mode=vieneu` option in GĐ3; existing `auto` ordering (AI33 -> Genmax -> OpenAI) is unchanged.
- VieNeu V1 is pinned to v3 Turbo ONNX on CPU (int8 default, fp32 opt-in), uses the female storytelling preset `Ngọc Linh`, keeps the SDK watermark enabled, serializes one model instance per TTS process, and converts temporary WAV output to valid MP3 before the existing normalization/cache path.
- Added the `tts-vieneu` optional dependency with `gradio<6` and `huggingface-hub<1` constraints because Gradio 6 conflicts with the Transformers runtime already used by Recap.
- Added CLI/orchestrator/series forwarding, cache identity fields, local cost/preflight reporting, UI provider/style overrides, and mocked concurrency/audio conversion tests. VieNeu is not auto-selected and voice cloning/GPU batching remain deferred.
- Added `config.anime.series.vieneu.yaml` as the opt-in season preset using the approved `Ngọc Linh` female northern storytelling voice with `doc_truyen`, ONNX/int8 CPU and `speed=0.9`; the existing practical preset remains unchanged.
- Added a Solo Leveling pronunciation lexicon for `Sung Jinwoo`/`Jinwoo` aliases and wired it into the VieNeu season preset; the normalized spoken form is `Sung Chin U`/`Chin U`, selected from VieNeu/sea-g2p phoneme output, and further character entries require their own short smoke validation.
- Fixed exact pronunciation lexicon matching before sentence punctuation; dotted identifiers/domains remain protected, while names such as `Jin Woo.` now normalize correctly before TTS.

## 2026-07-24 - Local web UI UX V1.1

- Migrated the UI operational database to schema v2 with additive nullable `display_title` fields for jobs and registered runs; existing v1 rows remain intact.
- Separated Unicode display titles from validated run-directory slugs and propagated titles through planning, jobs, registration, resume/rerun and run discovery with deterministic fallback precedence.
- Added Vietnamese-default UI chrome with a persistent English toggle, guided source inspection, a four-step wizard, dirty-only Advanced overrides, filesystem breadcrumbs/current-folder selection and grouped season dry-run output.
- Added opaque-token `POST /api/inspect/single`, `POST /api/inspect/series` and `GET /api/fs/listing`, plus non-secret preset/server metadata used by the guided workflow and dynamic loopback host display.
- Split run capabilities into managed and artifact-only modes. Imported artifact-only runs remain read-only for QA/artifacts/EDL/audio/video and cannot resume or rerun without creating a new managed job.
- Improved run operations, Delivery Summary, duration diagnostics, log filtering/follow-latest behavior, responsive controls and accessibility while preserving public CLIs, pipeline JSON contracts, cache/resume, FIFO execution and Playwright-first policy.
- Kept duration delivery policy minimum-only: measured output below `target_total_min_s` blocks; output above preferred max or hard-cap references is accepted with a planning warning.

## 2026-07-24 - Delivery duration minimum policy

- Changed UI-only season Delivery QA so the measured final render blocks only when shorter than `target_total_min_s`.
- Actual duration above `target_total_max_s` or `target_total_hard_cap_s` is accepted; those values remain Composer planning references.
- The completed Solo Leveling S01 render at `3359.104s` therefore passes duration delivery policy because it is above the configured `2100s` minimum.

## 2026-07-24 - Local web UI V1

- Added a Windows-local FastAPI + React/Vite control room for single-video and season recap runs while preserving the existing CLI and JSON artifact contracts.
- Added SQLite WAL job state, FIFO execution, run/profile locks, subprocess cancellation/recovery, REST/SSE status, safe filesystem tokens, artifact/media serving and delivery QA.
- Added the run wizard, stage/episode dashboards, live logs, Composer/EDL/render QA, final video preview and a one-click PowerShell launcher.
- Frontend build/test/static packaging is part of the release gate; the Python wheel includes the production UI assets.

## 2026-07-24 - Solo Leveling S01 rerun completed

- Completed the preserved rerun at `runs/solo-leveling-s01-rerun-20260723`; all 12 episode translation ratios are `1.0` with strict/non-approximate timecodes.
- Playwright produced four valid arc drafts plus one targeted revision. Composer QA has 72 beats, 12 ordered episode chapters plus the hook, no blocking narration/fallback code, and an estimated duration of `2650.917s` under the `3000s` composer hard cap.
- AI33 synthesized all 72 beats with zero fallback and zero pronunciation risks. Measured voiceover duration is `3359.154s`, showing that the nominal `tts_cps=24` estimate is faster than this voice's observed delivery rate.
- Series match produced 1,064 placements across all 12 sources with continuous coverage, `0.6-5.0s` clip lengths, and zero non-story/unusable/end-credit shot violations.
- Final render is H.264 `1920x1080`, declared `30/1` fps, with one AAC stereo 48 kHz voiceover stream, no source audio, and matched video/audio duration near `3359.104s`.
- Validation: full `python -m pytest -q` -> `476 passed`; compileall and `git diff --check` passed.

## 2026-07-24 - Season composer hard-cap enforcement

- Fixed detailed season target planning so 12 full episodes scale to the configured 2,700-second maximum instead of treating the 3,000-second hard cap as audit-only.
- Episode minimums are preserved during proportional scaling; impossible minimum/cap combinations now fail before any Playwright prompt is submitted.
- Arc prompts now include proportional hard character maxima, and deterministic QA revises both hard-cap overflow and arc over-budget output.
- Beat-level narration QA now maps `beat_ids` through source references to the owning arc, so a foreign phrase such as the one found in Solo Leveling beat 45 triggers the correct Playwright arc revision.
- Targeted Playwright/composer regression suite passes with `38 passed`.

## 2026-07-24 - Series match tail-fragment recovery

- Fixed a chronological matcher edge case where a short usable shot consumed the remaining capacity and left a sub-`min_visual_clip` tail, even though the next shot could fill the beat.
- The matcher now skips only that candidate and continues to the next story shot; no non-story or end-credit footage is relaxed.

## 2026-07-24 - Playwright long-prompt safety

- Removed clipboard paste from ChatGPT prompt preparation after the web UI converted 12K-character season-composer prompts into truncated `Pasted text` attachments.
- The adapter now clears pending file tiles, verifies whitespace-canonical prompt content after direct fill or chunked `insert_text`, and fails before Send when the full prompt cannot be proven intact.
- High-reasoning responses that expose `Answer now` without creating an assistant message are completed by one bounded click after 300 seconds; the same-response/no-resubmit contract remains unchanged.
- Added regression coverage for ProseMirror newline expansion, missing prompt suffixes, stale attachment cleanup, and the no-submit guarantee on verification failure.

## 2026-07-23 - TTS repeated content gate fix

- Added deterministic narration QA shared by composer and TTS so repeated sentences, repeated templates, generic fallback paragraphs, foreign text, and unaccented Vietnamese fail before any provider call.
- Removed the old deterministic fallback behavior that could repeat the same generic paragraph to hit target length.
- `tts_meta.json` now records `review_script_hash`, and season recap validation rejects stale TTS artifacts when the script hash changes.

## 2026-07-23 - Practical anime season pipeline preset

- Added `config.anime.series.practical.yaml` for 12-episode anime season smoke/production runs that use OpenAI only for required JA->EN transcript translation and keep OpenAI vision disabled.
- Added optional `config.anime.series.localvision.yaml` plus `anime-vision` extra for capped local Qwen2.5-VL frame descriptions; missing local model/deps degrade to empty visual gaps instead of failing ingest.
- Hardened G1 against bad API-key environment values and placeholder-only translations: invalid `OPENAI_API_KEY` is rejected locally, and required translation must meet the configured success ratio before cache/output commit.
- `film_map.meta.json` now records translation success counts/ratio and the active `vision_provider` for smoke audit.

## 2026-07-21 - Detailed 12-episode anime season recap

- Added `series_recap.format=episode_arc_chaptered` with `detail_level=detailed` for 12+ episode anime seasons.
- `config.anime.series.yaml` now targets 12 standard 24-minute episodes at 35-45 minutes with a 50-minute hard cap, using per-episode targets of 90/180/300 seconds and `arc_size=3`.
- `series_composer` now builds a `season_target_plan` inside `series_event_bank.json`, writes `series_arc_plan.json`, drafts each arc separately, and then runs a final stitch pass to produce one `series_review_script.json`.
- Added `series_composer.qa.json` with deterministic QA diagnostics for missing episode chapters, episode/arc/season under-budget narration, post-hook ordering, hard-cap estimates, prompt count, and invalid revision JSON fallback.
- Existing `compact`, `episode_chaptered`, single-episode `run.py`, and stage JSON contracts remain backward-compatible.

## 2026-07-21 - Episode-chapter season recap default

- Changed anime season recap default from compact season summary to `series_recap.format=episode_chaptered`.
- `config.anime.series.yaml` now targets `full=0.22`, `quick=0.14`, `merge=0.05`, `skip=0.0` and calibrates `series_recap.tts_cps=24.0` for the current VBee voice speed plus composer underfill; a 24-minute quick episode should contribute roughly 3-4 minutes before real TTS timing variance.
- `series_event_bank.json` now includes an episode target plan with per-episode target duration, character budget, minimum characters, and beat budget so the composer cannot silently compress all selected episodes into a short bridge.
- `series_composer` prompt/QA now requires a shared hook followed by ordered episode chapters, checks missing chapters, per-episode under-budget narration, repeated events, and post-hook episode order.
- Added deterministic season helper artifacts `series_chapters.json` and `youtube_chapters.txt`; the final video still uses one script, one voiceover, one multi-source EDL, and no raw MP4 concatenation.

## 2026-07-21 - Multi-episode anime season recap V1

- Added season-level orchestration with `python -m series_recap`: selected episodes run episode-first to `episode_planner` plus `shots`, then final `series_composer -> tts -> series_match -> render` produces one `series_recap.mp4`.
- Added additive season artifacts: `series_event_bank.json`, `series_review_script.json`, `series_review_script.meta.json`, `series_tts_script.json`, and `edl.source_map.json`.
- Added `series_composer` so ChatGPT Playwright selects only `event_id` values from the event bank; code derives `source_refs`, timecodes, and the TTS-compatible script.
- Hardened `series_composer` after Grand Blue S03 smoke: prompts now budget narration per beat and deterministic QA can trigger one Playwright rewrite when a draft is too short, repeats events, misses the hook, or breaks post-hook chronology.
- Added `series_match` to create standard EDL placements across multiple episode sources while excluding non-story, unusable, and end-credit shots.
- Extended GĐ6 render with optional `--source-map`; legacy `--film` single-source rendering remains compatible.
- Updated `config.anime.series.yaml`, packaging allowlists, Tach boundaries, README, and AGENTS source-of-truth for season-level output.
- Set the anime series preset to run Faster Whisper on CUDA by default after the Grand Blue S03 smoke exposed that CPU `large-v3` ASR is too slow for practical multi-episode iteration.

## 2026-07-20 - Anime series Episode V1

- Added the local/offline `episode_planner` stage for anime series runs, placed after GĐ1/GĐ1.5 while keeping required per-stage JSON contracts unchanged.
- Added `series_manifest.yaml` example input plus `episode_meta.json`, `episode_memory.json`, and append-only `series_memory_index.jsonl` runtime artifacts.
- `orchestrator.recap_mode=auto` now classifies each episode as `full`, `quick`, `merge`, or `skip`; quick mode lowers review ratio/coverage, while merge/skip only ingest/storymap/write memory and short-circuit downstream video stages.
- Review context loading can consume episode memory with spoiler-limit filtering so later episodes retain continuity without leaking future events.

## 2026-07-20 - Anime recap core V1

- Added additive anime support without changing required stage JSON contracts: `film_map.json`, `review_script.json`, `beats_timing.json`, `shots.json`, and `edl.json` remain unchanged.
- Added Japanese ingest configuration with `source_language=ja`, `translate_mode=ja-en`, and WhisperX language pass-through.
- Added `config.anime.series.yaml`, `config.anime.movie.yaml`, and `examples/anime/anime_context.example.yaml` for local-only anime metadata, canonical Vietnamese names, terms, pronunciation hints, continuity notes, and manual non-story ranges.
- GĐ0 can merge manual/anime context OP/ED/preview ranges into `video_profile.non_story_ranges`; GĐ1 drops only visual gaps that overlap those ranges, while speech remains preserved.
- GĐ2 accepts `review.context_file`, includes it in review cache identity, merges anime glossary entries, and prompts/QA against OP/ED/theme lyrics, preview/recap-only beats, unsupported spoilers, and name drift.
- Anime presets reduce Haar-face reliance (`shots.face_detection=off`, `match.w_face=0.0`) and keep chronology/non-story exclusion strict for GĐ5.

## 2026-07-20 - Quality tooling wave 1

- Added `ruff` and `tach` to the development toolchain for check-only linting and blocking architecture boundary checks.
- Configured `ruff` with critical syntax/name rules first to avoid a repo-wide formatting or lint-cleanup diff.
- Added `tach.toml` desired boundaries for runtime packages, moved shared `shots.json` loading/hash helpers under `common`, and wired release gate to fail on Tach boundary findings.
- Disabled Tach's pytest plugin by default so the existing test suite behavior stays unchanged.
- Deferred `pytest-subprocess` and codebase graph tooling until a concrete subprocess-heavy or one-off architecture exploration need appears.

## 2026-07-11 - GĐ5 opening intra-beat alignment

- Added opt-in `opening_intra_beat_align` for `config.movie.visual.yaml`; stable and Vietnamese presets remain disabled.
- The first eligible non-hook opening beat is split into character-weighted sentence timings over real TTS duration. BGE-M3 scores sentence queries against shot contexts, then monotonic DP selects nondecreasing anchors with a light chronology prior.
- Only confident chunks in the first 30 seconds are replaced. Local fill stays inside the current and next anchor window, uses continuous source without repeat, snaps back to an already-correct baseline anchor when possible, and preserves every untouched placement outside the replacement range.
- QA v9 and HTML now expose sentence text/timeline, raw semantic score, anchor score, source window, selected shots, replacement range, and skip reason. Match algorithm version is now `4`.
- Real `Toan-Tri-Doc-Gia` validation replaced only TL `20.332-40.716s`: shots `51-52` cover Yoo Sang-ah/job status, shot `54` covers design/brand, and shots `55-56` introduce Han Myung-oh with a source-continuous handoff into the unchanged baseline.
- Final G5 invariants: all baseline placements outside the replaced interval remain byte-equivalent; no timeline gap/overlap, short clip, source-order mismatch, or shot-bound violation. Final cached G6 rerender encoded only 3 new clips, stayed `1920x1080`/30fps with `duration_match=true`, and black-frame detection found no black interval in TL `20-43s`.
- Contact sheet `runs/toan-tri-doc-gia.visual-v1/qa_frames/beat-1-21-42.after-intra.jpg` confirms Sang-ah in the job/design section and Han Myung-oh at the manager introduction. Playwright loaded the QA HTML and verified anchors `51`, `54`, `56` plus replacement range `20.332-40.716s`.
- Validation: targeted tests `46 passed`; full `python -m pytest -q` -> `283 passed`; compileall and `git diff --check` completed without code errors. `Ngoai-Vong-Phap-Luat` and `Gang-To-Tai-Xuat` selected no intra-beat overlay, with zero sync gaps/overlaps/short-clip warnings.

## 2026-07-11 - G5 content anchors for wide beats

- Added narration-only beat-to-segment semantic scoring and deterministic timecode cluster selection for source spans at least 4x longer than beat audio.
- Candidate fill, dark fallback, repeat ranges, chronology cursor and drift QA now stay inside selected content intervals; compact beats retain legacy behavior.
- Added `content_anchors=true`, QA/HTML diagnostics and `algorithm_version=3` so stale match/render artifacts rerun automatically.
- Approximate or invalid timecode metadata disables anchors automatically and `film_map.meta.json` participates in the match cache key; strict-timecode runs keep anchors enabled.
- Semantic scorers skip narration-to-segment encoding when anchors are disabled, preserving legacy shot scoring and avoiding unnecessary runtime on approximate-timecode runs.
- Real validation: `Toan-Tri-Doc-Gia` beat 27 selects planning shots `1042-1047`; beat 28 selects battle/reward/revive shots `1089-1092,1126-1128`, with no widen/repeat/overlap and max drift `0.917s`. Beat 23 stays at baseline max drift `11.469s`.
- Acceptance: `Ngoai-Vong-Phap-Luat` keeps 4 high-drift beats and `Gang-To-Tai-Xuat` returns to 4 after the approximate-timecode guard; both keep high-repeat, overlap and short-clip counts at 0.
- Root cause found on `Toan-Tri-Doc-Gia` beats 27-28: shot semantic included the full source transcript, causing unrelated later events and repeated subscribe text to steer footage selection.

## 2026-07-11 - GĐ5 hardening beat thiếu footage

- GĐ4 thêm optional `Shot.unusable_reasons` và feature cache schema v2 để phân biệt `too_dark`, `too_short`, `transition_spike`, `no_frames`; legacy `shots.json` vẫn parse được.
- GĐ5 dùng effective candidate capacity theo `sum(min(max_clip, source_intersection))`, loại intersection ngắn hơn `min_visual_clip`, thử dark-only story shots trong từng window trước khi widen và sửa off-by-one `max_widen`.
- Repeat fallback ưu tiên source ranges chưa dùng, sau đó span overlap thấp nhất; không chọn lại ngay shot liền trước khi còn alternative cùng chronology tier.
- Thêm `allow_dark_fallback=true` vào stable/visual presets, QA/HTML diagnostics, `EdlMeta` counters và `algorithm_version=2`; orchestrator invalidates match/render artifacts cũ.
- Regression thật `Toan-Tri-Doc-Gia` beat 23: `widen=0`, repeat ratio `0`, overlapping repeats `0`, max drift `11.469s` (trước đó widen 3+ cấp, repeat khoảng `0.5`, drift trên `90s`).
- Hai run acceptance không regress: `Ngoai-Vong-Phap-Luat` giảm high-drift beats `5 -> 4`, `Gang-To-Tai-Xuat` giữ `4`; cả hai giữ repeat/overlap/short clips bằng `0`.
- Cached rerender `Toan-Tri-Doc-Gia` chỉ encode lại 14 clips, output H.264 1920x1080/30fps dài `1418.443s`, `duration_match=true`; Playwright review HTML và preview 41s quanh beat 23 không thấy black frame, flash hoặc khựng cut.

## 2026-07-08 — Opening story visual start guard

- Added GĐ5 opening guard to avoid selecting early logo/title/credit visuals when `film_map` identifies a later story visual segment inside the opening source window.
- Used for `Gang-To-Tai-Xuat` where source `0–45s` contains Shoebox/opening credits but beat narration starts at the fish market.


## 2026-07-06 — Vietnamese WhisperX alignment preset

- Updated Vietnamese source preset to use `aligner=whisperx` on CUDA for finer timecodes.
- GĐ1 WhisperX alignment now receives `source_language` so Vietnamese runs load the `vi` align model instead of hardcoded Korean.


## 2026-07-06 — Timecode QA in run summary

- Added `summary.json.timecode_qa` from `film_map.meta.json` so runs clearly show strict vs approximate timecodes.
- Orchestrator warnings now explicitly flag `approximate_timecodes=true` because footage matching can feel less precise until forced alignment is enabled.


Log theo dõi tiến độ dự án `Recap`.

## Mục tiêu dự án

- Dự án mới tại `D:\VibeCoding\Recap`.
- Tận dụng kiến thức, kiến trúc và pattern đã có từ:
  - `D:\VibeCoding\auto_YT`
  - `D:\VibeCoding\RUN_VEO_V1.1`

## Nguyên tắc làm việc

- Code identifiers, function/class names và comments dùng tiếng Anh.
- Trao đổi, giải thích với người dùng bằng tiếng Việt.
- Ưu tiên giải pháp đơn giản, đúng trọng tâm, không over-engineer.
- Thay đổi phải có lý do rõ ràng và gắn với mục tiêu hiện tại.
- Khi thêm feature lớn, cập nhật file này ngay sau khi hoàn tất.

## Context đã đọc từ project tham chiếu

### `auto_YT`

- Kiến trúc chính: Python/PyQt6 app + Playwright worker + Next.js dashboards + Postgres/Drizzle.
- Runtime local:
  - `web`: app `3000`, DB `5434`
  - `web_2`: app `3001`, DB `5435`
  - `web_3`: app `3002`, DB `5433`
- Pattern đáng tái sử dụng:
  - Central path config qua `paths.py`.
  - Account/session JSON trong `data/`.
  - Control server có endpoint start/stop/status.
  - Worker claim job từ DB, ghi heartbeat, update status.
  - Browser automation bằng Playwright với persistent Chrome profile.
  - Lưu conversation URL để tiếp tục phiên làm việc.
  - Dashboard callback có secret để đồng bộ pipeline.
  - Pipeline stage rõ ràng trong `web_3/lib/pipeline`.

### `RUN_VEO_V1.1`

- Kiến trúc chính: Windows-first PyQt desktop app cho Veo/Grok/Gemini automation.
- Entrypoint: `run_veo_4.0.py` bootstrap runtime rồi gọi `qt_ui.ui.main()`.
- Pattern đáng tái sử dụng:
  - `runtime_paths.py`: tách install dir, bundle dir, user data dir; hỗ trợ app frozen/PyInstaller.
  - `runtime_bootstrap.py`: resolve system Chrome hoặc managed Chrome.
  - `License.py`: machine-bound license, encrypted state, heartbeat/offline grace.
  - `SettingsManager`: quản lý settings JSON.
  - QThread workers cho workflow dài.
  - Modular PyQt tabs trong `qt_ui/`.
  - Workflow controller/job service cho pipeline nhiều bước.
  - Prompt planning, render prompt, QC và retry policy trong idea-to-video pipeline.

## Timeline

### 2026-07-02

- Khởi tạo project context cho `Recap`.
- Đọc hiểu hai project tham chiếu:
  - `D:\VibeCoding\auto_YT`
  - `D:\VibeCoding\RUN_VEO_V1.1`
- Xác định các pattern có thể tái sử dụng cho project mới.
- Tạo `PROJECT_LOG.md` để theo dõi tiến độ, quyết định kỹ thuật và next steps.

## Quyết định kỹ thuật

### Chưa quyết định

- `Recap` sẽ là desktop app, web dashboard, worker service hay hybrid.
- Chọn stack chính: Python/PyQt, Next.js, hoặc kết hợp cả hai.
- Có cần database local/Postgres hay chỉ dùng file JSON/SQLite.
- Có cần browser automation persistent profile hay không.
- Có cần license/build EXE như `RUN_VEO_V1.1` hay chỉ dùng nội bộ.

## Việc đã hoàn thành

- [x] Khảo sát project `auto_YT`.
- [x] Khảo sát project `RUN_VEO_V1.1`.
- [x] Lưu context tái sử dụng cho project `Recap`.
- [x] Tạo project log ban đầu.

## Việc tiếp theo

- [ ] Xác định mục tiêu cụ thể của `Recap`.
- [ ] Chọn kiến trúc ban đầu.
- [ ] Scaffold cấu trúc thư mục.
- [ ] Tạo README hướng dẫn chạy project.
- [ ] Tạo config/runtime path chuẩn.
- [ ] Thêm test hoặc smoke check phù hợp sau khi có code đầu tiên.

## Ghi chú cập nhật
### 2026-07-02 — Triển khai full pipeline orchestrator `run.py`

- Đã làm:
  - Tạo `run.py` và package `orchestrator/` để chạy 6 stage bằng một lệnh.
  - Thêm config YAML/JSON một chỗ, `config.example.yaml`, DAG selection, skip/resume/force/dry-run và summary.
  - Thêm validate output sau mỗi stage và test mock cho DAG/skip/force/parallel.
  - Cập nhật README, AGENTS và `.gitignore` cho `runs/`.
- Quyết định:
  - Orchestrator gọi stage qua subprocess để giữ cache/CLI hiện có và tránh coupling nội bộ.
  - GĐ4 chạy song song với GĐ1→GĐ3; GĐ5/GĐ6 chạy sau barrier.
- File chính đã thay đổi:
  - `run.py`
  - `orchestrator/`
  - `config.example.yaml`
  - `pyproject.toml`
  - `tests/`
  - `README.md`
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Triển khai GĐ6 CLI render

- Đã làm:
  - Tạo package `render/` với CLI `python -m render`.
  - Thêm schema `RenderMeta` và helper probe video/audio stream.
  - Thêm frame quantization toàn cục, cache temp clip, cut/normalize, concat và mux voiceover.
  - Cập nhật README và AGENTS cho GĐ6.
- Quyết định:
  - GĐ6 chạy offline bằng ffmpeg/ffprobe, không dùng API và không giữ tiếng gốc.
  - Fit v1 chỉ hỗ trợ `cover`; temp clips được re-encode đồng nhất rồi concat `-c copy`.
- File chính đã thay đổi:
  - `common/schema.py`
  - `common/media.py`
  - `render/`
  - `tests/`
  - `README.md`
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Triển khai GĐ5 CLI match

- Đã làm:
  - Tạo package `match/` với CLI `python -m match`.
  - Thêm schema `EdlPlacement`, `EdlMeta` và `validate_edl` vào `common/schema.py`.
  - Thêm candidate filtering/widening, scoring, greedy fill, timeline assignment và cache `plan.json`.
  - Cập nhật README và AGENTS cho GĐ5.
- Quyết định:
  - GĐ5 chạy thuần JSON/offline, không decode video, không dùng API.
  - Face là soft bonus, không lọc cứng; thiếu footage thì widen trước, repeat sau.
- File chính đã thay đổi:
  - `common/schema.py`
  - `match/`
  - `tests/`
  - `README.md`
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Triển khai GĐ4 CLI shots

- Đã làm:
  - Tạo package `shots/` với CLI `python -m shots`.
  - Thêm schema `Shot`, `ShotsMeta` và `validate_shots` vào `common/schema.py`.
  - Thêm PySceneDetect detection, thumbnail extraction, motion/brightness/face feature computation và cache riêng.
  - Cập nhật README và AGENTS cho GĐ4.
- Quyết định:
  - GĐ4 chạy offline, không dùng API.
  - Face detection v1 dùng OpenCV Haar cascade vì không có DNN model files trong project tham chiếu.
- File chính đã thay đổi:
  - `pyproject.toml`
  - `common/schema.py`
  - `shots/`
  - `tests/`
  - `README.md`
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Triển khai GĐ3 CLI tts

- Đã làm:
  - Tạo package `tts/` với CLI `python -m tts`.
  - Thêm schema `BeatTiming`, `TtsMeta`, manifest cache và validator timing vào `common/schema.py`.
  - Thêm media helpers cho normalize, silence và concat vào `common/media.py`.
  - Thêm provider adapters AI33.PRO và Genmax theo pattern từ `auto_YT`.
  - Thêm cache theo hash narration để tránh render lại beat không đổi.
  - Cập nhật README và AGENTS cho GĐ3.
- Quyết định:
  - GĐ3 dùng AI33 primary + Genmax fallback theo yêu cầu user, thay vì ElevenLabs mặc định trong spec ban đầu.
  - `beats_timing.json` được dựng từ ffprobe duration của audio thật, không dùng ước lượng.
- File chính đã thay đổi:
  - `common/schema.py`
  - `common/media.py`
  - `tts/`
  - `tests/`
  - `README.md`
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Triển khai GĐ2 CLI review

- Đã làm:
  - Tạo package `review/` với CLI `python -m review`.
  - Thêm schema `ReviewBeat`, `ReviewMeta` và validator review script vào `common/schema.py`.
  - Thêm flow outline → narration → QA, cache riêng từng lượt và regenerate beat bị QA flag.
  - Thêm Playwright ChatGPT adapter local dùng persistent profile theo pattern từ `auto_YT`.
  - Cập nhật README, AGENTS và dependency `playwright`.
- Quyết định:
  - GĐ2 là tác vụ LLM nặng nên dùng Playwright browser automation, không dùng paid API cho đường chạy chính.
  - GĐ2 v1 chạy CLI local, chưa dùng DB/job queue.
- File chính đã thay đổi:
  - `pyproject.toml`
  - `README.md`
  - `common/schema.py`
  - `review/`
  - `tests/`
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Thêm nguyên tắc chi phí API

- Đã làm:
  - Ghi rõ nguyên tắc: việc nhẹ/ít tốn chi phí có thể dùng API; việc nặng/nhiều request bắt buộc ưu tiên Playwright worker theo pattern từ `D:\VibeCoding\auto_YT`.
- Quyết định:
  - Không scale tác vụ nặng bằng paid API nếu chưa có lý do kỹ thuật rõ ràng.
  - Khi chi phí GĐ1 tăng cao vì phim dài hoặc nhiều vision/translation request, cần refactor sang worker/browser automation trước khi scale.
- File chính đã thay đổi:
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Triển khai GĐ1 CLI ingest

- Đã làm:
  - Tạo Python package cho GĐ1 với CLI `python -m ingest`.
  - Thêm schema Pydantic cho `film_map.json` và metadata.
  - Thêm cache/resume cho audio, transcript, translation, frame và vision artifacts.
  - Thêm ffmpeg/ffprobe helpers, OpenAI translate/vision client, gap detection và film map builder.
  - Thêm README hướng dẫn cài đặt, chạy CLI và test.
- Quyết định:
  - GĐ1 dùng package `ingest/` thay vì `stage1_ingest/` để CLI ngắn và đúng kế hoạch đã duyệt.
  - Provider v1 là OpenAI, API key qua `OPENAI_API_KEY`.
  - Test ban đầu dùng mock/unit; chưa bắt buộc clip thật.
- File chính đã thay đổi:
  - `pyproject.toml`
  - `README.md`
  - `common/schema.py`
  - `common/media.py`
  - `ingest/`
  - `tests/`
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Thêm quy tắc cập nhật source of truth

- Đã làm:
  - Thêm quy tắc yêu cầu cập nhật `AGENTS.md` khi code thực tế thay đổi khác với công nghệ, kỹ thuật, kiến trúc, data contract hoặc quyết định đã ghi trong file.
- Quyết định:
  - `AGENTS.md` là tài liệu sống và phải luôn khớp với trạng thái kỹ thuật hiện tại của project.
- File chính đã thay đổi:
  - `AGENTS.md`
  - `PROJECT_LOG.md`
### 2026-07-02 — Chuẩn hóa file context cho AI

- Đã làm:
  - Đổi `AGENTS.md` guideline chung thành `CODING_GUIDELINES.md`.
  - Đổi `AGENTS (1).md` project context thành `AGENTS.md`.
  - Thêm header xác nhận `AGENTS.md` là source of truth cho coding agents.
  - Thêm cross-reference từ `CODING_GUIDELINES.md` về `AGENTS.md`.
- Quyết định:
  - `AGENTS.md` luôn là file AI đọc trước để hiểu project, pipeline và data contract.
  - `CODING_GUIDELINES.md` chỉ chứa nguyên tắc coding/communication chung.
- File chính đã thay đổi:
  - `AGENTS.md`
  - `CODING_GUIDELINES.md`
  - `PROJECT_LOG.md`
- Next steps:
  - Tạo `README.md` khi bắt đầu scaffold code.
  - Tạo cấu trúc repo theo contract trong `AGENTS.md`.

Khi hoàn thành một mốc mới, thêm entry theo mẫu:

```md
### YYYY-MM-DD

- Đã làm:
  - ...
- Quyết định:
  - ...
- File chính đã thay đổi:
  - `path/to/file`
- Next steps:
  - ...
```









### 2026-07-02 — Thêm transcript correction theo glossary/tên nhân vật

- Đã làm:
  - Thêm `ingest/correction.py` với glossary JSON/YAML/TXT, replacement deterministic và OpenAI correction adapter mockable.
  - Thêm CLI GĐ1: `--transcript-correction off|glossary|openai`, `--glossary`, `--correction-model`.
  - Thêm cache `transcript_corrected.json` và meta fields cho correction mode/model/warnings.
  - Cho orchestrator/config truyền các option correction xuống GĐ1.
  - Thêm tests cho glossary correction, OpenAI mock correction và orchestrator command.
- Quyết định:
  - Correction chạy sau alignment/QC và trước translation để giữ timecode ổn định nhưng giảm lỗi tên/entity trong `film_map.json`.
  - `glossary` là mặc định khuyến nghị vì gần như không tốn chi phí API; `openai` chỉ dành cho pass nhẹ.

### 2026-07-02 — Smoke test transcript glossary trên audio thật

- Đã làm:
  - Tạo `glossary.example.yaml` với các alias đã quan sát từ audio mẫu: `문지현/문준현 -> 황준현`, các biến thể `최성 FC`.
  - Chạy smoke GĐ1 với `openai-gpt4o-hybrid + whisperx + --transcript-correction glossary` trên `test-audio-recap.MP3`.
  - Output hợp lệ tại `runs/test-audio-ingest-corrected-v2/film_map.json` với `timecode_quality=strict`, `approximate_timecodes=false`, `speech_count=24`.
- Nhận xét chất lượng:
  - Glossary pass sửa được các lỗi nằm trong replacement list mà không đổi timecode/id.
  - Vẫn cần bổ sung glossary theo phim thật vì ASR có thể sinh alias mới như `최송F15`; đã thêm alias này vào glossary mẫu.

### 2026-07-02 — Smoke test MP4 thật `test-recap.mp4`

- Đã làm:
  - Test `C:\Users\HulkBeoti\Downloads\test-recap.mp4` duration `402.217s`, H.264 1080p30 + AAC audio.
  - GĐ1 pass với `openai-gpt4o-hybrid + whisperx + glossary`, sinh `runs/test-recap-video/film_map.json`.
  - GĐ4 ban đầu lỗi do PySceneDetect runtime không expose `VideoManager` ở root; đã thêm compatibility path `open_video` + fallback legacy.
  - GĐ4 pass sau patch, sinh `169` shots, `167` usable thumbnails/features.
- Cần theo dõi:
  - Segment đầu bị warning non-Korean CJK/Japanese; cần thêm policy skip/filter intro nếu phim thật có opening song/credit.
  - OpenCV runtime hiện là `cv2 5.0.0` và không có `CascadeClassifier`, nên face detection fallback về zero face metrics; nếu cần face bonus thật, cài OpenCV 4.x headless đúng constraint.

### 2026-07-02 — Thêm filter intro non-Korean cho GĐ1

- Đã làm:
  - Thêm `--drop-non-korean-intro-s` mặc định `30s` để bỏ segment CJK/Japanese không phải Korean trong intro/opening/credit.
  - Cho orchestrator/config truyền option này xuống GĐ1.
  - Thêm unit tests cho filter và command wiring.
- Lý do:
  - Smoke test `test-recap.mp4` phát hiện segment đầu là Japanese/opening song, gây warning và làm bẩn `film_map`/review.

### 2026-07-02 — Validate lại GĐ1 sau intro language filter

- Đã chạy lại `test-recap.mp4` với `--drop-non-korean-intro-s 30`.
- Kết quả: segment Japanese/opening gần `8.529s` được drop khỏi speech; `film_map` bắt đầu bằng visual gap rồi speech Korean tại `123.564s`.
- Output smoke: `runs/test-recap-video-filtered/film_map.json` với `speech_count=26`, `visual_count=7`, `timecode_quality=strict`.
- Cần cân nhắc tiếp: visual gap đầu phim dài `0–123.564s`; nếu review cần nhiều chi tiết intro/race footage hơn, nên thêm option split long visual gaps hoặc shot-aware visual summaries.

### 2026-07-02 — Thêm split visual gap dài cho GĐ1

- Đã làm:
  - Thêm `--max-visual-gap-s` mặc định `20s` để chia silent/visual gap dài trước vision.
  - Cho orchestrator/config truyền option này xuống GĐ1.
  - Thêm tests cho split gap và command wiring.
- Lý do:
  - Sau khi filter opening song, `test-recap.mp4` có visual gap đầu `0–123.564s`, quá thô cho GĐ2/GĐ5.

### 2026-07-02 — Validate GĐ1 split visual gaps trên `test-recap.mp4`

- Đã chạy lại GĐ1 với `--max-visual-gap-s 20` và `--max-vision-frames 20`.
- Kết quả: đầu phim không còn visual gap `0–123.564s`; đã split thành các visual segments `0–20`, `20–40`, `40–60`, `60–80`, `80–100`, `100–120`, `120–123.564`.
- Output smoke: `runs/test-recap-video-split-visual/film_map.json` với `visual_count=20`, `speech_count=27`, `max_visual_gap_s=20`.
- Ghi chú: vision cap chọn `20/21` split gaps; nếu cần mô tả mọi visual chunk, tăng `--max-vision-frames` tương ứng.

### 2026-07-02 — Smoke test GĐ2 review trên `test-recap.mp4`

- Đã làm:
  - Cài runtime `playwright` + Chromium cho môi trường Python hiện tại.
  - Chạy GĐ2 thật bằng ChatGPT Playwright profile từ `D:\VibeCoding\auto_YT\data\chrome_user_data\PROFILE_GPT_1`.
  - Input: `runs/test-recap-video-split-visual/film_map.json`.
  - Output: `runs/test-recap-video-split-visual/review_script.json` và `review_script.meta.json`.
- Kết quả:
  - `beats=7`, `coverage_pct≈0.915`, `n_qa_iterations=1`, `char_budget=1991`, `est_total_chars=2013`.
  - Cache GĐ2 gồm `outline.json`, `narration.json`, `qa.json`, `revisions/narration-1.json`, `revisions/qa-1.json`.
- Cần theo dõi:
  - Tên/entity tiếng Việt/Latin trong narration còn chưa nhất quán (`Choi Seong/Choi Seon`), nên GĐ2 cần nhận glossary canonical mạnh hơn hoặc post-QA consistency check.

### 2026-07-02 — Thêm GĐ2 narration consistency pass

- Đã làm:
  - Thêm `review/consistency.py` để chuẩn hóa alias tên/entity từ glossary trong narration.
  - GĐ2 chạy consistency pass sau narration và sau mỗi regeneration QA, trước khi derive `review_script.json`.
  - Thêm cache `narration_consistent.json` và meta `consistency_warnings`.
  - Thêm unit tests cho alias như `Choi Seon/Sung -> Choi Seong`, `Hwang Junhyun -> Hwang Jun-hyun`.
- Lý do:
  - Smoke GĐ2 trên `test-recap.mp4` phát hiện narration dùng lẫn `Choi Seong/Choi Seon`.

### 2026-07-02 — Validate GĐ2 consistency pass bằng cache smoke

- Đã chạy lại GĐ2 trên cache `test-recap-video-split-visual` với `--max-qa-iterations 0` để không gọi ChatGPT thêm.
- Output kiểm tra: `runs/test-recap-video-split-visual/review_script_consistent.json`.
- Kết quả: narration dùng canonical `Hwang Jun-hyun` và `Choi Seong`; cache hit `outline.json`, `narration.json`, `narration_consistent.json`, `qa.json`.
- Lưu ý: chạy lại với QA iteration cũ có thể trigger regeneration qua ChatGPT và bị timeout streaming; khi chỉ cần validate deterministic consistency, dùng `--max-qa-iterations 0`.

### 2026-07-02 — Thêm GĐ2 per-video ChatGPT session management

- Đã làm:
  - Thêm `review/session.py` và `chat_session_meta.json` để lưu/khôi phục ChatGPT conversation URL cho từng video/run.
  - Thêm CLI GĐ2: `--chat-session-policy auto|new|resume`, `--chat-session-meta`, `--chat-title`.
  - Mở rộng Playwright adapter nhận `initial_url` và expose `current_url` sau run.
  - Cho orchestrator/config truyền các option session xuống GĐ2.
  - Thêm unit tests cho session policy và command wiring.
- Quyết định:
  - Metadata không lưu prompt/nội dung ChatGPT; chỉ lưu URL/profile/title/path để điều hướng đúng conversation.

### 2026-07-02 — Smoke test GĐ3 AI33/VBee TTS thật

- Đã làm:
  - Đối chiếu AI33 docs và `auto_YT`: vá adapter để nhận status `doing`, submit response `task_id|id`, và tải CDN bằng `User-Agent` để tránh HTTP 403.
  - Kiểm tra AI33 `/v1/health-check` OK và `/v1/credits` còn credits.
  - Chạy GĐ3 thật với voice `vbee_hn_female_ngochuyen_full_24k-st`, provider mode `ai33`, concurrency `2`.
  - Output: `runs/test-recap-video-split-visual/voiceover.mp3`, `beats_timing.json`, `tts_meta.json`.
- Kết quả:
  - `7` beat audio, provider `ai33`, total voiceover khoảng `117.48s`, real_ratio khoảng `0.292` so với phim `402.217s`.
  - Rerun không `--force` hit cache đủ `audio/0.mp3` đến `audio/6.mp3`, không cần gọi API lại.
- Lưu ý:
  - Lần chạy đầu trước khi vá downloader đã tạo 3 task VBee nhỏ nhưng không tải được do CDN 403; sau vá đã chạy thành công.

### 2026-07-02 — Smoke test GĐ5/GĐ6 tạo recap đầu tiên

- Đã làm:
  - Chạy GĐ5 match từ `review_script_consistent.json`, `beats_timing.json`, `shots.json` và sinh `edl.json`.
  - Phát hiện GĐ5 chưa hỗ trợ `inter_beat_pause_s` từ GĐ3; đã vá để đọc `tts_meta.json`, infer pause khi thiếu meta, và chèn pause filler placements để EDL kín timeline.
  - Chạy GĐ6 render từ `edl.json`, `voiceover.mp3`, `test-recap.mp4` và sinh `recap.mp4`.
  - Điều chỉnh render duration tolerance thực tế để tránh false negative do ffmpeg rounding nhỏ.
- Kết quả:
  - Output cuối: `runs/test-recap-video-split-visual/recap.mp4`.
  - `edl.meta.json`: `n_placements=52`, `coverage_ok=true`, warning chỉ là `6` pause filler placements.
  - `render.meta.json`: `1920x1080`, `30fps`, H.264 + AAC, `duration_match=true`, no warnings.
  - Full tests sau vá: `105 passed`.

### 2026-07-03 — QA fix: loại intro 2 phút đầu khỏi recap footage

- User QA:
  - Video là đoạn đầu tập 1, khoảng 2 phút đầu là intro/opening chỉ có hình ảnh, không voice/story chính.
  - Recap cũ tại khoảng `12–21s` lấy hình VIU/intro nên không liên quan narration.
  - Voice rõ, nhưng footage các đoạn khác còn khó sát narration.
- Đã làm:
  - Thêm GĐ1 `--drop-visual-before-s` để không đưa visual intro vào `film_map`.
  - Rerun GĐ1 với `--drop-visual-before-s 120`, tái dụng cache ASR/translation cũ để giảm API.
  - Rerun GĐ4 với `--skip-intro 120`, shot library còn `120` shots, `min_src_in` trong EDL mới là `120.4`.
  - Rerun GĐ2/GĐ3/GĐ5/GĐ6 và tạo bản mới: `runs/test-recap-video-no-intro/recap.mp4`.
  - QA frame mới tại `13s` và `21s` không còn logo/footage intro; bắt đầu từ cảnh đường đua/nhân vật.
- Kết quả mới:
  - `recap.mp4` duration khoảng `110.86s`, 1080p30 H.264 + AAC.
  - `render.meta.json`: `duration_match=true`, no warnings.
- Cần theo dõi:
  - Source video có phụ đề Việt lớn sẵn ở một số đoạn; nếu muốn output sạch hơn cần thêm crop/blur subtitle region hoặc chọn source không hard-sub.
  - Footage vẫn có thể chưa sát narration vì GĐ5 scoring còn semantic yếu; bước sau nên cải thiện match bằng keyword/segment-window scoring và face detection runtime.

### 2026-07-03 ? GD5 Phase 1 semantic matching + edl.qa.json

- Da lam:
  - Them `match/semantic.py` de build context tu `review_script.json` + optional `film_map.json` va tinh TF-IDF/cosine offline cho tung cap beat-shot.
  - Them `match/qa.py` de sinh `edl.qa.json`, gom selected shots, semantic score, motion/brightness/face/reuse va warning `low semantic match`.
  - CLI `python -m match` co them `--film-map`, `--output-qa`, `--semantic-mode off|tfidf`, `--w-semantic`, `--min-semantic-score`.
  - Orchestrator/config mac dinh truyen `film_map.json`, bat `semantic_mode: tfidf`, va ghi `edl.qa.json` trong run-dir.
  - Cache GD5 include hash `film_map.json` va config semantic.
- Ghi chu ky thuat:
  - Semantic chi la soft bonus, khong hard filter; khong dung API/ChatGPT/embedding model nang o Phase 1.
  - `edl.qa.json` la artifact debug, khong phai input bat buoc cua GD6.
- Validation:
  - Targeted tests: `pytest tests/test_match_cli.py tests/test_match_scoring.py tests/test_match_semantic.py tests/test_orchestrator_runner.py -q` -> 14 passed.

### 2026-07-03 ? GD5 Phase 2 multilingual embedding

- Da lam:
  - Them adapter semantic `off|tfidf|bge-m3`, default orchestrator dung `BAAI/bge-m3` local embedding; CLI package van default `off`.
  - Them optional deps `semantic-embed` gom `torch` va `sentence-transformers`; thieu deps khi chay `bge-m3` se fail-fast voi huong dan cai.
  - Them cache embedding theo hash `{model, device, text}` trong `--semantic-cache-dir`; rerun chi encode text moi.
  - Mo rong `edl.qa.json` voi `semantic_provider`, `semantic_model`, `semantic_device`, `semantic_cache_hits`, va per-shot `semantic_rank`.
  - Orchestrator/config bat `semantic_mode: bge-m3`, `w_semantic: 0.45`, `min_semantic_score: 0.22`.
- Ghi chu:
  - Phase 2 van offline/local, khong dung API/ChatGPT; `edl.json` khong doi contract.
- Validation:
  - `pytest -q` -> 116 passed.
  - Smoke tren `runs/test-recap-video-no-intro`: `semantic_provider=bge-m3`, `semantic_model=BAAI/bge-m3`, `semantic_device=cuda`, `min_src_in=120.4`, `duration_match=true`.
  - Rerun GD5 voi `--force` xac nhan embedding cache hit 129 entries.

### 2026-07-03 ? GD2 style preset + readability QA

- Da lam:
  - Them style preset `viral-recap-vi` va sample sach `examples/style/viral_recap_vi.cleaned.txt`.
  - Them `review/style.py` de build style guide va check readability/TTS-friendly.
  - Prompt outline/narration/regenerate nhan style guide; khong dung raw `content.text` lam runtime sample.
  - GD2 tu rewrite beat bi loi cau qua dai, thieu dau cau, hoac run-on sentence; giu nguyen beat id/source span.
  - Meta review them style preset/strength/sample path, style QA report, rewrite count va readability warnings.
  - Orchestrator/config bat style preset/readability QA mac dinh.
- Validation:
  - Targeted tests: `pytest tests/test_review_cli.py tests/test_review_style.py tests/test_orchestrator_runner.py -q` -> 12 passed.
  - Full suite: `pytest -q` -> 120 passed.

### 2026-07-04 — E2E phim lẻ thật: DemThanhDoiSanQuy

- Input: `C:\Users\HulkBeoti\Downloads\DemThanhDoiSanQuy.mp4`, duration `5503.456s` (~91m43s).
- Run dir: `runs/dem-thanh-doi-san-quy`.
- Kết quả: pipeline GĐ1→GĐ6 chạy xong, output `runs/dem-thanh-doi-san-quy/recap.mp4`.
- Output final: `1920x1080`, `30fps`, H.264, dung lượng khoảng `515 MB`, duration video `1390.929s`, audio `1390.930s`, `duration_match=true`.
- Counts: `film_map=273`, `review_beats=40`, `shots=1272`, `edl=442`; TTS `24701` chars, `real_ratio=0.2527`.
- Ghi chú runtime:
  - GĐ2 dùng ChatGPT `PROFILE_GPT_1` + session mới từ `auto_YT`; stale session cookie gây modal `expired-session`, cần dùng cookie mới hoặc profile đã login không bị lock.
  - GĐ2 phim dài cần `reply_timeout_s=900`; review mất khoảng `1382s` do narration + QA/regenerate.
  - GĐ3 AI33/VBee chạy ổn với 40 beats, không warning.
  - GĐ4 vẫn warning face detection disabled vì `cv2` thiếu `CascadeClassifier`.
  - GĐ6 pad video-only từ `1389.865s` lên audio `1390.930s`; final sync đạt.
- Bài học:
  - Phim lẻ nên có config/movie preset riêng (`target_ratio` khoảng `0.22–0.28` nếu muốn gọn).
  - Timecode approximate từ ASR chunked vẫn là rủi ro chính; cần alignment/QC tốt hơn nếu footage chưa sát narration.
  - Runtime profile/session ChatGPT cần logic rõ: profile lock, fresh session file, và message lỗi dễ hiểu.


### 2026-07-05 — GĐ0 Video Profile / intro detection plan implemented

- Thêm GĐ0 `python -m preflight` để sinh `video_profile.json` và detect `non_story_ranges` theo từng video.
- Bỏ tư duy cutoff cứng `120s` khỏi default; manual cutoff chỉ còn debug override.
- GĐ1/GĐ4/GĐ5 đọc `video_profile.json`: bỏ visual gap non-story, gắn `Shot.is_story=false`, và hard-exclude trong matching.
- Default classifier là `heuristic` an toàn; `openclip` là optional local classifier qua group `video-profile`.

### 2026-07-05 — Smoke test GĐ0 trên DemThanhDoiSanQuy

- Cài/runtime optional `open-clip-torch` local để chạy `python -m preflight --classifier openclip`.
- Preflight detect intro/opening tự động: `0.0–185.0s`, confidence `0.917`, reasons `opening credits`, `title card`, `intercut_opening_sequence`.
- Cập nhật detector để nhận intro/opening xen kẽ cảnh phim thật: không chỉ dựa prefix liên tục, mà chấp nhận nhiều frame non-story confidence cao rồi kết thúc bằng story run ổn định.
- Smoke artifact `runs/dem-thanh-doi-san-quy`: `shots.meta.json n_non_story=11`, `edl.meta.json n_intro_excluded=11`, `edl.qa.json selected_from_non_story=false`.
- EDL mới có `min_src_in=186.353` và `intro placements=0`; render lại `recap.mp4`, `duration_match=true`.
- Regression: `pytest -q` -> `126 passed`.

### 2026-07-05 — GĐ5 QA Review HTML + GĐ4 profile cache re-apply

- Thêm GĐ5 `edl.review.html` + `edl.review/` để review trực quan từng beat: narration, source window, selected thumbnails, semantic rank/score, motion/brightness/face/reuse, `is_story`, `exclude_reason`, warnings.
- `python -m match` có thêm `--output-review-html`, `--review-asset-dir`, `--review-thumbs-per-beat`, `--no-review-html`; orchestrator mặc định ghi artifact này trong run-dir.
- Tối ưu GĐ4 cache: `detection.json` và `features.json` không còn phụ thuộc `video_profile.json`; profile marking tách riêng vào `profile_marking.json`.
- Thêm `shots/profile.py` và CLI `--profile-only` để debug re-apply `video_profile` từ cache, tránh re-detect/recompute phim dài khi chỉ đổi intro/non-story ranges.
- Cập nhật `README.md`, `AGENTS.md`, `config.example.yaml`; thêm tests cho profile marking và review HTML.

### 2026-07-05 - Movie intro/sync default correction

- Disabled default `micro_beats` in G2/orchestrator/config after real smoke testing showed whole-film splitting can make audio run ahead of visuals.
- Kept G0 preflight as the per-video intro check: hard-exclude only when `video_profile.non_story_ranges` exists with sufficient confidence; uncertain intro keeps footage.
- Next fix direction for the 0:30-1:39 issue is localized G5 opening ordered/diversity fill, not a hard cutoff and not whole-film splitting.

### 2026-07-05 - Movie-first story map and visual intent

- Added G1.5 `storymap` CLI with `story_map.json`, meta, and QA artifacts built from `film_map.json` plus optional `video_profile.json`.
- G2 now accepts `--story-map`, includes story context in movie prompts, and writes backward-compatible `review_script.intent.json` with story section, visual intent, and chronology mode per beat.
- G5 now accepts `--review-intent`/`--story-map` and supports `--opening-ordered-fill` so opening matching prefers source chronology before score.
- Orchestrator DAG now includes `storymap` between `ingest` and `review`; `shots` still runs in parallel with the ingest/story/review/TTS chain.
- Regression suite: `pytest -q` -> 154 passed.

### 2026-07-06 - G5/G6 sync QA report

- Added `edl.sync.qa.json` generation in G5 to inspect beat-level sync without rerendering or changing the required EDL contract.
- Report includes per-beat timing deltas, timeline gaps/overlaps, source-order mismatch, reuse ratio, and placement-outside-timing warnings.
- Orchestrator now treats `edl.sync.qa.json` as a match output so reruns recreate it automatically.

### 2026-07-06 - G5 movie chronological-first mapping

- Added G5 `match_strategy=chronological|hybrid|semantic`; movie defaults now use `chronological` to prioritize source timecode/chronology over semantic/story/intent score.
- Lowered movie default `w_semantic` to `0.15` and added `chronology_weight`, `max_source_drift_s`, and `ordered_fill_by_audio_progress` config wiring.
- Extended `edl.qa.json` and `edl.review.html` with `expected_src_position`, `source_drift_s`, `chronology_score`, plus `high source drift` / `semantic overrode chronology` warnings.
- Rationale: fix perceived audio/visual mismatch caused by selecting semantically related footage from before/after the narration's expected source position, without using global audio delay or hardcoded intro cutoffs.

### 2026-07-06 - Stable movie preset locked

- Added `config.movie.stable.yaml` as the current known-good movie preset after real-video validation.
- Preset locks movie behavior to `storymap`, `hook_mode=setup`, `target_ratio=auto`, G5 `match_strategy=chronological`, `w_semantic=0.15`, and G6 `audio_delay_s=0.0`.
- Guidance: use this preset as the baseline for the next movie smoke test before tuning new per-video parameters.

### 2026-07-06 - Vietnamese source video preset

- Added G1 `source_language=vi` and `translate_mode=none` so Vietnamese source videos skip KO→EN translation and keep transcript text directly in `film_map.json`.
- Added `config.vi.stable.yaml` for Vietnamese movie/video smoke tests, based on the stable movie preset with OpenAI chunked ASR and no translation.
- Fixed G1 force cache cleanup to remove transcript/alignment/chunk artifacts when rerunning with a different language mode.


### 2026-07-08 - G?3 Vietnamese TTS text normalization

- Added deterministic Vietnamese TTS text normalization before provider submit, without changing `review_script.json`.
- G?3 now writes `tts_script.json` and `tts_normalization_report.json`; `tts_meta.json` records normalization mode, lexicon path, changed count, and warnings.
- Default `vi` keeps lowercase Vietnamese `ai` untouched while normalizing clear acronyms like `AI`, `A.I.`, `ChatGPT`, `TTS`, plus common symbols/units.
- Orchestrator/config now pass TTS normalization settings; added example pronunciation lexicon and tests.


### 2026-07-08 - Cost-aware backend policy

- Added orchestrator `quality_mode`, `text_llm_backend`, and `api_budget_guard` policy resolution.
- Runs now write `cost_policy.json` and `cost_summary.json`; dry-run prints policy/summary before commands.
- Added deterministic G?3 `tts_pronunciation_qa.json` and optional lexicon candidate output before paid TTS synthesize.
- `low_cost` uses local-first ASR and disables OpenAI vision by default; `balanced` keeps quality preset while text QA stays Playwright-first.


### 2026-07-08 - Auto low-OpenAI Vietnamese fallback presets

- Added `config.vi.low_openai.yaml` for local-first Vietnamese runs with OpenAI blocked by default.
- Added `config.vi.balanced.auto.yaml` for auto 100% local-first runs that fallback to OpenAI hybrid ASR only when G?1 timecode QA fails.
- Orchestrator now writes `fallback_plan.json` / `fallback_summary.json` and updates `cost_summary.json` with fallback possible/triggered flags.
- Fallback forces downstream selected stages after rerunning G?1 so stale story/review/TTS/match/render artifacts are not reused.

### 2026-07-10 - GĐ4.5 visual index + GĐ5 visual rerank v1

- Added optional `python -m visual_index` stage to build `shot_visual_index.json` plus keyframe/vector sidecars from `film.mp4` + `shots.json`.
- Added optional `visual-index` dependency group and `config.movie.visual.yaml`; default/stable configs keep visual index disabled.
- Extended `review_script.intent.json` with optional visual query/cue fields while keeping `review_script.json` unchanged.
- Added GĐ5 `--visual-index`, `--visual-mode off|rerank`, `--w-visual`, `--visual-cache-dir`, and `edl.visual.qa.json`.
- Visual score is a soft rerank inside the existing time-anchored candidate/widen flow; chronology remains the primary prior and missing visual index falls back to text-only matching.
- Targeted validation: `python -m pytest tests/test_visual_index.py tests/test_match_visual.py tests/test_orchestrator_graph.py tests/test_orchestrator_runner.py tests/test_match_scoring.py tests/test_match_semantic.py tests/test_match_cli.py tests/test_match_review_html.py tests/test_review_intent.py -q` -> 40 passed.
- Full validation: `python -m pytest -q` -> 198 passed.

### 2026-07-10 - GĐ1 local ASR long-video smoke fix

- While smoke testing `ngoai-vong-phap-luat.mp4`, fixed Vietnamese/offline ingest so `translate_mode=none` + `max_vision_frames=0` no longer requires `OPENAI_API_KEY`.
- Local `faster-whisper` now passes `source_language` into Whisper and chunks long audio into `work/ingest/local_asr_chunks` to avoid whole-film FFT memory spikes on ~2h videos.
- Targeted validation: `python -m pytest tests/test_cli.py tests/test_ingest_asr_cli.py tests/test_ingest_asr.py tests/test_ingest_whisperx.py -q` -> 29 passed.

### 2026-07-11 - Ngoai vong phap luat visual smoke

- Ran `ngoai-vong-phap-luat.mp4` through Vietnamese local ingest + ChatGPT Playwright review using `runs/_configs/ngoai-vong-phap-luat.vi.visual.yaml`.
- GĐ1 completed with local chunked `faster-whisper` + `whisperx`; GĐ2 Playwright completed `review_script.json` and `review_script.intent.json`.
- GĐ3 real AI33 TTS completed after runtime key was provided; final `voiceover.mp3` and real `beats_timing.json` were regenerated.
- GĐ4 PySceneDetect on the full 1080p 1h55m video was too slow for smoke testing, so generated fixed-window `shots.json` over review source windows and documented it in `shots.smoke.note.txt`.
- GĐ4.5 visual index completed with `google/siglip2-base-patch16-384` on CUDA: 1297 shots/keyframes, sidecar embeddings, no visual-index warnings.
- GĐ5 visual rerank completed with real TTS timing and wrote `edl.json`, `edl.qa.json`, `edl.sync.qa.json`, `edl.visual.qa.json`, and `edl.review.html`; `visual_enabled=true`, 40 beats, 442 placements.
- GĐ6 render completed: `recap.mp4` is 1920x1080 H.264, 1263.267s video / 1263.270s audio, `duration_match=true`.
- Playwright localhost QA opened `edl.review.html` and `recap.preview.html`; browser video metadata loaded at 1920x1080 / 1263.267s and preview screenshot was nonblank.
- Full validation after final smoke: `python -m pytest` -> 200 passed.

### 2026-07-11 - GĐ4 production shot library for Ngoai vong phap luat

- Added GĐ4 `--detector ffmpeg-scene` using ffmpeg scene score for long-video offline shot detection; PySceneDetect remains the default path.
- Added GĐ4 `--max-shot-len` to split very long detected scenes into shorter virtual shots for GĐ5 while keeping the `shots.json` contract unchanged.
- Updated `config.movie.visual.yaml` and the local run config to use `ffmpeg-scene` with `scene_threshold=0.3`, `scene_scale_width=640`, and `max_shot_len=8`.
- Reran `ngoai-vong-phap-luat.mp4` from GĐ4 through GĐ6 with production shots: 1164 shots, 1114 usable, 1164 visual-index entries, 462 EDL placements.
- GĐ5 warnings dropped from the coarse real-shot run's 30 warnings to 10 warnings; large `could not fill` / high-repeat warnings were removed except normal opening-order and pause-filler notes.
- Final render stayed duration-matched at 1920x1080 H.264, 1263.270s video/audio; Playwright loaded `edl.review.html` with 307 QA images and no broken images, and loaded `recap.preview.html` video metadata.
- Full validation: `python -m pytest` -> 203 passed.

### 2026-07-11 - GĐ4 batch frame sampling

- Added optional GĐ4 `--frame-sampling per-shot|batch`; default stays `per-shot`, while `batch` opens the video once, samples frames in timeline order, and reuses sampled frames for feature computation plus thumbnails.
- Updated GĐ4 feature cache key/meta, orchestrator config/command wiring, README/AGENTS, and `config.movie.visual.yaml` to enable `frame_sampling: batch` for long-movie visual runs.
- Smoke on `ngoai-vong-phap-luat.mp4`: `ffmpeg-scene + max_shot_len=8 + frame_sampling=batch` wrote 1164 shots and 1164 thumbnails; full detect+feature run took 422.68s, and cached-detection face-on feature/profile rerun took 211.9s.
- Validation: `python -m pytest tests/test_shots_features.py tests/test_shots_cli.py tests/test_orchestrator_runner.py -q` -> 22 passed; `python -m pytest -q` -> 207 passed.

### 2026-07-11 - GD5 anti-flash visual clip guard

- Added GĐ5 `--min-visual-clip` / `match.min_visual_clip` default `0.6s` to avoid rendered flash cuts from ultra-short EDL placements.
- Short inter-beat pause gaps are now absorbed into the previous placement instead of creating a separate 0.15s pause filler clip; short fragments inside a beat are coalesced into adjacent visuals.
- Added long-placement splitting after coalescing so every final placement stays `<= --max-clip` while preserving continuous source/shot spans.
- `edl.qa.json` and `edl.sync.qa.json` now report placement duration and `short_clip` warnings when clips fall under the configured threshold.
- Reran `runs/ngoai-vong-phap-luat.visual-v2` from GĐ5 through GĐ6: placements changed from 464 original to 397 final, min clip `0.613s`, max clip `5.000s`, no timeline gaps/overlaps, no sync QA warnings, render `duration_match=true`.
- Browser localhost QA loaded `edl.review.html` with 296 images and 0 broken images; contact sheet around TL `47.8-49.6s` no longer shows the old 0.055s/0.15s flash placement.
- Validation: `python -m pytest -q` -> 212 passed.

### 2026-07-11 - Visual Index v1.1 correctness and match hardening

- Added film/shots/config/preprocessing identity, SigLIP calibration parameters, and SHA-256 checksums for keyframe plus pooled embedding sidecars.
- Visual Index validation now allows non-story supersets but requires every G5 candidate to match shot timecodes and have finite vectors with the declared dimension; legacy v1.0 indexes rebuild/fallback.
- Visual queries now use Vietnamese word-boundary intent detection, compact deterministic VI/EN text, fixed 64-token preprocessing, deduplicated query encoding, CUDA FP16, and NumPy matrix scoring.
- Corrected visual scoring to combine query weights on the same keyframe before selecting the shot maximum; QA reports raw cosine, calibrated probability, combined score, drift tier, selected keyframe, and candidate-window alternatives.
- Corrected chronology tier ordering so all inside-drift candidates precede outside-drift candidates, and diversity selection cannot jump tiers. Source cursor starts at the beat anchor rather than the widened-window edge.
- Hardened anti-flash/source bounds: underfilled beats no longer extend the last source clip; source-bounded fillers close timeline gaps and every final placement is validated against its shot.
- Match cache fingerprints actual visual sidecars. Orchestrator invalidation now propagates to selected downstream stages when an upstream artifact is stale or corrupt.
- Added `python -m match.calibrate_visual` for a labeled two-video golden set with NDCG@5/top-1 optimization and non-regression constraints.
- Added local ASR chunk overlap, atomic per-chunk transcript cache, boundary dedupe, and source/model cache validation.
- Hardened G6 fallback: dynamic full-padding duration and pre-mux duration validation for both tail and legacy paths.

### 2026-07-11 - GD6 tail-padding render optimization

- Replaced the normal full-video `tpad` re-encode with a frame-locked tail freeze-frame clip encoded for only `ceil(shortage_s * fps)` frames, then appended with concat demuxer `-c copy`.
- Kept the previous full-video padding path as a fallback when tail extraction/encoding/concat raises an ffmpeg media error.
- Added custom concat list filenames plus unit/CLI coverage for frame rounding, tail ffmpeg commands, tolerance bypass, audio delay, and legacy fallback.
- Validation: `python -m pytest tests/test_render.py tests/test_render_cli.py -q` -> 18 passed; `python -m pytest -q` -> 219 passed.
- Real cached render smoke on `runs/ngoai-vong-phap-luat.visual-v2`: shortage `1.524s` became 46 tail frames; all 397 temp clips were cache hits and concat + tail pad + mux completed in `43.433s`.
- Final output stayed `1920x1080`, H.264/AAC, `30fps`, `1263.270s`, `duration_match=true`; visual checks at `1261.3s`, `1261.9s`, `1262.5s`, and `1263.1s` showed the expected freeze-frame tail with no black frame.

### 2026-07-11 - Visual hardening two-movie acceptance

- Completed Visual Index v1.1 real validation on `ngoai-vong-phap-luat.visual-v2` (30fps source workflow) and `gang-to-tai-xuat-vi-align` (23.976fps source, rendered at 30fps).
- Tightened deterministic intent after visual review: generic `secret`/story-section labels no longer force reveal/location queries, while visible verbs such as `chống trả`, `khống chế`, and `đập tan` correctly classify climax fights as action.
- Hand-labeled four representative beats across both movies and ran `python -m match.calibrate_visual`; `w_visual=0.15` won with NDCG@5 `0.9341` and acceptable top-1 `1.0`, versus NDCG@5 `0.8880` at `0.20`.
- Final G5 invariants: first movie `323` placements, second movie `427`; both have zero source-bound violations, zero timeline gaps/overlaps, minimum clip `0.600s`, and maximum clip `5.000s`.
- Fixed sync QA float/pause accounting so exact-threshold clips and 150ms pauses absorbed into either adjacent beat do not create false warnings. Final `edl.sync.qa.json` warning counts are empty for both movies.
- Final renders: first movie `1263.270s` with tail pad from `1262.660s` (`461.4s` render); second movie `1518.034s` with tail pad from `1516.578s` (`602.5s` render). Both are H.264/AAC, `1920x1080`, `30fps`, `duration_match=true`, with nonblack matching tail frames.
- Final validation: `python -m pytest -q` -> `251 passed`; `python -m compileall -q ...` and `git diff --check` completed without code errors.

### 2026-07-11 - Toan Tri Doc Gia visual E2E

- Ran `Toan-Tri-Doc-Gia.mp4` end to end with Vietnamese local Faster Whisper + WhisperX, ChatGPT Playwright review, AI33 TTS, production ffmpeg-scene shots, SigLIP2 Visual Index, BGE-M3 matching, and G6 render.
- AI33 returned a transient HTTP 502 after 7/29 beats. Added retry/backoff for transient HTTP/network failures and incremental per-beat TTS manifest persistence; resumed the seven completed files and finished all 29 beats with concurrency reduced to 1 for this long run.
- G4 produced 1,187 shots (1,096 usable). G4.5 indexed 2,374 keyframes and wrote 3,561 keyframe/pooled sidecars in 264.7s. G5 produced 353 placements for a 1,418.462s voiceover.
- EDL QA found one 0.15s pause filler where slowing only the previous clip would exceed the 10% limit. G5 now distributes a short pause across both adjacent placements when their combined slowdown capacity is sufficient.
- Final invariants: zero timeline gaps/overlaps, zero shot-bound violations, minimum clip `0.600s`, maximum clip `5.000s`; sync QA only retains the known high-reuse warning for beat 23.
- Final render is H.264/AAC, `1920x1080`, approximately `30fps`, `1418.443s`, `duration_match=true`, with a 21-frame nonblack freeze tail. Cached rerender encoded only 3 changed clips.
- Playwright reviewed the HTML opening, action, warning-heavy beat 23, climax, and ending; thumbnails matched the narrated subject, while beat 23 remains the weakest section because it widened three times and reached repeat ratio `0.500`.
- Validation: targeted TTS/match tests passed; full `python -m pytest -q` -> `254 passed`.

### 2026-07-12 - Ba Mat Lat Keo Korean E2E

- Ran the Korean visual preset on `Ba-Mat-Lat-Keo.mp4`; G0, strict Faster Whisper + WhisperX ingest, 200-frame vision, G2 ChatGPT Playwright review, G4, SigLIP2 Visual Index, BGE-M3 match, and G6 completed.
- G3 exposed a direct socket `TimeoutError` during AI33 submit. Extended the production HTTP retry/backoff path to cover socket timeouts and added a regression test. AI33 still timed out for a tiny live smoke request, so this run used a gitignored OpenAI TTS fallback to produce 23 cached beats and a `2173.204s` voiceover.
- G4 produced 1,332 shots; Visual Index completed in `259.442s`; G5 produced 528 placements in `69.694s` with zero reuse, zero widen, zero timeline gaps/overlaps, and one `0.117s` sync warning at the beat 1/2 boundary.
- G6 completed in `628.209s`; output is H.264/AAC, `1920x1080`, `30fps`, `2173.204s`, `duration_match=true`, with a `1.034s` nonblack freeze tail.
- Playwright loaded all 296 QA thumbnails with zero broken images and sought the rendered MP4 through a range-capable localhost player. Confirmed a black opening interval at `0.30-3.33s` and an ending mismatch: `2092-2120s` uses an unrelated Superman/arrest scene, while the final phone-home source at `7198-7202s` is never selected.
- Validation: targeted TTS provider tests -> `7 passed`; full `python -m pytest -q` -> `284 passed`.
- G5 algorithm v5 generalized the opt-in sentence alignment to high-drift long beats without touching beats that already have content-anchor plans. Beat 22 now follows monotonic election, three-billion-won, action, and phone-home blocks; max QA drift dropped from `46.081s` to `0.019s` with no repeat, overlap, source-order mismatch, or sub-0.6s clip.
- Added visual-preset `hook_min_brightness=0.10`; beat 0 replaces dark shot 9 with brighter chronological shot 10, removing the measured `0.30-3.33s` black opening.
- Final forced G6 rerender completed in `605.936s`: H.264/AAC, `1920x1080`, `30fps`, `2173.204s`, `duration_match=true`, with a nonblack `1.136s` freeze tail.
- Playwright verified visible opening footage at `1.0s`, the election at `2092.3s`, the final action sequence at `2124.3-2144.3s`, and phone-home footage at `2169.3s`; the old Superman scene is gone. Native end-credit frames remain interleaved with the movie's post-credit action source.
- Final HTML audit loaded `296/296` thumbnails with zero broken images and no browser console errors. Full validation: `python -m pytest -q` -> `290 passed`; opening blackdetect reported no black interval.

### 2026-07-12 - GĐ4/GĐ5 end-credit guard

- Added backward-compatible `Shot.is_end_credit` / `credit_like_score` plus a deterministic OpenCV tail classifier. It samples only the final 600 seconds, detects blank or credit-only frames, and preserves post-credit scenes with a substantial story-image region.
- Added `end_credit_marking.json` as a separate GĐ4 cache. Tail sampling now seeks directly to the first requested frame instead of decoding from frame zero; changing guard settings does not invalidate shot detection/features.
- GĐ5 algorithm v6 hard-excludes marked credits before semantic/visual scoring, anchors, dark fallback, repeat, and pause filler. Visual preset enables the guard; stable/default presets remain off.
- Real GĐ4 acceptance marked 24 shots in `Ba-Mat-Lat-Keo`, 40 in `Toan-Tri-Doc-Gia`, 0 in `Ngoai-Vong-Phap-Luat`, and 11 in `Gang-To-Tai-Xuat`; no previously selected shot was falsely removed in the three regression runs.
- `Ba-Mat-Lat-Keo` rebuilt Visual Index in `270.162s`, GĐ5 in `42.824s`, and GĐ6 in `614.427s`. The final EDL has 534 placements, excludes all 24 marked shots, keeps repeat at zero, minimum clip `0.601s`, and beat-22 max drift `8.554s`.
- Playwright verified `2107.3s` now shows the money scene instead of a credit-only frame, while `2124.3s` preserves the action scene with credit overlay. HTML loaded `296/296` thumbnails with no console errors; render is `1920x1080`, `30fps`, `2173.204s`, `duration_match=true`.
- Validation: targeted suites -> `85 passed`; full `python -m pytest -q` -> `298 passed`; compileall and `git diff --check` completed without code errors.

### 2026-07-12 - Local editable packaging hardening

- Replaced setuptools flat-layout auto-discovery with an explicit runtime package allowlist and included `run.py` as a py-module, preventing local artifact/build directories from being treated as packages or dirtying git status.
- Added `movie-visual` as the deduplicated dependency union for WhisperX, BGE-M3, and SigLIP2; OpenCLIP remains opt-in through `video-profile`.
- Updated install guidance and added static packaging regression tests for package discovery, exclusions, and dependency composition.
- Validation: editable metadata dry-run succeeded; wheel build/import and `ingest`/`match`/`visual_index` help smokes passed; wheel contained all 12 required runtime roots and no excluded roots; full `python -m pytest -q` -> `300 passed`; compileall and `git diff --check` passed.

### 2026-07-12 - Production movie preset and resilient TTS runtime

- Added a Korean movie production preset using CUDA Faster Whisper + WhisperX, SigLIP2, BGE-M3, End-Credit Guard, opening intra-beat alignment, and the accepted 1080p render settings.
- Extended TTS provider mode with OpenAI and changed auto selection to AI33 → configured Genmax → OpenAI, skipping providers without usable credentials instead of requiring every key.
- TTS cache/manifest/meta now track the actual provider/model/voice and provider-chain fingerprint; optional diagnostics report provider counts and fallback beats while legacy metadata remains valid.
- Added production-only dependency/CUDA preflight plus cost-summary provider availability without exposing credentials.
- Live smoke succeeded for AI33/VBee (`2.482s`) and OpenAI `gpt-4o-mini-tts/coral` (`2.256s`); both outputs were valid non-empty MP3 files under `work/tts-live-smoke`.
- Validation: targeted TTS/orchestrator suites passed; full `python -m pytest -q` -> `316 passed`; production dependency/CUDA preflight, editable metadata, compileall, and `git diff --check` passed.
- Genmax live integration reused the `auto_YT` contract and voice `VU16byTywsWv5JpI8rbc`. Initial Python submit hit Cloudflare `403 error 1010`; adding `User-Agent: Mozilla/5.0` to JSON requests fixed it, and the rerun produced a valid `3.318s` MP3.

### 2026-07-12 - GĐ0 → GĐ1 and review cache integrity

- Connected orchestrator preflight output to GĐ1 through `--video-profile`; GĐ1 now suppresses only non-story visual gaps while preserving speech.
- Added film/config/cache identity to GĐ0 and selective GĐ1 manifest keys for audio, transcript, correction, translation, and vision. Legacy/missing/corrupt caches rebuild once; changed profile or vision config keeps ASR/translation cache.
- Split aligned transcript from correction output so glossary/model changes reuse ASR. Manifest keys are written atomically only after successful artifact writes.
- Added content-hash integrity to film-map/story-map/review metadata and orchestrator skip validation. Upstream invalidation reruns downstream without clearing stage caches unless the user explicitly forces them.
- Replaced partial GĐ2 style invalidation with one review input manifest covering every generated artifact. ChatGPT `auto` sessions start fresh when core input changes; explicit `resume` warns and continues.
- Validation includes selective invalidation, legacy/corrupt artifact recovery, profile-only vision invalidation, review cache cleanup, session rollover, and orchestrator propagation tests; full `python -m pytest -q` -> `333 passed`, compileall/diff check and production dry-run passed.

### 2026-07-12 - Release candidate gate before v1.0.0

- Added a single Windows PowerShell release gate for secret/history scanning, tests, compileall, editable metadata, wheel build/content/install/import, CLI help, production dry-run, and optional real-media cache smoke.
- Added Windows/Python 3.11 GitHub Actions with read-only repository permission, full history checkout, no secrets, no browser install, and no GPU extras.
- Added a no-API 30-second GĐ0/GĐ1 smoke using manual transcript. Subprocesses remove OpenAI/AI33/Genmax keys and assert unchanged reuse, profile-only vision invalidation, glossary-only downstream invalidation, and full rebuild after film identity change.
- The first real-media smoke exposed GĐ0 seeking a frame at exact EOF when clip duration equaled `max_intro_s`; frame sampling now stops before EOF and has regression coverage.
- Release artifacts are written under `work/release-gate`; project version remains `0.1.0` until CI and a clean local media gate pass for the release commit.
- Validation: full `python -m pytest -q` -> `343 passed`; CI-mode gate passed wheel/import/CLI/dry-run checks; `Ba-Mat-Lat-Keo.mp4` media gate passed all 33 cache assertions on a 30-second clip with no API environment available.
- The first GitHub Actions run exposed a test-only dependency leak: semantic device coverage imported Torch even though the offline CI contract intentionally excludes GPU extras. The test now mocks both missing-Torch and CUDA-unavailable states; the no-Torch suite passes with `344 passed`.

### 2026-07-12 - v1.0.0 release

- Bumped the package version from `0.1.0` to `1.0.0` and added `RELEASE_NOTES.md`.
- Confirmed the GitHub Release Gate passed for commit `3327fa8`, with `main` synchronized to `origin/main` before the release commit.
- Re-ran the clean local media gate on commit `3327fa8`: secret scan found zero issues, all `344` tests passed, packaging/CLI/dry-run checks passed, and media smoke passed all `33` cache assertions without `-AllowDirty`.

### 2026-07-13 - Review browser timeout hardening and opt-in API fallback

- Fixed two ChatGPT Playwright races: the client now waits for a new assistant message before treating streaming as complete, and text-stability polling has a bounded deadline.
- Added regression coverage for delayed assistant creation and stable-text collection.
- Added opt-in `review.openai_fallback_model`: Playwright remains primary, but one proven browser failure activates an OpenAI circuit breaker for the remaining GĐ2 requests.
- The fallback reads `OPENAI_API_KEY`, retries transient failures, logs model/token usage, and writes `work/review/openai_usage.json`.

### 2026-07-13 - Toan Tri Doc Gia Playwright-first E2E rerun

- Completed the E2E rerun for `Toan-Tri-Doc-Gia.mp4`; Playwright remained the primary GĐ2 backend, while the opt-in OpenAI circuit breaker handled only the remaining revision/QA calls after repeated browser timeouts.
- OpenAI fallback usage: `gpt-4.1-mini`, 18 requests, 140,132 input tokens, and 7,128 output tokens. TTS remained AI33; OpenAI TTS was not used.
- Final GĐ2 QA passed with zero issues at 24,246 characters versus the 24,392-character target.
- Hardened GĐ5 intra-beat splicing so replacement boundaries preserve the minimum visual clip length instead of leaving tiny baseline fragments; regression coverage was added.
- Final EDL has 391 placements, no timeline gaps/overlaps, and 52.641s maximum source drift. Intra-beat alignment ran on beats 1, 10, 11, 13, 14, and 15; 12 beats still carry high-drift warnings and beat 1 retains a chronology mismatch warning.
- Final render is H.264 1920x1080 at 30fps with AAC stereo, duration 1307.791s, and `duration_match=true`. Playwright QA loaded all 138 EDL thumbnails and four representative 1920x1080 frames without broken images.
- Validation: full `python -m pytest -q` -> `350 passed`; compileall and `git diff --check` passed.

### 2026-07-13 - v1.0.1 patch release

- Bumped the package version from `1.0.0` to `1.0.1` and prepended patch release notes while preserving the historical v1.0.0 notes.
- The patch includes Playwright response-race and bounded-wait fixes, opt-in OpenAI review circuit-breaker/usage reporting, historical fallback reporting across partial reruns, and minimum-length-safe GĐ5 intra-beat splicing.
- Stage JSON contracts remain unchanged; OpenAI review fallback remains disabled by default.
- Tag `v1.0.0` is immutable and remains attached to its original release commit; `v1.0.1` may be tagged only after the clean local media gate and GitHub Release Gate pass for the intended release commit.

### 2026-07-13 - Playwright-first backend policy lock

- Locked GĐ2 to `chatgpt_playwright` as the only primary text backend; legacy direct `openai_api` and `off` configurations are rejected.
- Added bounded Playwright retry/recovery policy: two attempts by default, a 60-second same-response recovery window, and no duplicate prompt submission after submit is confirmed.
- Restricted OpenAI review fallback to classified retry-exhausted browser failures, explicit fallback configuration, an allowing budget guard, and a runtime API key. OpenAI initialization remains lazy.
- Extended fallback reporting to distinguish configured/allowed/blocked/triggered state and record Playwright attempts, failure reason/code, model, and token usage without changing stage JSON contracts.
- Clarified that timestamped ASR, vision, TTS, and media use local or dedicated providers; paid ASR auto-fallback requires a severe classified timecode/alignment failure rather than approximate metadata alone.
- Locked every GĐ2 runtime/preset to `D:\VibeCoding\auto_YT\data\chrome_user_data\PROFILE_GPT_1`; direct review execution rejects any other ChatGPT profile path.
- Live canonical-profile smoke completed outline, narration, and QA on a 24-segment film map in one new ChatGPT conversation; output validated with 5 beats and `coverage_pct=0.7917`.
- The smoke process had no `OPENAI_API_KEY` while fallback remained configured. `openai_usage.json` recorded `triggered=false`, `request_count=0`, `playwright_attempts=1`, and no browser error. QA was intentionally audit-only (`max_qa_iterations=0`), so this validates runtime/session routing rather than final narration quality.
- Validation: targeted Playwright/fallback/orchestrator suites passed; full `python -m pytest -q` -> `383 passed`; review CLI help, compileall, production dry-run, live canonical-profile smoke, and `git diff --check` passed.

### 2026-07-13 - Full production G2 QA rewrite run

- Ran G2 against the full `Toan-Tri-Doc-Gia` film map with production QA rewriting enabled and the canonical Playwright profile. The dedicated ChatGPT conversation is `https://chatgpt.com/c/6a545601-2a18-83ec-a32d-178f7e2d354b`.
- Produced 18 validated beats at `runs/toan-tri-doc-gia-gd2-production-qa-20260713/review_script.json`; coverage is `0.8841`, above the required `0.85`, and deterministic opening/readability checks passed with no readability warnings.
- QA rewriting reduced the report from 14 issues to 2, then 3, then 1 after three rewrite iterations. Final model QA still flags beat 0 as an unclear movie opening, although the deterministic opening check passes and the beat names the protagonist, train setting, TLS123 warning, 7 PM deadline, and imminent catastrophe.
- Final narration is 27,055 characters versus a 24,392-character budget (`10.9%` over). Beats 6, 10, and 8 are the only beats above 2,000 characters, at 2,450, 2,402, and 2,200 characters respectively.
- Playwright completed outline, narration, and initial QA. A revision response failed to appear after the primary wait and same-response recovery, so the classified `response_not_started` failure exhausted two Playwright attempts and correctly activated the configured OpenAI circuit breaker.
- OpenAI fallback used `gpt-4.1-mini` for 12 requests: 126,954 input tokens and 3,615 output tokens. Usage and trigger details are recorded in `work/review/openai_usage.json`; no API request occurred before the classified Playwright failure.

### 2026-07-13 - Targeted G2 production cleanup

- Cleaned beat 0 and shortened beats 6, 8, and 10 in a separate preserved run at `runs/toan-tri-doc-gia-gd2-production-qa-cleanup-20260713`.
- The cleanup exposed a resume race: the prompt box could appear before existing conversation history, causing a previously loaded assistant message to be mistaken for the new response. Playwright now waits for resumed history to stabilize before counting assistant messages; regression coverage was added.
- The canonical Playwright request received no new response after the full 900-second wait plus 60-second same-response recovery. Only then did the persisted circuit breaker activate `gpt-4.1-mini` for the remaining cleanup and exact-artifact QA requests.
- Final narration has 18 beats and 24,530 characters versus the 24,392-character budget (`0.57%` over). Beat lengths are 421 for beat 0, 1,465 for beat 6, 1,507 for beat 8, and 1,436 for beat 10.
- Final exact-artifact QA passed with zero issues. Coverage remains `0.8841`; schema, review intents, deterministic opening coherence, and readability all pass.
- Cleanup fallback totals: 6 requests, 108,604 input tokens, and 2,433 output tokens. Full validation: `python -m pytest -q` -> `384 passed`; compileall and `git diff --check` passed.

### 2026-07-13 - Cleanup narration G3-G6 production rerun

- Promoted the QA-passed cleanup narration into `runs/toan-tri-doc-gia-v1-no-openai` and preserved the previous downstream artifacts under `backups/downstream-before-cleanup-20260713-111715`.
- AI33 initially returned `HTTP 429: Task polling temporarily busy` at concurrency 3 and again at concurrency 1. Fixed AI33/Genmax polling so exhausted transient HTTP/network retries continue polling the same provider task until its deadline instead of failing the whole beat; regression coverage was added.
- G3 then completed with AI33 only and no provider fallback. The new 18-beat voiceover is `1324.105s`, with 24,533 normalized TTS characters and no TTS warnings.
- G5 rebuilt with BGE-M3 on CUDA, chronological matching, content anchors disabled, and opening intra-beat alignment enabled. The EDL has 394 placements, zero gaps/overlaps, zero reuse/widen/capacity exhaustion, and clip lengths within `0.600-5.000s`; source-order mismatch warnings improved from five beats to three.
- G6 encoded 334 changed temp clips, reused 60 cached clips, concatenated 394 placements, and tail-padded 37 frames. Final output is H.264/AAC, `1920x1080`, `30fps`, stereo `48kHz`, `1324.092s`, `duration_match=true`, and 633,622,046 bytes.
- ffprobe validation passed; sampled opening and tail frames are both visible/nonblack. Orchestrator resume recognized G3/G5/G6 as valid and refreshed `summary.json` without rerunning them.
- Validation: TTS provider suites -> `16 passed`; full `python -m pytest -q` -> `386 passed`; compileall and `git diff --check` passed.
- Playwright visual QA used a local byte-range video server and sampled 20 timestamps across the opening, ending, cleaned beats 6/8/10, and warning beats 2/11/15. Every seek reached the requested timestamp at `readyState=4`, with no media error or browser console error.
- Opening and ending frames are visible/nonblack. Beats 2, 11, and 15 remain visually coherent with their narration despite G5 source-order warnings; beats 6, 8, and 10 match the cleaned narration. Detailed evidence is in `video.cleanup.qa.json` and `qa-cleanup-browser/`.
- Local listening QA transcribed beats 2/6/8/10/11/15 with Faster Whisper `large-v3` on CUDA and checked long silence with ffmpeg. No beat is truncated, no silence interval exceeds 0.8s, and no leading/trailing silence was detected.
- No-autojunk transcript similarity is `0.9692-0.9885` and word recall is `0.9444-0.9881`. Beat 10 is recognized as `50.000 xu`; foreign character names remain intelligible enough for ASR to map to the intended name, with expected spelling variation. Evidence is in `tts.key_beats.qa.json`; no OpenAI API was used.

### 2026-07-13 - v1.0.2 patch release

- Bumped the package version from `1.0.1` to `1.0.2` and prepended release notes while preserving the historical `v1.0.0` and `v1.0.1` notes.
- The patch locks every browser-suitable review path to Playwright-first with the canonical persistent profile, classified retry/recovery, lazy gated OpenAI fallback, and complete fallback-state reporting.
- Fixed resumed ChatGPT history stabilization so stale assistant messages cannot satisfy a new request, and hardened AI33/Genmax polling so transient request exhaustion does not abandon an active provider task before its deadline.
- Stage JSON contracts remain unchanged. ASR, vision, TTS, and media remain local/provider-first, with paid fallback limited by each stage policy.
- Tags `v1.0.0` and `v1.0.1` are immutable; `v1.0.2` may be tagged only after the clean local media gate and GitHub Release Gate pass for the release commit.

### 2026-07-30 - Anime Season Enhanced Post-Production V1

- Added the opt-in `config.anime.series.vieneu.enhanced.yaml` preset. Existing presets remain legacy voiceover-only; global `run.py` is unchanged.
- Added `series-v3-dynamic-anime` season matching with event-aware 1.5-4.0s clip ranges, round-robin shot residuals, adjacent/contiguous source avoidance, and explicit QA fallbacks.
- Added the offline `postprocess` stage and shared schemas for deterministic reframing, grading, 2.35 masks, transition ramps, guarded freeze frames, local music/SFX planning, overrides, attribution, cache metadata and QA.
- Enhanced render now accepts paired `--edit-plan`/`--audio-assets`, applies frame-locked effects, keeps video and audio caches separate, ducks music below delayed voiceover, loudness-normalizes the master, maps no source audio, and rejects output unless ffprobe reports exactly one audio stream.
- Series orchestration, stage fingerprints, resume/force-final, enhanced preflight, local UI DAG/artifacts/readiness/delivery QA, packaging allowlists, Tach boundaries, CLI help/import smoke and release media gate were updated for the new stage.
- Added local manifest/override examples and `scripts.enhanced_render_smoke`. The 4-second smoke passed at 1920x1080/30fps with 120 frames, one audio stream, source-tone suppression `-70.519 dB`, nonblack/no-flash frames, measurable zoom growth, and reduced freeze-frame motion.
- Validation: `python -m pytest -q` -> `643 passed`; Ruff, Tach, compileall, `git diff --check`, frontend `15` tests, TypeScript, ESLint and Vite build all passed. The dirty-worktree release gate also passed secret scan, wheel content/install/import, CLI help and production dry-run with media smoke skipped; the enhanced FFmpeg smoke was run separately and passed all 17 assertions.

### 2026-08-06 - Enhanced master audio locked to 48 kHz

- First real enhanced season render (Tensei S01, 12 episodes) delivered `2539.08s` at 1920x1080/30fps with one audio stream, but the output AAC stream was `96000 Hz` instead of the pipeline's 48 kHz convention.
- Root cause: single-pass `loudnorm` resamples internally, so the music-bed and master-mix filter graphs left `loudnorm` at its own rate even though `aresample=48000` ran earlier in the chain. The AAC encoder then wrote that rate. The SFX bed, which has no `loudnorm`, stayed at 48 kHz and confirmed the diagnosis.
- Fixed by resampling back to 48 kHz immediately after `loudnorm` in both `build_music_bed` and `build_master_mix`.
- Bumped the audio cache identities to `music-v2` and `master-v2`. Without the bump, an existing run would silently reuse its 96 kHz beds and the fix would not reach the output.
- Regression coverage asserts `aresample=48000` appears after `loudnorm` in both the music and master filter chains.
- Validation: `python -m pytest -q` -> `693 passed`; Ruff, Tach and compileall passed. `scripts.enhanced_render_smoke` passed all 17 assertions with output `aac,48000,2`. The Tensei season was re-rendered in `224s` because the 971 video temp clips stayed cached and only the audio beds rebuilt; the new master is `aac,48000,2`, `duration_match=true`, one audio stream, identical loudness (`mean -15.3 dB`, `max -2.5 dB`) and identical sampled frame luma.

### 2026-08-06 - Chapter-opening speed ramps and whoosh cues

- The first real enhanced season render produced `n_speed_ramp=0` and `whoosh_count=0`: the ramp fired only for bridge/transition events or beats spanning more than one episode, and `episode_arc_chaptered` scripts produce neither. All three whoosh assets were dead weight because whoosh cues are emitted only where a ramp exists.
- Measured on the 84-beat Tensei season: 0 multi-episode beats, 11 chapter boundaries. The beat before each boundary is `climax`/`reveal` at importance `1.0`, which doctrine excludes from auto ramp and which already carries push-in plus freeze plus impact. The beat that opens each chapter is `setup` at importance `0.53-0.65` with no freeze.
- Speed ramp is now also eligible for the beat opening each episode chapter, matching the existing semantics that the ramp sits on the beat's last placement and accelerates into what follows. `_beat_role` is unchanged, so grade and mood stay the same.
- Added a `freeze_conflict` skip so a placement that already carries a freeze never receives a ramp on the same frames.
- Bumped `ALGORITHM_VERSION` to `anime-postprocess-v2` and the series stage identity to `series-postprocess-v2`. The series fingerprint does not include the planner algorithm version, so without that second bump the orchestrator would skip the stage and the change would never execute.
- Validation: `python -m pytest -q` -> `694 passed`; Ruff and Tach passed.
