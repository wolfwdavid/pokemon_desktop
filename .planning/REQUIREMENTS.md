# Requirements: Pokémon Desktop

**Defined:** 2026-05-24
**Core Value:** Calendar meetings are impossible to miss because a Pokémon physically flies across your screen 5 minutes before each one, carrying a readable banner.

## v1 Requirements

Requirements for v1.0. Each maps to exactly one roadmap phase. Categories follow component boundaries from `research/ARCHITECTURE.md`.

### Shell (menu-bar app foundation)

- [ ] **SHELL-01**: App launches as a menu-bar-only utility — tray icon present, no Dock icon, no Cmd-Tab entry (`LSUIElement = true` + `NSApp.setActivationPolicy(.accessory)`)
- [ ] **SHELL-02**: Menu-bar tray icon opens a SwiftUI popover via `MenuBarExtra(style: .window)`
- [ ] **SHELL-03**: Popover contains a "Test overlay" button and a "Quit" button (full popover content lands in MENU/CAL phases)
- [ ] **SHELL-04**: App targets macOS 13+ (Ventura) and builds with `swift build` from `Package.swift`

### Overlay (the click-through screen-wide panel)

- [ ] **OVRL-01**: A borderless `NSPanel` covers the main display's full frame when shown
- [ ] **OVRL-02**: The panel uses `.screenSaver` window level so it sits above the menu bar AND active fullscreen apps (Keynote, Zoom share, fullscreen Safari)
- [ ] **OVRL-03**: The panel uses `collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]` so it appears on every Space without following workspace switches
- [ ] **OVRL-04**: The panel is fully click-through — the user can click anything underneath the overlay during a fly-by (`ignoresMouseEvents = true` AND `hitTest(_:)` returns `nil` on every overlay subview)
- [ ] **OVRL-05**: Showing the overlay never steals focus from the foreground app (`.nonactivatingPanel` style mask)
- [ ] **OVRL-06**: A "Test overlay" action draws a static rectangle on the panel for 3 seconds — proves the panel works before any sprite/rope code

### Animation (sprite + verlet rope + banner)

- [ ] **ANIM-01**: A sprite (CALayer with pre-decoded `CGImage` frames) animates from off-screen-left to off-screen-right in ~3 seconds at 60fps
- [ ] **ANIM-02**: Pixel art renders crisply at any display scale (`magnificationFilter = .nearest`, frames pre-scaled at load)
- [ ] **ANIM-03**: A verlet-rope physics system (10–12 segments, 15 constraint iterations, time-corrected integration, 0.99 damping) connects the sprite to a banner trailing behind it
- [ ] **ANIM-04**: The banner displays text (event title + countdown) in bold sans-serif, white with 1px black outline, readable at flight speed; long titles truncate to ~50 chars + ellipsis
- [ ] **ANIM-05**: The display-link tick is active only during a fly-by; CPU at idle is ~0% (display link paused, not running)
- [ ] **ANIM-06**: A rope-tuning playground (sliders for segments/iterations/gravity/damping) exists for dev-time visual calibration against `.reel_frames/`
- [ ] **ANIM-07**: An `AnimationTicker` protocol abstracts `NSView.displayLink` (macOS 14+) and `CVDisplayLink` (macOS 13 fallback) so phase-1 ships on both

### Event Source (the seam that lets the visual mechanic ship before OAuth)

- [ ] **SRC-01**: An `EventSource` protocol exposes upcoming events to the trigger scheduler
- [ ] **SRC-02**: A `FakeEventSource` implementation emits a synthetic event every 2 minutes (set to fire 30s in the future) for local development and demo
- [ ] **SRC-03**: A single rolling `DispatchSourceTimer` is armed for the next trigger only (never `UNUserNotificationCenter` — Focus mode would suppress it)
- [ ] **SRC-04**: A "Fly now" button in the popover bypasses scheduling and triggers a fly-by immediately with a fixed test banner
- [ ] **SRC-05**: Sprite picker — user can select from ~10 vendored Pokémon GIFs; choice persists via `@AppStorage`

### Auth (Google OAuth via loopback)

- [ ] **AUTH-01**: User can sign in with Google via the OAuth loopback flow (browser opens, user consents, redirect to `127.0.0.1:<ephemeral port>` completes the round-trip) using `AppAuth-iOS` + PKCE
- [ ] **AUTH-02**: Access and refresh tokens are stored in the macOS Keychain via `GTMAppAuth` (`kSecAttrAccessibleWhenUnlocked`, `kSecAttrSynchronizable = false`)
- [ ] **AUTH-03**: Tokens auto-refresh when the access token is near expiry on the next API call
- [ ] **AUTH-04**: On `invalid_grant` (user revoked, refresh expired), the app clears tokens and surfaces "Sign in again" in the popover — no retry loop
- [ ] **AUTH-05**: User can sign out from the popover — token is revoked via Google's `/revoke` endpoint AND removed from Keychain
- [ ] **AUTH-06**: Google Cloud OAuth client is configured as a Desktop app, stays in "Testing" mode, with David added as test user (acceptable single-user posture)
- [ ] **AUTH-07**: Popover shows the signed-in email when authenticated, and a "Sign in" button when not

### Calendar (real event source replacing the fake one)

- [ ] **CAL-01**: `CalendarSync` polls the user's primary Google Calendar every 60–120 seconds using `events.list?singleEvents=true` (server-side recurrence expansion) with `syncToken` incremental sync
- [ ] **CAL-02**: On `410 Gone`, the sync token is dropped and a full re-sync runs; events are cached locally
- [ ] **CAL-03**: `CalendarSync` implements `EventSource` and replaces `FakeEventSource` at composition root — no other downstream changes
- [ ] **CAL-04**: The trigger scheduler rearms on `NSWorkspace.didWakeNotification`, `NSSystemClockDidChange`, and `NSSystemTimeZoneDidChange` (survives sleep/DST/TZ)
- [ ] **CAL-05**: Each event fires its fly-by exactly once — idempotency set of fired event IDs persists in `UserDefaults` with daily cleanup; restart and re-sync do not double-fire
- [ ] **CAL-06**: Missed-trigger policy — if the trigger time was missed by more than 2 minutes (e.g. Mac asleep through it), the fly-by is dropped, not replayed late
- [ ] **CAL-07**: Edge-case handling: all-day events skipped, declined events skipped, empty-title events fall back to "Upcoming meeting"
- [ ] **CAL-08**: Back-to-back events queue FIFO — if two events trigger within the same fly-by, the second waits for the first to finish
- [ ] **CAL-09**: Popover surfaces sync status — last-sync timestamp, current error state (if any), manual "Refresh now" button
- [ ] **CAL-10**: Banner reads the real event title and countdown ("Meeting with Andrew in 5 min" pattern when the event has a single non-self attendee)

### Polish (login at login, accessibility, distribution)

- [ ] **POL-01**: User can toggle "Launch at login" from the popover; backed by `SMAppService.mainApp.register()` with `.requiresApproval` status surfacing + System Settings deeplink on failure
- [ ] **POL-02**: A parallel `UNUserNotificationCenter` notification fires each time the visual trigger fires, so VoiceOver users get the same information; overlay panel marked `setAccessibilityElement(false)`
- [ ] **POL-03**: Popover controls have VoiceOver labels — next event, today's list, all buttons
- [ ] **POL-04**: Lifecycle hygiene verified — `weak self` in long-lived closures, NotificationCenter observers removed in `deinit`, overlay panel reused (not recreated), display link paused-not-killed at idle; Instruments Leaks clean over an 8-hour run with periodic fly-bys
- [ ] **POL-05**: Build script ad-hoc signs the `.app` (`codesign --sign - --deep --force`); README documents the local-build install path AND the `xattr -dr com.apple.quarantine` workaround if transferring the bundle to another Mac

## v2 Requirements

Acknowledged for future, not in current roadmap.

### Animation polish

- **ANIM-V2-01**: Per-Pokémon flight choreography (Charizard arc, Pikachu run-along-bottom, Lapras drift, Gyarados serpentine) — makes the sprite picker meaningful
- **ANIM-V2-02**: Spawn velocity ramp-up over first ~5 frames to prevent spawn-snap (low-priority polish)

### Calendar UX

- **CAL-V2-01**: User-configurable lead time (1–15 min stepper, default 5)
- **CAL-V2-02**: "Snooze this fly-by" toggle suppresses the next N minutes of fly-bys
- **CAL-V2-03**: Multi-calendar selection (currently primary-only)
- **CAL-V2-04**: Smart sprite per event type via keyword→sprite mapping
- **CAL-V2-05**: Heads-down mode — keyword in current event title suppresses fly-bys
- **CAL-V2-06**: Attendee-aware banner phrasing ("Meeting with X" vs "Team standup" based on attendee count)

### Platform

- **PLAT-V2-01**: Multi-monitor handling (fly-by on the active display, or all displays)
- **PLAT-V2-02**: Sparkle auto-update integration
- **PLAT-V2-03**: Developer ID signing + notarization for redistribution (requires $99/yr Apple Developer Program)

### Other calendars

- **OTHR-V2-01**: Outlook / Microsoft 365 calendar source
- **OTHR-V2-02**: Local `.ics` file import
- **OTHR-V2-03**: macOS EventKit / iCloud Calendar source

## Out of Scope

Explicitly excluded for v1 AND v2. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Ambient walking/idle Pokémon on the desktop | Different product (vscode-pokemon-on-desktop covers it); single-mechanic scope is the design |
| Multiple Pokémon teams, evolution, battles, shiny odds | Game-mechanic creep from vscode-pokemon; legal exposure scales with surface |
| Click/drag/feed interactions with the flying sprite | Breaks the click-through invariant — non-negotiable per Core Value |
| Pokémon cry sound effects on flight start | Per PROJECT.md: user's audio focus belongs to whatever they're doing; visual-only by design |
| In-app event creation or editing | Read-only Calendar consumer; never request write scopes |
| Telemetry, analytics, crash reporting to a server | Single-user app, no backend, no third-party data flows |
| Cloud sync of preferences across devices | Single-device app; defeats the "lives in your menubar" framing |
| Custom sprite upload by end users | Vendored set only; user-supplied sprites are a content-moderation surface |
| Browser extension / web companion | Native macOS only |
| Windows or Linux build | Platform-specific by design |
| Settings/preferences window separate from popover | Popover holds v1's ~5 settings; revisit only if toggle count exceeds 8 |

## Traceability

Each requirement maps to exactly one phase.

| Requirement | Phase | Status |
|-------------|-------|--------|
| SHELL-01 | Phase 1 | Pending |
| SHELL-02 | Phase 1 | Pending |
| SHELL-03 | Phase 1 | Pending |
| SHELL-04 | Phase 1 | Pending |
| OVRL-01 | Phase 1 | Pending |
| OVRL-02 | Phase 1 | Pending |
| OVRL-03 | Phase 1 | Pending |
| OVRL-04 | Phase 1 | Pending |
| OVRL-05 | Phase 1 | Pending |
| OVRL-06 | Phase 1 | Pending |
| ANIM-01 | Phase 2 | Pending |
| ANIM-02 | Phase 2 | Pending |
| ANIM-03 | Phase 2 | Pending |
| ANIM-04 | Phase 2 | Pending |
| ANIM-05 | Phase 2 | Pending |
| ANIM-06 | Phase 2 | Pending |
| ANIM-07 | Phase 2 | Pending |
| SRC-01 | Phase 2 | Pending |
| SRC-02 | Phase 2 | Pending |
| SRC-03 | Phase 2 | Pending |
| SRC-04 | Phase 2 | Pending |
| SRC-05 | Phase 2 | Pending |
| AUTH-01 | Phase 3 | Pending |
| AUTH-02 | Phase 3 | Pending |
| AUTH-03 | Phase 3 | Pending |
| AUTH-04 | Phase 3 | Pending |
| AUTH-05 | Phase 3 | Pending |
| AUTH-06 | Phase 3 | Pending |
| AUTH-07 | Phase 3 | Pending |
| CAL-01 | Phase 4 | Pending |
| CAL-02 | Phase 4 | Pending |
| CAL-03 | Phase 4 | Pending |
| CAL-04 | Phase 4 | Pending |
| CAL-05 | Phase 4 | Pending |
| CAL-06 | Phase 4 | Pending |
| CAL-07 | Phase 4 | Pending |
| CAL-08 | Phase 4 | Pending |
| CAL-09 | Phase 4 | Pending |
| CAL-10 | Phase 4 | Pending |
| POL-01 | Phase 5 | Pending |
| POL-02 | Phase 5 | Pending |
| POL-03 | Phase 5 | Pending |
| POL-04 | Phase 5 | Pending |
| POL-05 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 44 total
- Mapped to phases: 44 ✓
- Unmapped: 0
- Duplicated across phases: 0

---
*Requirements defined: 2026-05-24*
*Last updated: 2026-05-24 after roadmap creation (traceability filled)*
