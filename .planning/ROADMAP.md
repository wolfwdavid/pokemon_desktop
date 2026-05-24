# Roadmap: Pokémon Desktop

**Created:** 2026-05-24
**Granularity:** coarse (5 phases)
**Coverage:** 44/44 v1 requirements mapped
**Core Value:** Calendar meetings are impossible to miss because a Pokémon physically flies across your screen 5 minutes before each one, carrying a readable banner.

## Strategy

Risk-first, demo-first, single-builder. Phase 1 fronts the highest-risk macOS surface (NSPanel + click-through across Spaces). Phase 2 ships the entire product visually using a `FakeEventSource` seam — if the fly-by feels right, the product works. Phases 3 and 4 then unlock real Google Calendar data with no changes to the animation pipeline. Phase 5 lands distribution + accessibility + lifecycle hygiene as a single polish block.

The phase order matches the research SUMMARY.md's converged 5-phase build with the three resolved conflicts already baked in (NSPanel `.screenSaver` level; macOS 13+ with `AnimationTicker` fallback; OAuth serial-after-visual).

## Phases

- [ ] **Phase 1: Shell + Overlay Panel** — Menu-bar app skeleton + click-through `NSPanel` proven across every Space and fullscreen app
- [ ] **Phase 2: Sprite + Rope + FakeEventSource** — The entire product visually, validated via "Fly now" and fake events before any calendar plumbing
- [ ] **Phase 3: Google OAuth + Keychain** — Loopback OAuth round-trip with tokens persisted to Keychain; no calendar fetches yet
- [ ] **Phase 4: Calendar Sync (replaces FakeEventSource)** — Real Google Calendar polling with sleep/wake/DST/TZ-safe scheduling
- [ ] **Phase 5: Polish, Login-at-Login, Distribution** — `SMAppService`, accessibility parallel notification, leak audit, ad-hoc signing

## Phase Details

### Phase 1: Shell + Overlay Panel

**Goal**: A menu-bar-only app exists whose tray icon can show a fullscreen click-through overlay that appears on every Space (including fullscreen apps) without stealing focus.

**Depends on**: Nothing (first phase)

**Requirements**: SHELL-01, SHELL-02, SHELL-03, SHELL-04, OVRL-01, OVRL-02, OVRL-03, OVRL-04, OVRL-05, OVRL-06

**Success Criteria** (what must be TRUE for the user):
1. User launches the app and sees a tray icon in the macOS menu bar; no Dock icon, no Cmd-Tab entry, no app window appears.
2. User clicks the tray icon and a SwiftUI popover opens containing a "Test overlay" button and a "Quit" button.
3. User clicks "Test overlay" and a visible colored rectangle covers the full primary display for ~3 seconds, then disappears — and during those 3 seconds the user can still click through to the app underneath (focus does not transfer to Pokémon Desktop).
4. The same "Test overlay" works when the user is in a fullscreen Safari window, a fullscreen Keynote presentation, and a Zoom screen-share — the rectangle appears over all of them.
5. User clicks "Quit" and the app exits cleanly; relaunch via `swift build && .build/debug/...` (or Xcode run) succeeds on macOS 13+.

**Plans**: TBD

---

### Phase 2: Sprite + Rope + FakeEventSource

**Goal**: A Pokémon sprite flies left-to-right across the screen at 60fps dragging a verlet-rope banner with readable text, triggered either by a "Fly now" button or by a `FakeEventSource` emitting synthetic events — proving the entire product visually before any real calendar work.

**Depends on**: Phase 1 (needs the overlay panel)

**Requirements**: ANIM-01, ANIM-02, ANIM-03, ANIM-04, ANIM-05, ANIM-06, ANIM-07, SRC-01, SRC-02, SRC-03, SRC-04, SRC-05

**Success Criteria** (what must be TRUE for the user):
1. User clicks "Fly now" in the popover and within one frame a pixel-crisp Pokémon sprite traverses the full screen in ~3 seconds, banner trailing on a visibly physics-driven rope (no rubber-banding, no spawn snap), banner text readable at flight speed; focus stays on whatever app the user was using.
2. User leaves the app idle for 60+ seconds with Activity Monitor open — CPU sits at ~0% (display link paused, not running).
3. With `FakeEventSource` enabled, a fly-by triggers automatically ~30s after each 2-minute interval without the user pressing anything; the banner shows the fake event title and a "in 5 min"-style countdown.
4. User opens the sprite picker in the popover, selects a different Pokémon from ~10 vendored choices, clicks "Fly now", and the newly selected sprite is the one that flies; the choice persists across app relaunches.
5. The rope-tuning playground (dev-only SwiftUI panel with sliders for segments / iterations / gravity / damping) opens and live-updates the rope feel — usable to calibrate against `.reel_frames/`.

**Plans**: TBD

---

### Phase 3: Google OAuth + Keychain

**Goal**: User signs in with Google via the loopback OAuth flow and access/refresh tokens land in the macOS Keychain, with token refresh and sign-out working — no calendar API calls yet.

**Depends on**: Phase 2 (serial per Resolved Conflict #3 — preserves single-builder focus on the visual mechanic)

**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, AUTH-06, AUTH-07

**Success Criteria** (what must be TRUE for the user):
1. User clicks "Sign in" in the popover, the default browser opens to Google's consent screen, user grants `calendar.readonly`, the browser redirects to `127.0.0.1:<ephemeral port>`, and the popover updates to show the signed-in email — no macOS firewall prompt, no port-collision error.
2. User force-quits the app, relaunches, opens the popover — still signed in (tokens loaded from Keychain); a Keychain Access inspection shows the token entries with access `WhenUnlocked` and `Synchronizable=false`.
3. When the access token is near expiry, the next API attempt silently refreshes it; if Google returns `invalid_grant`, the popover surfaces "Sign in again" without retry-looping or spamming the network.
4. User clicks "Sign out" and the token is both revoked at Google's `/revoke` endpoint AND removed from Keychain (verifiable in Keychain Access); the popover reverts to showing "Sign in".
5. The Google Cloud OAuth client is configured as a Desktop app in "Testing" mode with David added as a test user — the unverified-app warning is dismissible and documented in README.

**Plans**: TBD

---

### Phase 4: Calendar Sync (replaces FakeEventSource)

**Goal**: Real Google Calendar events drive the fly-by trigger end-to-end, surviving sleep / wake / DST / time-zone changes, with idempotency and edge-case handling so each event fires exactly once at the right time with the right banner.

**Depends on**: Phase 2 (the `EventSource` seam) + Phase 3 (auth tokens)

**Requirements**: CAL-01, CAL-02, CAL-03, CAL-04, CAL-05, CAL-06, CAL-07, CAL-08, CAL-09, CAL-10

**Success Criteria** (what must be TRUE for the user):
1. User creates a real Google Calendar event titled "Meeting with Andrew" six minutes in the future, then walks away — at the 5-minutes-out mark, a fly-by triggers and the banner reads "Meeting with Andrew in 5 min".
2. User closes the lid for 30+ minutes spanning a scheduled trigger that should have fired during sleep, reopens — the missed trigger is NOT replayed late (dropped per the >2-min policy), and future triggers still fire on time without app restart.
3. User creates an all-day event and a declined event — neither produces a fly-by; an event with an empty title produces a fly-by with the banner "Upcoming meeting"; a 200-char title is truncated to ~50 chars + ellipsis.
4. Two events scheduled to fire within 3 seconds of each other produce two sequential fly-bys (FIFO queue), not overlapping sprites; each event ID fires exactly once even after a force-quit / relaunch cycle.
5. The popover shows a last-sync timestamp that updates every 60–120s; if sync fails, the popover shows the error state; the "Refresh now" button forces an immediate poll and updates the timestamp.

**Plans**: TBD

---

### Phase 5: Polish, Login-at-Login, Distribution

**Goal**: The app launches at login when the user opts in, is usable by VoiceOver, doesn't leak memory over a full workday, and can be built + installed on the user's Mac via a documented one-shot script.

**Depends on**: Phase 4 (polish lands on a fully working product)

**Requirements**: POL-01, POL-02, POL-03, POL-04, POL-05

**Success Criteria** (what must be TRUE for the user):
1. User toggles "Launch at login" in the popover — on next reboot, the menu-bar app starts automatically; if macOS requires approval, the popover surfaces the `.requiresApproval` state with a deeplink to System Settings rather than failing silently.
2. With VoiceOver enabled, the popover announces the next event, today's list, and all buttons by name; when a fly-by fires, a parallel `UNUserNotificationCenter` notification fires (VoiceOver reads it) while the overlay panel itself is invisible to accessibility (`setAccessibilityElement(false)`).
3. App runs for 8 hours with periodic fake fly-bys every 2 minutes — Instruments Leaks shows zero growth, the overlay panel object is reused (not recreated) across fly-bys, and CPU returns to ~0% within seconds of each fly-by ending.
4. User runs the documented build script from a clean checkout on their Mac — the script ad-hoc signs the `.app` and the resulting bundle launches without Gatekeeper blocking it; if the bundle is copied to a second Mac, the README's `xattr -dr com.apple.quarantine` workaround unblocks it.
5. The "Looks done but isn't" checklist from PITFALLS.md is run and every item passes before the milestone is closed.

**Plans**: TBD

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Shell + Overlay Panel | 0/0 | Not started | - |
| 2. Sprite + Rope + FakeEventSource | 0/0 | Not started | - |
| 3. Google OAuth + Keychain | 0/0 | Not started | - |
| 4. Calendar Sync | 0/0 | Not started | - |
| 5. Polish, Login-at-Login, Distribution | 0/0 | Not started | - |

## Coverage Validation

**Total v1 requirements:** 44
**Mapped:** 44
**Orphaned:** 0
**Duplicated across phases:** 0

| Category | Count | Phase |
|----------|-------|-------|
| SHELL (01-04) | 4 | Phase 1 |
| OVRL (01-06) | 6 | Phase 1 |
| ANIM (01-07) | 7 | Phase 2 |
| SRC (01-05) | 5 | Phase 2 |
| AUTH (01-07) | 7 | Phase 3 |
| CAL (01-10) | 10 | Phase 4 |
| POL (01-05) | 5 | Phase 5 |
| **Total** | **44** | — |

Category boundaries align 1:1 with phase boundaries — no requirement straddles two phases, no phase pulls from a foreign category. This is by design: the research SUMMARY.md's recommended phase ordering and the REQUIREMENTS.md categorization were drafted together.

## Notes

- **Parallelization:** Per `config.json` `parallelization: true`, plan-phase may decompose individual phases into parallel plans. Cross-phase parallelization is rejected — the dependency chain Phase 1 → 2 → 3 → 4 → 5 is strict (each later phase observably depends on the earlier ones).
- **Research flags from SUMMARY.md** — Phase 1 (NSPanel collection behavior on user's exact macOS), Phase 3 (Google scope classification + AppAuth-iOS macOS surface), Phase 4 (Calendar API quotas + `syncToken` drift) should consider `/gsd:research-phase` during planning. Phase 2 and Phase 5 use stable well-known patterns; no extra research needed.
- **Build environment caveat:** Claude writes Swift on Windows; the user is the build runner on the Mac. Tight feedback loops via small, testable deliverables per plan are essential.

---
*Roadmap created: 2026-05-24*
*Source: research/SUMMARY.md converged 5-phase build, accepted with no deviations.*
