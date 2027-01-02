# Legacy Documentation

Historical documents from the upstream project ([gmoyle/Spindle](https://github.com/gmoyle/Spindle)),
frozen at the fork point — upstream `master` @ `8571dcd`, December 2026 — plus
snapshots of documents whose content was **restructured** into the new
`docs/` layout rather than moved.

These files are **not maintained**. Links *within* them reflect the original
repository-root layout and are intentionally left as-is; filenames were
preserved on purpose so those internal cross-links keep working. For anything
current, start at [the docs home](../README.md).

## Session & sprint reports

| File | What it is |
|---|---|
| `SESSION_SUMMARY.md` | Phase 1 Sprint 1 development session summary (Jan 2026) |
| `SPRINT1_COMPLETION.md` | 4K/UHD detection & resolution analysis — completion report |
| `SPRINT2_COMPLETION.md` | HD DVD support — completion report |
| `SPRINT3_COMPLETION.md` | AV1 & VP9 codec enhancement — completion report |
| `QUICK_START.md` | Phase 1 testing quick start (the `run_phase1_tests.sh` era) |

## Planning (superseded by [docs/roadmap.md](../roadmap.md))

| File | What it is |
|---|---|
| `PHASES_PLAN.md` | v1.3–2.0 phase plan |
| `PHASE1_DETAILED_PLAN.md` | Phase 1 sprint-by-sprint plan |
| `PHASE1_TRACKING.md` | Phase 1 progress checklist |
| `DEVELOPMENT_ACTION_PLAN.md` | Prioritized action plan, prototype → production |
| `PHASE2_SMART_QUEUE.md` | Phase 2 Task 1: smart queue management |
| `PHASE2_AUTO_DISC_DETECTION.md` | Phase 2 Task 2: auto-disc detection |
| `PHASE2_INTELLIGENT_TITLE_SELECTION.md` | Phase 2 Task 3: intelligent title selection |
| `PHASE2_SCRIPT_SYSTEM_INTEGRATION.md` | Phase 2 Task 4: pre/post script system |

## Completion reports & analyses

| File | What it is |
|---|---|
| `ANALYSIS_COMPLETION_SUMMARY.md` | Umbrella summary of the four analyses below |
| `PROJECT_ANALYSIS_AND_IMPROVEMENTS.md` | Early project analysis & improvement plan |
| `TECHNICAL_ISSUES_DETAILED.md` | Code-review findings (v1.x era) |
| `TEST_COVERAGE_ANALYSIS.md` | Test coverage analysis (277 tests, v1.x era) |
| `BUILD_AND_FEATURE_ANALYSIS.md` | v1.3.0 build/feature snapshot |
| `DECRYPTION_INTEGRATION_COMPLETE.md` | libdvdcss/libaacs integration report |
| `DISTRIBUTION_COMPLETE.md` | Distribution pipeline setup report |
| `ICON_INTEGRATION_SUMMARY.md` | App icon design integration report |

## Superseded feature & design notes

| File | What it is |
|---|---|
| `SETTINGS_EXPANSION.md` | v1.x settings-window expansion — contradicted by the later settings audit (those controls were removed); audit now at [arc42 §11](../arc42/11-risks-and-technical-debt/settings-audit.md) |
| `HD_DVD_FEATURES.md` | v1.3-era HD DVD feature list |
| `DIALOG_TIMEOUT_IMPLEMENTATION.md` | Dialog-timeout design note; the concept lives on as XCTest dialog suppression (arc42 §08) |

## Upstream-author & distribution documents

| File | What it is |
|---|---|
| `WARP_AI_EXPERIMENT.md` | The upstream author's account of building AutoRip2MKV-Mac with Warp 2.0 |
| `FIRST_TIME_DEVELOPER_SETUP.md` | First-time Apple Developer onboarding, written for the upstream author |
| `CREDENTIALS_SETUP.md` | Apple credentials / `.env` setup snapshot; the release procedure lands in `CONTRIBUTING.md` |
| `DISTRIBUTION_GUIDE.md` | The superseded `distribute.sh` pipeline manual; current deployment view: [arc42 §07](../arc42/07-deployment-view.md) |
| `FFMPEG_BUNDLING.md` | FFmpeg bundling plan — releases don't bundle FFmpeg; the resolution chain is in [arc42 §07](../arc42/07-deployment-view.md) |

## Restructured snapshots

| File | Where its content went |
|---|---|
| `WIKI_USER_GUIDE.md` | Upstream v2.1 user guide — split across the [Diátaxis quadrants](../README.md) in January 2027; preserved here as the pre-fork snapshot |
