# State: Pokémon Desktop

**Initialized:** 2026-05-24
**Last updated:** 2026-05-24

## Project Reference

**What this is:** A macOS menu-bar app — five minutes before any Google Calendar event, a Pokémon sprite drags a verlet-rope banner across the user's entire screen, over every window and every Space.

**Core value:** Calendar meetings are impossible to miss because a Pokémon physically flies across your screen 5 minutes before each one, carrying a readable banner.

**Current focus:** Roadmap complete — awaiting `/gsd:plan-phase 1` to begin Phase 1 (Shell + Overlay Panel).

**Repo:** `https://github.com/wolfwdavid/pokemon_desktop`
**Local path:** `C:\Users\Mkaru\repos\macbook_app\pokemon` (Windows dev) ↔ Mac for builds.

## Current Position

**Phase:** 0 (pre-Phase-1 — roadmap done, plans not yet drafted)
**Plan:** None
**Status:** Ready to plan Phase 1
**Progress:** Roadmap [DONE] → Plan Phase 1 [NEXT] → Build Phase 1 → ...

```
[████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 1/5 phases initiated (0/5 complete)
```

## Performance Metrics

| Metric | Target | Current |
|--------|--------|---------|
| Fly-by duration | ~3 seconds | — (not built) |
| Fly-by frame rate | 60 fps | — (not built) |
| Idle CPU | ~0% | — (not built) |
| Fly-by CPU | <2% | — (not built) |
| Click-through invariant | 100% (never blocks) | — (not built) |
| Sleep/wake trigger reliability | Fires within 5s of wake | — (not built) |
| Memory leaks over 8h | Zero growth | — (not built) |

## Accumulated Context

### Decisions Locked (from PROJECT.md + research)

- **Stack:** Native Swift + AppKit + SwiftUI; macOS 13+ minimum.
- **NSPanel level:** `.screenSaver` (Resolved Conflict #1 — above menu bar AND fullscreen apps).
- **AnimationTicker:** `NSView.displayLink` on macOS 14+, `CVDisplayLink` fallback on macOS 13 (Resolved Conflict #2).
- **Phase order:** OAuth comes AFTER visual mechanic — serial, not parallel (Resolved Conflict #3 — single-builder focus).
- **Rope physics:** Hand-rolled verlet, ~50 LOC, 10–12 segments, 15 constraint iterations, 0.99 damping.
- **Scheduling:** Single rolling `DispatchSourceTimer`, NEVER `UNUserNotificationCenter` (Focus mode would suppress).
- **Calendar polling:** 60–120s with `syncToken` incremental sync, `singleEvents=true` always.
- **Tokens:** Keychain via `GTMAppAuth`, `kSecAttrAccessibleWhenUnlocked`, `kSecAttrSynchronizable=false`.
- **Distribution v1:** Build on user's Mac, ad-hoc sign — no $99 Apple Developer Program needed.

### Open Items (flagged in PROJECT.md for user override)

- Verlet rope: roll our own (~50 LOC) — user may flag if they want a library instead.
- Sprite source: vendor ~10 GIFs from vscode-pokemon — user may flag for different/more.
- OAuth UX: first-run flow in popover, no separate prefs window in v1 — user may flag for settings window.

### Verification Items (per phase, from SUMMARY.md)

- **Phase 1:** Verify `NSPanel` + `.fullScreenAuxiliary` + `.screenSaver` + `.nonactivatingPanel` on user's macOS across test matrix (regular Space, Mission Control, fullscreen Safari/Keynote, Zoom share, secondary display, Stage Manager).
- **Phase 1:** Verify `MenuBarExtra(style: .window)` keyboard focus + outside-click dismiss on user's macOS.
- **Phase 3:** Verify Google scope classification for `calendar.events.readonly` (may have moved sensitivity tiers).
- **Phase 3:** Verify Testing-mode refresh-token expiry (historically 7 days — acceptable for single user, just confirm).
- **Phase 3:** Verify loopback port + macOS local-network privacy doesn't prompt firewall.
- **Phase 4:** Verify current Google Calendar API quota numbers + `syncToken` behavior unchanged.
- **Phase 5:** Verify Gatekeeper behavior for ad-hoc signed apps on current macOS.
- **Phase 5:** Verify `SMAppService.mainApp` status reporting consistency on current macOS.

### Todos

- [ ] Plan Phase 1 (`/gsd:plan-phase 1`)
- [ ] Initialize Swift package on user's Mac (`Package.swift` with `platforms: [.macOS(.v13)]`)
- [ ] Vendor ~10 Pokémon GIFs from vscode-pokemon repo (planning-time decision, not runtime)
- [ ] Set up Google Cloud OAuth client (Desktop app, Testing mode, add David as test user) — before Phase 3

### Blockers

None.

### Active Risks (top 5 from SUMMARY.md, ordered by impact × likelihood)

1. **Sleep/wake/DST trigger failure** (Phase 4) — the product's one job; `DispatchSourceTimer` + absolute Date storage + rearm on wake/clock/TZ change.
2. **Click-through 0.01% bug** (Phase 1) — `ignoresMouseEvents=true` on panel + `hitTest(_:)=nil` on every overlay subview.
3. **NSPanel collection behavior wrong → disappears in fullscreen** (Phase 1) — `.fullScreenAuxiliary` + `.screenSaver` + `.nonactivatingPanel`, full manual test matrix.
4. **Rope physics rubber-band-y** (Phase 2) — 15 constraint iterations (not 1–3), time-corrected Verlet, 0.99 damping, rope-tuning playground first.
5. **GIF playback via `NSImageView` blurry + CPU-heavy** (Phase 2) — pre-decoded `[CGImage]` frames + `CALayer.contents` + `magnificationFilter=.nearest`.

## Session Continuity

**Last session:** 2026-05-24 — `/gsd:new-project` initialization completed PROJECT.md, REQUIREMENTS.md (44 v1 items in 7 categories), research/SUMMARY.md (5-phase build order), and this roadmap.

**Next session should:**
1. Read this STATE.md first.
2. Confirm roadmap is still accepted (no scope changes from user).
3. Run `/gsd:plan-phase 1` to decompose Phase 1 (Shell + Overlay Panel) into plans.
4. Per research flag, consider `/gsd:research-phase 1` first if user wants live-Mac verification of NSPanel behavior before planning.

**Files to re-read on resume:**
- `.planning/PROJECT.md` (scope, constraints, key decisions)
- `.planning/REQUIREMENTS.md` (44 v1 items + traceability)
- `.planning/ROADMAP.md` (phase structure + success criteria)
- `.planning/research/SUMMARY.md` (stack lock, resolved conflicts, top risks, build order)

---
*State initialized: 2026-05-24*
