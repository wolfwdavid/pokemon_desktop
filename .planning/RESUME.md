# Resume Pokémon Desktop

**Paused:** 2026-05-24
**Where we are:** Project initialization is complete. Roadmap is written but **not user-approved** — the next live action is to review it and approve (or adjust).

---

## You are here

```
✓ PROJECT.md         (committed) — scope, constraints, key decisions, anti-features
✓ config.json        (committed) — interactive mode, coarse granularity, parallel, opus inherit
✓ research/STACK.md      (committed) — versions live-verified via gh api 2026-05-24
✓ research/FEATURES.md   (committed) — 5 table-stakes categories, 14 differentiators, 21 anti-features
✓ research/ARCHITECTURE.md (committed) — 12 components, EventSource seam, hybrid SwiftUI+AppDelegate
✓ research/PITFALLS.md   (committed) — 14 pitfalls + mitigations
✓ research/SUMMARY.md    (committed) — single source of truth; resolves 3 conflicts
✓ REQUIREMENTS.md    (committed; traceability 44/44) — 7 categories, mapped 1:1 to phases
► ROADMAP.md         (committed but UNAPPROVED) — 5 phases, you were about to review
○ CLAUDE.md          (not yet generated)
○ Phase 1 plan       (not started)
```

The roadmap **was committed** so the GitHub remote has a complete snapshot — but you never explicitly approved it. Review it before kicking off Phase 1; adjustments are still cheap.

## Decisions locked (don't re-litigate)

- **Stack:** Native Swift 5.9+ + AppKit `NSPanel` + SwiftUI `MenuBarExtra` (hybrid via `@NSApplicationDelegateAdaptor`); CALayer GIF sprites; ~50 LOC verlet rope
- **Window level:** `.screenSaver` (sits above fullscreen apps)
- **macOS minimum:** 13+ with `CVDisplayLink` fallback behind `AnimationTicker` protocol
- **OAuth library:** `AppAuth-iOS` 2.0+ + `GTMAppAuth` 5.0+ + `GoogleAPIClientForREST_Calendar` 5.3+
- **Scheduling:** single rolling `DispatchSourceTimer` (NEVER `UNUserNotificationCenter` — Focus mode kills it)
- **OAuth phase position:** serial AFTER visual mechanic (Phase 3, not Phase 1) — `FakeEventSource` seam exists specifically to enable this
- **Distribution:** ad-hoc sign + `xattr -dr com.apple.quarantine` workaround (no $99/yr Apple dev account needed)
- **Dev split:** Claude writes Swift on Windows; user builds/tests on Mac

## Open decisions still to make

| Where | Decision | Default if not flagged |
|---|---|---|
| PROJECT.md Key Decisions | Verlet rope: roll-own vs library? | Roll-own (~50 LOC) |
| PROJECT.md Key Decisions | Sprite source: vendor ~10 GIFs vs sprite sheets? | Vendor GIFs from vscode-pokemon |
| PROJECT.md Key Decisions | OAuth UX in popover vs separate prefs window? | In popover (no prefs window v1) |
| SUMMARY.md flagged | Pokémon cry sound (anti-feature)? | Stay anti-feature; revisit only if asked |

## To resume — copy-paste these commands

```bash
cd C:\Users\Mkaru\repos\macbook_app\pokemon
git pull                          # in case anything moved on remote
git log --oneline                 # confirm last commit hash
```

Then in Claude Code:

```
# Step 1 — review the roadmap and either approve or request changes
cat .planning/ROADMAP.md

# Step 2a — if approved, generate CLAUDE.md and move to phase 1 planning
node ~/.claude/get-shit-done/bin/gsd-tools.cjs generate-claude-md
/gsd:plan-phase 1

# Step 2b — if you want to adjust, re-spawn the roadmapper:
# tell Claude what to change; it will edit .planning/ROADMAP.md
```

**Recommendation for Phase 1 planning:** consider `/gsd:research-phase 1` first — the research SUMMARY.md flagged Phase 1 as needing live-Mac verification of `NSPanel` + `.fullScreenAuxiliary` + `.screenSaver` behavior on your specific macOS version (and Stage Manager interaction). Five minutes on the Mac saves a Phase 1 re-plan.

## Where the artifacts live

| File | Path |
|---|---|
| Project context | `.planning/PROJECT.md` |
| Config | `.planning/config.json` |
| Research bundle | `.planning/research/` (STACK + FEATURES + ARCHITECTURE + PITFALLS + SUMMARY) |
| Requirements + traceability | `.planning/REQUIREMENTS.md` |
| Roadmap | `.planning/ROADMAP.md` |
| State | `.planning/STATE.md` |
| Inspiration frames (gitignored) | `.reel_frames/` |

## Reel reference (the source of truth for "what does it look like")

The inspiration is Tom Boutin's "quakpit" reel. Frames are extracted to `.reel_frames/frame_00.jpg` through `frame_07.jpg` (gitignored — local-only). The defining visual is a pink airplane crossing macOS screen pulling a rope-physics banner "Meeting with Andrew in 5 min". Swap airplane → Pokémon, keep everything else.

Original video: `C:\Users\Mkaru\Downloads\small vibe coded project 🌸Inspired by tom boutin's quakpit on x ✨.mp4`

## GitHub remote

```
origin → https://github.com/wolfwdavid/pokemon_desktop
```

`pokemon/` is its own standalone git repo (initialized 2026-05-24 during pause). The parent `C:\Users\Mkaru\repos\` directory has an unrelated git tree which has had its `wolfwdavid/pokemon_desktop` remote stripped to prevent accidental cross-pushes — touching it is up to you.

Initial commit on the standalone pokemon repo bundles: PROJECT.md + config.json + 5 research docs + REQUIREMENTS.md + ROADMAP.md + STATE.md + RESUME.md + .gitignore. Pushed to `origin/master`.

---

*If anything below this line is stale on resume, trust the actual files and update this doc.*
