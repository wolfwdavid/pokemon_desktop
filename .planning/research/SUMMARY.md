# Project Research Summary

**Project:** Pokémon Desktop
**Domain:** Native macOS menu-bar app — full-screen click-through overlay (NSPanel) + Google Calendar OAuth + verlet-rope sprite animation
**Researched:** 2026-05-24
**Confidence:** HIGH on stack and architecture; MEDIUM on feature competitive-landscape (WebSearch unavailable); HIGH on the well-known macOS pitfalls

---

## Executive Summary

Pokémon Desktop is a single-user macOS menu-bar utility whose entire reason to exist is one defining mechanic: **five minutes before any Google Calendar event, a Pokémon sprite drags a verlet-rope banner across the user's entire screen, over every window and every Space.** The product is a delivery vehicle for that fly-by; every other feature exists to make the fly-by trigger reliably and feel finished. The four research streams converge on a tight, opinionated build.

The recommended stack is **native Swift (5.9+) + AppKit `NSPanel` + a SwiftUI `MenuBarExtra` popover bridged via `@NSApplicationDelegateAdaptor`**, with pixel-art GIFs rendered through `CALayer.contents` driven by `CADisplayLink`, a hand-rolled ~50-LOC verlet rope, and Google OAuth via the loopback flow using `AppAuth-iOS` + `GTMAppAuth` + `GoogleAPIClientForREST_Calendar`. Triggers are handled by a single rolling `DispatchSourceTimer` (never `UNUserNotificationCenter` — Focus mode would silently kill the product) and the calendar is polled every 60–120s with `syncToken` incremental sync. The architecture has one load-bearing seam — an `EventSource` protocol with a `FakeEventSource` implementation — that lets the entire visual mechanic ship and be validated before OAuth is wired in.

The dominant risks are macOS-platform-specific, not Google-specific. **Click-through must be perfect on every frame** (overriding `hitTest(_:)` on every overlay subview is non-optional), **the `NSPanel` collection-behavior incantation must include `.fullScreenAuxiliary`** or the sprite disappears in fullscreen apps, **the trigger must survive sleep/wake/DST** via `NSWorkspace.didWakeNotification` rearm, **the rope physics need 8–20 constraint iterations** (not 1–3) to avoid rubber-banding, and **OAuth must stay in Google's "Testing" mode** to avoid the scary unverified-app warning and weeks of verification review. Distribution to a single user is simple if the app is built directly on the user's Mac (no quarantine bit, no Gatekeeper drama).

---

## Resolved Conflicts

> Three discrepancies surfaced between source docs. Each is locked here so the roadmapper does not have to re-litigate.

### Conflict 1: NSPanel window level — `.screenSaver` vs `.statusBar`

**Sources disagree:** STACK.md and PITFALLS.md both specify `.screenSaver`; ARCHITECTURE.md specifies `.statusBar` (with `.screenSaver` as a parenthetical option).

**Decision: `.screenSaver` is canonical.**

**Rationale:** `.screenSaver` (raw value 1000) is the only standard level that reliably sits above both the menu bar AND active full-screen apps (Keynote, Zoom share, fullscreen Safari). `.statusBar` (raw value 25) is below the menu bar and gets occluded by fullscreen apps even with `.fullScreenAuxiliary` set — defeating the "impossible to miss" promise. The ARCHITECTURE.md mention of `.statusBar` was a hedge; STACK + PITFALLS converge on `.screenSaver` after explicit consideration of fullscreen-app behavior. Lock `.screenSaver` in `OverlayWindowController`.

### Conflict 2: macOS minimum — 13 (Ventura) vs 14 (Sonoma)

**Sources disagree:** PROJECT.md constraint says macOS 13+; STACK.md notes the cleanest animation API (`NSView.displayLink(target:selector:)`) is macOS 14+, with `Timer`/`CVDisplayLink` as the macOS 13 fallback.

**Decision: Keep macOS 13+ minimum; use the documented fallback.**

**Rationale:** The user (David) is the only consumer and macOS 13 covers >90% of active Macs in 2026 per PROJECT.md. The fallback is cheap — a single `#available(macOS 14.0, *)` branch wrapping either `NSView.displayLink` or `CADisplayLink` directly, with `CVDisplayLink` (legacy C-API but stable for 15+ years) for the macOS 13 path. The fly-by is ~3 seconds; minor frame-pacing jitter on the fallback path is imperceptible. Bumping to macOS 14 buys cleaner code at the cost of needlessly excluding the user's potentially-not-yet-upgraded Mac. Wrap the display-link selection behind a small protocol (`AnimationTicker`) so the choice is one file, not scattered.

**Operational note:** This decision is revisitable. If implementation reveals macOS 13 + `CVDisplayLink` painful enough to be net-negative, bump to 14 — single-line `Package.swift` change.

### Conflict 3: OAuth phase position — serial after visual mechanic, or parallel with overlay?

**Sources disagree:** STACK and ARCHITECTURE both recommend building OAuth *after* the visual mechanic is proven with `FakeEventSource`; PITFALLS allows OAuth to run in parallel with overlay work (independent surfaces).

**Decision: Serial. OAuth comes AFTER the visual mechanic is proven.**

**Rationale:** This is a single-builder, coarse-granularity v1 (3–5 phases) project — there is no second worker to parallelize against. The whole reason for the `FakeEventSource` seam is to **de-risk the visual mechanic first**, because the visual mechanic IS the product. Building OAuth in parallel would (a) split focus, (b) add the risk of OAuth surfaces leaking into the animation phase, and (c) bury the most important question ("does the fly-by feel right?") behind unrelated calendar-API work. The parallel-OAuth option is correct for a multi-person team; serial is correct here. The phase ordering also matches PITFALLS's own ordering recommendation in its "Phase ordering implication" section (Overlay → Animation → Scheduler/OAuth) once you account for there being one builder.

---

## Key Findings

### Locked Stack

One line per choice, frozen at this point — see STACK.md for full rationale.

| Layer | Package + version | Role |
|---|---|---|
| Build system | SwiftPM-only (no `.xcodeproj` until signing) | Headless build via `swift build`; user opens `Package.swift` in Xcode 15+ |
| Language | Swift 5.9+ (Xcode 15+) | Required for macOS 14 SDK + concurrency ergonomics |
| Menu bar | SwiftUI `MenuBarExtra(style: .window)` (macOS 13+) | Tray icon + popover with zero `NSStatusItem` boilerplate |
| App entry | `@main App` + `@NSApplicationDelegateAdaptor` | Hybrid: SwiftUI for popover, AppDelegate for the overlay panel |
| Overlay window | `NSPanel`, `.borderless` + `.nonactivatingPanel`, **level `.screenSaver`**, `collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]`, `ignoresMouseEvents = true` | Click-through, all-Spaces, over-fullscreen overlay |
| Animation tick | `NSView.displayLink(...)` (macOS 14+) with `CVDisplayLink` fallback (macOS 13) behind an `AnimationTicker` protocol | 60fps sprite + rope, only during fly-by |
| Sprite renderer | `CALayer.contents` with **pre-decoded** `CGImage` frames from `CGImageSourceCreateWithURL`; `magnificationFilter = .nearest` | Pixel-art crisp; CPU < 2% during fly-by; 0% idle |
| Rope physics | Hand-rolled Verlet — ~50 LOC, 10–12 segments, **15 constraint iterations**, time-corrected integration, damping 0.99 | No library; trivially unit-testable |
| Scheduling | Single **rolling `DispatchSourceTimer`** armed for the next trigger only; rearm on every poll + on `NSWorkspace.didWakeNotification` + on `NSSystemClockDidChange` + on `NSSystemTimeZoneDidChange` | Survives sleep/DST; idempotent on cancel/reschedule |
| Calendar API | `GoogleAPIClientForREST_Calendar` 5.3+ (Calendar subspec only — NOT the umbrella) | Type-safe `events.list` with `singleEvents=true` |
| OAuth | `AppAuth-iOS` 2.0+ (loopback HTTP server + PKCE) + `GTMAppAuth` 5.0+ | Per Google's installed-app spec; `AppAuth-iOS` handles loopback edge cases |
| Token storage | `GTMAppAuth` (which wraps `SecItem*`) — no extra wrapper, no `KeychainAccess` lib | Keychain `kSecAttrAccessibleWhenUnlocked`, `kSecAttrSynchronizable = false` |
| Launch-at-login | `SMAppService.mainApp` (macOS 13+) — single call, no helper bundle | User-toggled in popover, not auto-on |
| Settings | Apple `@AppStorage` for ~3–4 prefs | No `Defaults` lib dep |
| Distribution (v1) | Build on user's Mac, ad-hoc sign (`codesign --sign -`), no quarantine bit because local-build | $99 Apple Developer Program not required for single-user |
| Sync pattern | Poll every 60–120s with `syncToken` incremental sync; `singleEvents=true`; on `410 Gone` re-do initial sync; cache events locally | Push notifications require a public HTTPS endpoint — architecturally off the table |

**Stack platform floor:** `platforms: [.macOS(.v13)]` in `Package.swift`. **`LSUIElement = true`** in Info.plist + `NSApp.setActivationPolicy(.accessory)` in `applicationDidFinishLaunching` — both, belt-and-suspenders.

**Stack non-negotiables (will break the product if violated):**
- `ignoresMouseEvents = true` on the panel AND `hitTest(_:)` returns nil on every overlay subview
- `.nonactivatingPanel` style mask (otherwise overlay steals app focus on appearance)
- `.fullScreenAuxiliary` in collection behavior (otherwise overlay disappears in fullscreen apps)
- `singleEvents=true` on every `events.list` call (server-side recurrence expansion; do NOT expand RRULEs locally — DST will be wrong)
- OAuth tokens in Keychain, never `UserDefaults` or files
- `DispatchSourceTimer` (or `CVDisplayLink` for animation), never `UNUserNotificationCenter` for the trigger

### Table Stakes vs Differentiators vs Anti-Features (compressed)

**Must-have for v1 (table stakes from FEATURES.md):**
- Menu-bar tray icon (template image) + SwiftUI popover (`MenuBarExtra(style: .window)`)
- `LSUIElement = true` (no Dock icon, no Cmd-Tab)
- Popover shows: next event, today's remaining events, sync status, sign-out, sprite picker, "Fly now" test button, quit
- Google sign-in (loopback OAuth + PKCE), token refresh, re-auth on `invalid_grant`, Keychain storage
- Calendar sync (primary calendar only, `syncToken` incremental, 60–120s poll)
- Trigger evaluation: idempotent, re-evaluated each poll, handles app-was-quit + Mac-was-asleep replays (event-id idempotency set with daily cleanup)
- Overlay panel (NSPanel, all-Spaces, fullscreen-aux, click-through, screenSaver level)
- Sprite fly-by (left-to-right, ~3s, 60fps via display link, **paused at idle for 0% CPU**)
- Verlet-rope banner with event title + "in 5 min" (sans-serif, bold, 18–22pt, white + 1px black outline)
- Launch at login (`SMAppService.mainApp`)
- Edge cases: back-to-back FIFO queue, all-day skip, declined skip, empty-title fallback, long-title truncation (~50 chars + ellipsis), stale-event invalidation on every poll, sleep/wake replay, network-failure graceful degradation
- Sprite picker (~10 vendored GIFs) — sprite metadata schema decided in v1 even if only one default flight style ships

**Should-have differentiators (v1.x, defer until core mechanic validated):**
- Per-Pokémon flight choreography (Charizard arc, Pikachu run-along-bottom, Lapras drift, Gyarados serpentine) — makes the picker meaningful
- 1:1 attendee-name banner ("Meeting with Andrew") via attendee count detection — matches the reel exactly
- "Snooze this fly-by" toggle (suppress next N minutes)
- Smart sprite per event-type (keyword → sprite mapping)
- Customisable lead time (5 min default → 1–15 min stepper)
- Heads-down mode (keyword in current event title suppresses fly-bys)
- Multi-calendar selection
- Sparkle auto-update

**Anti-features (explicitly reject; reasons embedded so they don't get re-added):**
- Ambient walking/idle Pokémon (different product; vscode-pokemon-on-desktop covers it)
- Multiple Pokémon teams, evolution, battles (game scope creep + legal exposure)
- Click interactions with the flying sprite (breaks click-through invariant — non-negotiable)
- Non-Google calendars in v1 (each integration is its own auth + sync surface)
- Notification sound effects (per PROJECT.md: user's audio focus is for whatever they're doing)
- In-app event creation/editing (we are a read-only consumer)
- Multi-monitor in v1 (architectural cliff — clean break in v2)
- Settings window in v1 (popover is enough for ~5 settings; revisit at v2 when ≥8 toggles)
- Telemetry / cloud sync / custom sprite upload / browser extension (single-user app; no backend)

**Flagged for owner decision (single open feature question):**
- **Pokémon cry sound on flight start** — most likely "but where's the sound?" ask. PROJECT.md explicitly says no sound. Recommendation: **stay anti-feature** for v1; if added later, must default OFF and be opt-in. Do not surface in v1 UI at all.

### Architecture (compressed)

**Major components and responsibilities:**

1. **`AppDelegate`** — composition root; instantiates and wires all long-lived services in `applicationDidFinishLaunching`; sets `.accessory` activation policy; owns the overlay window.
2. **`AppState`** (single `@Observable` root) — `nextEvent`, `authStatus`, `lastSyncAt`, `isFlying` mirror. Views observe; services write. **No animation state in here** (sprite position, rope particles live inside `FlightAnimator` private state).
3. **`MenuBarPopoverView`** (SwiftUI inside `MenuBarExtra`) — next event + today list + sync status + sprite picker + "Fly now" + sign-in/out + quit. Pure view layer; reads `AppState`; calls closures injected by `AppDelegate`.
4. **`OverlayWindowController`** — owns the `NSPanel`, configures collection behavior + `.screenSaver` level + click-through, hosts the `FlightAnimator`'s view, lazy-creates the panel on first fly-by, reuses across fly-bys, resizes on `NSScreen.didChangeScreenParametersNotification`.
5. **`FlightAnimator`** — owns the display-link tick, sprite layer, rope physics. **Starts display link on `start()`, invalidates on completion.** Accepts `(spriteImage, bannerText, completion)` — ignorant of calendar or auth.
6. **`VerletRope`** — pure data structure (Foundation + CoreGraphics only); particles + distance constraints + gravity + damping + time-corrected integration; trivially unit-testable.
7. **`TriggerScheduler`** — owns the single rolling `DispatchSourceTimer`; `update(events:)` rearms; subscribes to wake / clock-change / TZ-change notifications and rearms.
8. **`CalendarSync`** — periodic poll loop, owns the last `syncToken`, publishes upcoming events to `AppState` and pushes to `TriggerScheduler`. On 410 Gone → full resync.
9. **`CalendarClient`** — stateless `URLSession` wrapper over Google Calendar v3 with `Authorization: Bearer` injection from `AuthCoordinator`. Mockable via protocol.
10. **`AuthCoordinator`** — OAuth loopback flow via `AppAuth-iOS`; owns `LoopbackServer` (ephemeral port 0); token refresh; hands tokens to `KeychainStore`.
11. **`KeychainStore`** — sole writer to Keychain (single-writer rule); thin wrapper around `SecItem*` via `GTMAppAuth`.
12. **`EventSource` (protocol)** — the load-bearing seam. `CalendarSync` is the real impl; `FakeEventSource` (emits a fake event every N seconds for local dev) is the swap. **Phase 2's `FakeEventSource` lets the animation phase ship before OAuth lands.**

**Acyclicity invariants** (enforceable by import discipline):
- `FlightAnimator` and `VerletRope` know nothing about calendars, OAuth, or `AppState`
- `TriggerScheduler` consumes `[CalendarEvent]` and a closure — knows nothing about HTTP or display
- `CalendarClient` knows nothing about scheduling or display
- `KeychainStore` is the only thing calling `SecItem*`
- `AppState` is read by views and `CalendarSync`, written only by `AppDelegate`-resolved services; **views never mutate it directly**

**Project structure** (top-level capability folders): `MenuBar/`, `Overlay/`, `Scheduling/`, `Calendar/`, `Auth/`, `Resources/Sprites/`, plus `PokedeskApp.swift`, `AppDelegate.swift`, `AppState.swift` at the top to signal composition root.

### Top 5 Risks (the planners must guard against)

Prioritized from PITFALLS.md, ordered by impact-on-product + likelihood-of-hitting:

1. **Sleep/wake/DST trigger failure (Pitfall #10).** *The product's one job.* `Timer` measures elapsed-from-scheduling and breaks across sleep, DST, and TZ change. Mitigation: store fire-times as absolute `Date` (UTC); use `DispatchSourceTimer` rearmed on every `NSWorkspace.didWakeNotification`, `NSSystemClockDidChange`, `NSSystemTimeZoneDidChange`; always query `events.list?singleEvents=true` so Google expands recurrences server-side; define a "missed by >2 min → drop" policy. **Budget proportional time in the Scheduler phase.**

2. **Click-through 0.01% bug (Pitfall #2).** `ignoresMouseEvents = true` on the window is necessary but not sufficient — child views with non-nil `hitTest` will steal occasional clicks, eroding user trust silently. Mitigation: override `hitTest(_:)` to return `nil` on every overlay subview (belt-and-suspenders); wrap any `NSHostingView` in a subclass with `hitTest` override; write a `CGEvent`-based regression test that clicks through during a fly-by.

3. **NSPanel collection behavior wrong → overlay disappears in fullscreen apps (Pitfall #1).** Without `.fullScreenAuxiliary` + `.screenSaver` level + `.nonactivatingPanel`, the overlay either gets occluded by fullscreen Keynote/Zoom (defeating the product) or activates the app (stealing user focus). Mitigation: use the locked recipe in the stack table; explicit manual test matrix (regular Space, Mission Control, fullscreen Safari, fullscreen Keynote, Zoom screen-share, secondary display) before any sprite work.

4. **Rope physics rubber-band-y (Pitfall #3).** With 1–3 constraint iterations (most blog tutorials), the rope visibly stretches during fast sprite acceleration — looks like a JavaScript demo, not the reel. Mitigation: 10–12 segments, **15 constraint iterations**, time-corrected Verlet (handles variable dt from display link), 0.99 damping, two ropes for the rectangular banner (gives natural orientation without explicit rotation), velocity ramp-up over first ~5 frames to avoid spawn snap. **Build a rope-tuning playground (sliders for segments/iters/gravity/damping) before integrating with the calendar trigger.**

5. **GIF playback via `NSImageView` (Pitfall #4).** Default `NSImageView` re-decodes GIF frames per tick → 5–15% CPU during fly-by + blurry upscaled pixel art. Mitigation: pre-decode all frames at sprite load with `CGImageSourceCreateWithURL` into `[(CGImage, TimeInterval)]`; render via `CALayer.contents` updated on each display-link tick; set `layer.magnificationFilter = .nearest` for crisp pixel art; pre-scale to target display size at load (not render-time).

**Honorable mentions (lower-priority but easy to forget):**
- **OAuth unverified-app warning (Pitfall #5)** — stay in Google's Testing mode indefinitely; add David's account as test user; document the dismissible warning in README.
- **`SMAppService.mainApp` silently disabled (Pitfall #8)** — surface `.requiresApproval` in popover; never auto-register.
- **Memory leaks in long-lived menu-bar app (Pitfall #11)** — `weak self` in every long-lived closure; reuse the overlay panel (don't recreate); pause `CADisplayLink` at idle (`isPaused = true` not "let it run").

---

## Phase Build Order (the coarse 5-phase v1 the three agents converge on)

All three architecture-aware research streams (STACK, ARCHITECTURE, PITFALLS) converge on roughly the same ordering. Compressed to a coarse 5-phase v1 with the **`FakeEventSource` seam called out as load-bearing**:

### Phase 1: Shell + Overlay Panel (foundation, highest macOS-specific risk)

**Rationale:** The overlay panel is the single highest-risk macOS-specific surface in the whole project — `NSPanel` + `.screenSaver` level + `.canJoinAllSpaces` + `.fullScreenAuxiliary` + `.nonactivatingPanel` + `ignoresMouseEvents = true` must work as expected before any sprite, rope, or trigger work is built on top of it. Discover platform surprises on day one, not week three.

**Delivers:**
- Xcode/SwiftPM project scaffold with `Package.swift` (platforms: `.macOS(.v13)`)
- `@main App` + `MenuBarExtra` with placeholder popover
- `@NSApplicationDelegateAdaptor` wired
- `LSUIElement = true` + `NSApp.setActivationPolicy(.accessory)` (both)
- `OverlayWindowController` creates an `NSPanel` covering `NSScreen.main.frame` with the full locked collection-behavior recipe; popover has "Test overlay" button that shows a static colored rectangle for 3s
- Manual verification matrix: regular Space, Mission Control, fullscreen Safari, fullscreen Keynote, Zoom screen-share — overlay appears in all, click-through works in all, app never steals focus
- `hitTest(_:)` override on all overlay subviews returns nil; automated `CGEvent` click-through regression test

**Guards against pitfalls:** #1 (panel base class + collection behavior), #2 (click-through), #12 (screen selection — uses `NSScreen` containing mouse-cursor with fallbacks)

### Phase 2: Sprite + Rope + FakeEventSource (the product, validated visually)

**Rationale:** **This is the entire product visually.** Combine the locked overlay with the sprite + rope animation and the `FakeEventSource` seam. If this phase looks and feels right when "Fly now" is pressed and when `FakeEventSource` emits a fake event 30s out, the product works — everything downstream is plumbing.

**Delivers:**
- `VerletRope` (pure data) + unit tests
- `FlightAnimator` driven by `AnimationTicker` protocol (with macOS 14+ `NSView.displayLink` impl and macOS 13 `CVDisplayLink` fallback)
- `SpriteLayer` — pre-decoded `[CGImage]` frames, `CALayer.contents` + `magnificationFilter = .nearest`, pre-scaled at load
- **Rope tuning playground** (SwiftUI panel with sliders for segments/iterations/gravity/damping) built FIRST, used to tune against `.reel_frames/`
- `TriggerScheduler` (rolling `DispatchSourceTimer`) consuming `EventSource` protocol
- `FakeEventSource` impl emitting a fake event every 2 min, 30s in the future
- `AppDelegate` wires `FakeEventSource → TriggerScheduler → OverlayWindowController.flyOnce`
- "Fly now" button in popover fires animator with hardcoded banner
- Verified: CPU < 2% during fly-by, 0% idle, no rubber-banding on spawn, banner readable at speed, sprite picker (~10 vendored GIFs) functional and persisted via `@AppStorage`

**Guards against pitfalls:** #3 (rope tuning + iterations + time-corrected Verlet), #4 (pre-decoded GIF + CALayer + nearest filter), #11 (display link paused at idle, weak-self closures)

### Phase 3: OAuth + Keychain (the calendar entry point)

**Rationale:** With the visual mechanic proven, OAuth is the unlock for real data. Built serially after Phase 2 (see Resolved Conflict #3) because there is one builder and focus matters. Independent of the animation pipeline — once tokens flow, Phase 4 swaps `FakeEventSource` for `CalendarSync`.

**Delivers:**
- `AppAuth-iOS` + `GTMAppAuth` integrated; loopback flow via `LoopbackServer` on `127.0.0.1:0` (ephemeral port discovery)
- `AuthCoordinator` opens browser via `NSWorkspace.shared.open`, handles redirect, exchanges code with PKCE, stores tokens via `GTMAppAuth → Keychain` (`kSecAttrAccessibleWhenUnlocked`, `kSecAttrSynchronizable = false`)
- Token refresh on next-call expiry; re-auth flow on `invalid_grant` (clear tokens, surface "Sign in again" in popover, do NOT retry-loop)
- Google Cloud OAuth client configured as "Desktop app", **in Testing mode**, David added as test user; README documents the dismissible unverified-app warning
- Sign-in / sign-out / revoke (call Google's `/revoke` endpoint AND delete from Keychain)
- Popover shows signed-in email; `AppState.authStatus` flips correctly
- **No calendar fetches yet.** OAuth round-trip works in isolation.

**Guards against pitfalls:** #5 (Testing mode + test user), #6 (port 0, AppAuth handles loopback edge cases, no sandbox so no `network.server` entitlement needed), #13 (tokens in Keychain not files)

### Phase 4: Calendar Sync → Replace FakeEventSource (the real data path)

**Rationale:** With Phases 2 + 3 done, this is **swap one `EventSource` implementation for another**. If the seam in Phase 2 was designed right, this phase is mechanical and short. The biggest scheduling-correctness work also lands here: sleep/wake/DST/TZ handling.

**Delivers:**
- `CalendarClient` over `URLSession` + `GoogleAPIClientForREST_Calendar` (Calendar subspec only)
- `CalendarSync` polls every 60–120s with `syncToken` incremental sync; `singleEvents=true`; `timeMin=now`; `maxResults=50`; on `410 Gone` drop token and full-resync
- `CalendarSync` implements `EventSource`; `AppDelegate` swaps `FakeEventSource → CalendarSync`
- `TriggerScheduler` rearm on `NSWorkspace.didWakeNotification`, `NSSystemClockDidChange`, `NSSystemTimeZoneDidChange`
- "Missed by >2 min → drop" policy implemented; idempotency set of fired event IDs in `UserDefaults` with daily cleanup
- Edge cases: back-to-back FIFO queue, all-day skip, declined skip, empty-title fallback, long-title truncation, stale-event invalidation on every poll
- Banner reads real event titles; sync status surfaces in popover (last-sync timestamp, error states); manual "Refresh now" button
- Verified end-to-end: create a real Calendar event 6 min in the future, wait, sprite flies with correct title at 5-min mark

**Guards against pitfalls:** #9 (60–120s polling not 30s; `syncToken` not full events.list; `URLSession.waitsForConnectivity`), #10 (sleep/wake/DST/TZ rearm; absolute Date storage; `singleEvents=true`; missed-trigger policy)

### Phase 5: Polish, Login-at-Login, Distribution

**Rationale:** Polish last. Launch-at-login, accessibility parallel notification, error surfacing, lifecycle hygiene, and distribution README all land together.

**Delivers:**
- `SMAppService.mainApp.register()` with status surfacing — toggle in popover, `.requiresApproval` detection + System Settings deeplink, error logging
- Parallel `UNUserNotificationCenter` notification fires when trigger fires (for VoiceOver users); overlay marked `setAccessibilityElement(false)`
- Popover accessible: VoiceOver labels for next event, today's list, all buttons
- Lifecycle hygiene audit: `weak self` everywhere, NotificationCenter observers stored and removed in `deinit`, panel-reuse pattern verified, `CADisplayLink` paused not killed-and-recreated, Instruments Leaks clean for 8h with periodic fly-bys
- Ad-hoc signing in build script (`codesign --sign - --deep --force`); README documents the local-build install path AND the `xattr -dr com.apple.quarantine` workaround if transferring
- "Looks done but isn't" checklist from PITFALLS.md run before milestone close

**Guards against pitfalls:** #7 (distribution / quarantine), #8 (SMAppService status surfacing + no auto-register), #11 (memory hygiene audit), #14 (accessibility parallel notification)

### Phase Ordering Rationale

- **Risk-first:** Phase 1 fronts the highest-risk macOS-specific surface (NSPanel collection behavior + click-through). If this doesn't work on the user's macOS, every later phase is moot. Discover on day one.
- **Demo-first:** After Phase 2, there is a demonstrable product on a button press. The user can give visceral feedback on sprite, rope, banner feel **before** any calendar plumbing is gating progress. The `FakeEventSource` seam exists specifically to enable this.
- **Seam-driven, not parallel:** OAuth could theoretically run in parallel with overlay (per PITFALLS), but with a single builder, serial preserves focus on the most important question ("does the fly-by feel right?") and avoids OAuth scope leaking into animation work.
- **Scheduler in the same phase as Calendar:** Sleep/wake/DST handling and `CalendarSync` rearm hooks belong together — both are about "the trigger fires when it should." Splitting them across phases means re-touching the same code.
- **Polish last, but with a real audit:** Phase 5 isn't "drive-by polish" — it includes the lifecycle leak audit and accessibility parallel notification, both of which are easy to forget but visible to power users.

### Research Flags

Phases likely to need `/gsd:research-phase` during planning (deeper research before building):

- **Phase 1 (Overlay)** — verify on the user's actual Mac that `.fullScreenAuxiliary` + `.screenSaver` + `.nonactivatingPanel` compose as expected on macOS 13 AND 14 AND 15 AND 16; verify Stage Manager interaction; verify `MenuBarExtra` popover dismiss behavior on the user's macOS version. PITFALLS flagged this as the most likely silently-changed area between point releases.
- **Phase 3 (OAuth)** — verify current Google scope classification for `calendar.events.readonly` (was sensitive historically; may have moved); verify current Testing-mode refresh-token expiry behavior; verify AppAuth-iOS 2.0 macOS surface (some prior versions had macOS gaps).
- **Phase 4 (Calendar Sync)** — light research only: verify current Google Calendar API quota numbers and `syncToken` behavior; confirm `events.list` parameter set hasn't drifted.

Phases with standard patterns (skip research, just build):

- **Phase 2 (Sprite + Rope + FakeEventSource)** — verlet physics is a mature algorithm (Jakobsen 2001); `CALayer.contents` + display link is the textbook pattern; the `FakeEventSource` seam is just a protocol.
- **Phase 5 (Polish/Distribution)** — `SMAppService.mainApp`, `xattr -d com.apple.quarantine`, `UNUserNotificationCenter` for accessibility, ad-hoc codesigning — all stable for years.

---

## Confidence Assessment

| Area | Confidence | Notes |
|---|---|---|
| Stack | HIGH | Versions verified via live `gh api` against GitHub releases (STACK.md); Apple APIs verified against developer docs + WWDC 2023 session 10054; SwiftPM URLs verified against `Package.swift` files on main branches. Only MEDIUM-confidence item is Google OAuth desktop-flow spec (couldn't fetch directly; recalled from prior context — verify in Phase 3). |
| Features | MEDIUM | Category claims (Itsycal, Fantastical, Cron) rest on training-era knowledge — WebSearch was unavailable. Category-level patterns (tray + popover, launch-at-login, LSUIElement) are HIGH-confidence stable; specific competitor feature claims are MEDIUM. PROJECT.md scope is the source of truth and is HIGH-confidence. |
| Architecture | HIGH | AppKit `NSPanel` + activation policy patterns are stable since macOS 10.x; Google Calendar sync semantics are well-documented; the hybrid `MenuBarExtra` + `@NSApplicationDelegateAdaptor` pattern is the standard answer. MEDIUM only on exact `MenuBarExtra` quirks across macOS 13/14/15 (verify in Phase 1). |
| Pitfalls | MEDIUM-HIGH | Verlet physics, GIF playback, sleep/wake timer behavior, OAuth flow patterns, Keychain usage, SMAppService — all well-known and HIGH-confidence in pattern. MEDIUM on exact macOS 14/15/16 behavior at point-release granularity (Apple changes things quietly); see Open Verification Items below. |

**Overall confidence: HIGH** for proceeding to roadmap and Phase 1 build. The MEDIUM-tagged items are verifiable in-flight, not blockers for getting started.

---

## Open Verification Items (the user must check on real Mac before lock-in)

Pulled from "[verify on Mac]" / "VERIFY" / "Open Questions" tags across all four docs. These are not blockers — they are sanity checks that should happen during their respective phases, not before starting.

### Before / during Phase 1 (Overlay)
1. **`NSPanel` + `.fullScreenAuxiliary` + `.screenSaver` + `.nonactivatingPanel` actual behavior** on the user's specific macOS version. Test matrix: regular Space, Mission Control, fullscreen Safari, fullscreen Keynote, Zoom screen-share, secondary display, Stage Manager on/off.
2. **`MenuBarExtra` + custom-presented `NSPanel` coexistence** without Dock-icon flashing.
3. **`MenuBarExtra(style: .window)` keyboard focus + outside-click dismiss** on the user's macOS version — has had quirks. Fallback: `NSStatusItem` + `NSPopover`.

### Before / during Phase 2 (Sprite + Rope)
4. **`NSImageView.animates` inside a CALayer host** — animated-GIF playback may not trigger automatically when composited into a CALayer scene-graph. Falls back to frame-extraction approach (which is the recommended path anyway).
5. **Verlet rope feel on 120Hz ProMotion** vs 60Hz — should be identical with time-corrected integration.

### Before / during Phase 3 (OAuth)
6. **Loopback OAuth port + macOS 14/15 Sequoia local-network privacy** — verify no firewall prompts.
7. **Current Google scope classification for `calendar.events.readonly`** at `console.cloud.google.com → API library` — Google reorganizes periodically. Choose narrowest scope that avoids "sensitive" if possible.
8. **Testing-mode refresh-token expiry behavior** — historically 7-day expiry. Acceptable for single-user (re-auth weekly) but confirm current behavior.

### Before / during Phase 4 (Calendar Sync)
9. **Current Google Calendar API quota numbers** — PITFALLS used approximate 2026 numbers; confirm at `console.cloud.google.com`.

### Before / during Phase 5 (Polish/Distribution)
10. **Gatekeeper behavior of ad-hoc signed apps on current macOS** — `xattr -dr com.apple.quarantine` workaround has been stable for years but Apple tightens annually.
11. **`SMAppService.mainApp` status reporting** on current macOS — historically inconsistent across versions.
12. **Strict-concurrency Sendable warnings from GTMAppAuth (Obj-C bridged)** — likely needs `@preconcurrency import GTMAppAuth`. Trivial fix.

---

*Research completed: 2026-05-24*
*Ready for roadmap: yes*
*Resolved conflicts: 3 (NSPanel level → `.screenSaver`; macOS min → 13 with fallback; OAuth phase position → serial after visual mechanic)*
