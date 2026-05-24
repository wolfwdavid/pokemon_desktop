# Architecture Research

**Domain:** Native Swift macOS menu-bar app with transparent screen-wide overlay panel and Google Calendar integration
**Researched:** 2026-05-24
**Confidence:** HIGH for AppKit/NSPanel/activation-policy patterns (stable since macOS 10.x); HIGH for Google Calendar sync semantics; MEDIUM for the MenuBarExtra-vs-AppDelegate hybrid (MenuBarExtra is newer, macOS 13+, and has known sharp edges around programmatic window control); LOW-MEDIUM for exact scheduler-API ergonomics (multiple acceptable approaches — recommendation is opinionated but verifiable on Mac).

> Note on sourcing: WebSearch was unavailable during this research session. Findings below draw on stable, well-documented AppKit / Google Calendar API behavior. Items where training data could be stale are marked **[verify on Mac]**.

---

## TL;DR for the Roadmapper

1. **Hybrid app entry**: SwiftUI `@main App` with `MenuBarExtra` **plus** `NSApplicationDelegateAdaptor` for an `AppDelegate` that owns the overlay `NSPanel`. Pure SwiftUI cannot give us a non-activating, all-Spaces, click-through panel — we need AppKit. Pure AppDelegate works but throws away free MenuBarExtra ergonomics.
2. **Activation policy**: Set `NSApp.setActivationPolicy(.accessory)` in `applicationDidFinishLaunching` (programmatic), **and** set `LSUIElement = true` in `Info.plist` (declarative). They are complementary, not redundant — `LSUIElement` controls Dock presence from launch, `.accessory` is the canonical runtime API and lets you toggle later if you ever want a real window. With both set, the app has zero Dock icon and the popover still works fine.
3. **Overlay window**: One `NSPanel` (not `NSWindow`) configured as: `.borderless` style, `.nonactivatingPanel`, level `.statusBar` (or `.screenSaver` if you want it above the menu bar), `collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]`, `ignoresMouseEvents = true`, `backgroundColor = .clear`, `isOpaque = false`, `hasShadow = false`. Sized to `NSScreen.main.frame`. Owned by the AppDelegate, shown via `orderFrontRegardless()`, hidden via `orderOut(nil)`.
4. **Scheduling**: **Single rolling `DispatchSourceTimer`** targeting the *next* trigger only. On every calendar refresh (or on fire), recompute the next trigger and rearm. Cancellations and reschedules are O(1) — just `cancel()` and rebuild. Do **not** use `UNUserNotificationCenter` as the trigger source (it's a separate UX path and is restricted by Focus modes — we want to bypass that, not honor it). Use `Timer.scheduledTimer` only if you don't care about background-tab drift; `DispatchSourceTimer` with leeway is more predictable.
5. **Calendar sync**: **Polling with `syncToken` (incremental sync)** every 60–120 seconds. Google Calendar push notifications require a publicly reachable HTTPS webhook endpoint — a non-starter for a desktop-only app with no backend. The `syncToken` pattern keeps each poll tiny (delta-only) so the network cost is negligible. Use ETag/`updatedMin` as a safety net.
6. **Module graph** is acyclic; the animator and overlay can be built and shipped end-to-end before real OAuth lands, by feeding a `FakeEventSource` into the `TriggerScheduler`. This is the single most important seam in the project — it lets the entire visual mechanic (the actual product) be validated without ever talking to Google.

---

## System Overview

```
┌───────────────────────────────────────────────────────────────────────────┐
│                       App Process (single process)                         │
│                       LSUIElement=YES, activationPolicy=.accessory         │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  ┌─────────────────────┐         ┌──────────────────────────────────────┐ │
│  │  SwiftUI @main App  │ adapts  │           AppDelegate                │ │
│  │                     │────────▶│  (NSApplicationDelegateAdaptor)      │ │
│  │  MenuBarExtra       │         │                                      │ │
│  │   └─ Popover (UI)   │         │  owns:                               │ │
│  │  Settings scene     │         │   • OverlayWindowController          │ │
│  │   (optional, v2)    │         │   • AppState (root @Observable)      │ │
│  └──────────┬──────────┘         └──────────────────┬───────────────────┘ │
│             │                                       │                      │
│             │ reads AppState                        │ owns AppState        │
│             ▼                                       ▼                      │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │                         AppState (root)                           │    │
│  │  @Published nextEvent: CalendarEvent?                             │    │
│  │  @Published authStatus: .signedOut | .signedIn(email)             │    │
│  │  @Published lastSyncAt: Date?                                     │    │
│  │  @Published isFlying: Bool      (read-only mirror of FlightAnim)  │    │
│  └──┬───────────────┬───────────────┬───────────────┬────────────────┘    │
│     │ reads         │ reads         │ writes        │ writes               │
│     ▼               ▼               ▼               ▼                      │
│  ┌──────────┐  ┌──────────────┐  ┌────────────┐  ┌──────────────────┐    │
│  │ MenuBar  │  │   Overlay    │  │ Calendar   │  │   Trigger        │    │
│  │ Popover  │  │   Window     │  │   Sync     │  │   Scheduler      │    │
│  │ (View)   │  │ Controller   │  │            │  │                  │    │
│  └──────────┘  └──────┬───────┘  └─────┬──────┘  └────────┬─────────┘    │
│                       │                │                   │              │
│                       │ hosts          │ uses              │ fires        │
│                       ▼                ▼                   ▼              │
│              ┌─────────────────┐  ┌──────────────┐  ┌──────────────┐    │
│              │ FlightAnimator  │  │ Calendar     │  │ DispatchSrc  │    │
│              │ (CADisplayLink) │  │   Client     │  │   Timer      │    │
│              │ + VerletRope    │  │ (HTTP + JSON)│  │ (rolling)    │    │
│              └─────────────────┘  └──────┬───────┘  └──────────────┘    │
│                                          │                                │
│                                          ▼                                │
│                                   ┌──────────────┐                        │
│                                   │   Auth       │                        │
│                                   │ Coordinator  │                        │
│                                   │ (OAuth PKCE) │                        │
│                                   └──────┬───────┘                        │
│                                          │                                │
│                                          ▼                                │
│                                   ┌──────────────┐                        │
│                                   │ KeychainStore│                        │
│                                   └──────────────┘                        │
└───────────────────────────────────────────────────────────────────────────┘

         ┌──────────────────────────────────────────────────────┐
         │  External: Google OAuth + Calendar API (HTTPS)        │
         │           loopback redirect 127.0.0.1:<port>          │
         └──────────────────────────────────────────────────────┘
```

---

## Component Responsibilities

| Component | Owns | Responsibility | Notes |
|---|---|---|---|
| **`PokedeskApp` (@main)** | The SwiftUI App scene tree | Declares `MenuBarExtra` and adapts to `AppDelegate`. Holds no business state. | Thin shell. The point is to use SwiftUI for the popover UI, nothing else. |
| **`AppDelegate`** | Lifecycle, `OverlayWindowController`, `AppState` instance | Sets activation policy on launch, instantiates all long-lived services, owns the overlay window because SwiftUI cannot create the kind of `NSPanel` we need. | Wired in via `@NSApplicationDelegateAdaptor`. |
| **`AppState`** | All UI-visible state | Single root `@Observable` (or `ObservableObject`) — next event, auth status, last sync, "is flying" flag. UI subscribes; services write. | One source of truth. Avoid scattered `@StateObject`s. |
| **`MenuBarPopoverView`** | Popover SwiftUI tree | Shows next event, sign-in button, "Fly now" test button, sprite picker. Pure view layer; reads `AppState`, calls service methods exposed by `AppDelegate`. | This is the user's only persistent surface. |
| **`OverlayWindowController`** | The `NSPanel` and its `NSView` host | Creates the panel lazily, configures collection behavior + level + click-through, hosts the `FlightAnimator`'s view, shows/hides on command. Re-resizes to active screen on `NSScreen.didChangeScreenParametersNotification`. | **AppKit, not SwiftUI.** SwiftUI's `Window`/`WindowGroup` can't give us non-activating panels with custom collection behavior. |
| **`FlightAnimator`** | `CADisplayLink`, sprite layer, rope physics | Drives one fly-by from off-left to off-right. Owns the verlet rope solver, advances per-frame, calls completion when off-screen. **Starts the display link on `start()`, stops it on completion** so we burn zero CPU at idle. | The whole product visually lives here. Should accept `(spriteImage, bannerText, completion)` and otherwise be ignorant of everything else. |
| **`VerletRope`** | Particle array + constraints | Pure data structure. ~50 LOC: N particles, distance constraints, gravity, anchor follows sprite. No UIKit/AppKit imports. | Trivially unit-testable. |
| **`TriggerScheduler`** | The rolling `DispatchSourceTimer`, list of upcoming triggers | Given a list of `CalendarEvent`, compute the next `event.start - 5min` that's still in the future, arm a single timer for it. On fire: call the `onTrigger` closure and re-arm. On `update(events:)` call: cancel + recompute + re-arm. | Idempotent. Re-arming on every refresh handles add/move/delete uniformly. |
| **`CalendarSync`** | Sync loop, last `syncToken`, ETag cache | Periodically (every 60–120s) calls `CalendarClient.fetchUpcoming(syncToken:)`, applies deltas, publishes the merged "upcoming events" list to `AppState` and to `TriggerScheduler`. On 410 Gone (sync token invalidated), falls back to full sync. | Independent of UI thread. |
| **`CalendarClient`** | HTTP, JSON decoding, OAuth header injection | Stateless wrapper around `URLSession`. Knows nothing about scheduling or polling. Just: "give me the next N events, here's your sync token". | Mockable behind a protocol — this is the seam for `FakeCalendarClient` in tests. |
| **`AuthCoordinator`** | OAuth loopback flow, token refresh | Opens browser via `NSWorkspace.shared.open(authURL)`. Runs a tiny local HTTP listener on `127.0.0.1:<random port>` to catch the redirect. Exchanges code for tokens (PKCE). Refreshes when expired. Hands tokens to `KeychainStore`. | Per Google's OAuth 2.0 for installed apps: loopback IP redirect is the supported flow. PKCE is mandatory. |
| **`KeychainStore`** | Keychain item read/write | Stores refresh token + access token. Single `service` identifier, `kSecClassGenericPassword`. | Thin wrapper around Security framework. Don't pull in KeychainAccess just for this. |
| **`EventSource` (protocol)** | — | The interface `TriggerScheduler` consumes. `CalendarSync` implements it for real; `FakeEventSource` implements it for development. | **This is the most important seam in the project.** It's why phase ordering can put the visual mechanic before OAuth. |

---

## Answering the Specific Architectural Questions

### Q1. App Entry: SwiftUI `@main App` + MenuBarExtra + AppDelegate adapter (recommended)

**Recommendation:** SwiftUI `@main App` with `MenuBarExtra`, plus `@NSApplicationDelegateAdaptor` for an `AppDelegate`.

```swift
@main
struct PokedeskApp: App {
    @NSApplicationDelegateAdaptor(AppDelegate.self) private var appDelegate
    @StateObject private var state = AppState.shared

    var body: some Scene {
        MenuBarExtra("Pokédesk", systemImage: "sparkles") {
            MenuBarPopoverView()
                .environmentObject(state)
        }
        .menuBarExtraStyle(.window)  // SwiftUI popover, not the native menu
        // No WindowGroup — the overlay is owned by AppDelegate as an NSPanel.
    }
}
```

**Why this hybrid and not one of the alternatives:**

| Option | Verdict | Why |
|---|---|---|
| Pure SwiftUI `MenuBarExtra` only | Not viable | Can't create a non-activating, all-Spaces, click-through `NSPanel`. SwiftUI's `Window`/`WindowGroup` doesn't expose `collectionBehavior`, `level`, or `ignoresMouseEvents` properly. You'd be reaching for `NSApplication.shared.windows` introspection — brittle. |
| Pure AppDelegate + `NSStatusItem` | Works, but more code | You hand-build the status bar item, the popover content view (likely with `NSPopover` or `NSHostingController`), and lose `MenuBarExtra`'s scene-graph integration. ~150 LOC of boilerplate for no gain. |
| **Hybrid (SwiftUI App + AppDelegate adapter)** | **Recommended** | Best of both: SwiftUI builds the popover (free), AppDelegate owns the panel (necessary). The `@NSApplicationDelegateAdaptor` is purpose-built for this. |

**Trade-off / sharp edge [verify on Mac]:** `MenuBarExtra` has had quirks across macOS 13/14/15 around the popover sometimes failing to dismiss on outside-click, and around `.menuBarExtraStyle(.window)` keyboard focus. None are blockers; if encountered, fall back to `NSStatusItem` + `NSPopover` for the menu-bar surface only — the rest of the architecture is unchanged.

### Q2. Window Architecture: How a menu-bar app owns a secondary overlay panel

A menu-bar app can own arbitrarily many `NSWindow`s / `NSPanel`s — there is no rule that menu-bar apps are "single window." The popover (managed by `MenuBarExtra`/`NSPopover`) and the overlay panel are **independent windows** that happen to share a process.

**Ownership:** The `OverlayWindowController` is held as a stored property on `AppDelegate`, instantiated lazily on first fly-by (no point in allocating the panel until needed). It owns:
- One `NSPanel` (full-screen frame on `NSScreen.main`)
- One `NSHostingView` or plain `NSView` whose `layer` hosts the sprite `CALayer` + rope `CAShapeLayer`/`Path` rendering
- One `FlightAnimator` instance

**Lifecycle:**
1. `OverlayWindowController.flyOnce(sprite:, banner:)` is called by `TriggerScheduler` or by the popover's "Fly now" button.
2. Controller creates the panel if needed, sets its frame to `NSScreen.main.frame`, calls `orderFrontRegardless()` (not `makeKeyAndOrderFront` — we never want focus).
3. Controller calls `FlightAnimator.start(...)`.
4. On animation completion, controller calls `panel.orderOut(nil)` (panel stays alive in memory; cheaper than recreating).

**Focus semantics:** The `.nonactivatingPanel` style mask + `ignoresMouseEvents = true` together guarantee:
- App never becomes active (Dock/menu-bar of the front app stays whatever the user was in)
- Clicks pass through to whatever's underneath, even mid-animation
- The panel never appears in `Cmd-Tab` or Mission Control (`.fullScreenAuxiliary` + `.stationary`)

**Canonical config** (HIGH confidence — this exact config is used by Bartender, BetterTouchTool, AirBuddy, etc.):

```swift
let panel = NSPanel(
    contentRect: NSScreen.main!.frame,
    styleMask: [.borderless, .nonactivatingPanel],
    backing: .buffered,
    defer: false
)
panel.level = .statusBar               // above normal windows; .screenSaver if you want above menu bar too
panel.collectionBehavior = [
    .canJoinAllSpaces,                 // appears on every Space
    .stationary,                       // doesn't move when Spaces switch
    .fullScreenAuxiliary,              // appears over full-screen apps
    .ignoresCycle                      // not in Cmd-` window cycle
]
panel.isOpaque = false
panel.backgroundColor = .clear
panel.hasShadow = false
panel.ignoresMouseEvents = true
panel.isMovable = false
panel.hidesOnDeactivate = false
panel.isFloatingPanel = true
```

### Q3. Activation Policy: `LSUIElement` AND `.accessory` (both, not either-or)

**Recommendation:** Set **both**.

- **`LSUIElement = true`** in `Info.plist`: declarative, takes effect *before* `main()` runs. Prevents the Dock icon from ever flashing on launch.
- **`NSApp.setActivationPolicy(.accessory)`** in `applicationDidFinishLaunching`: the canonical runtime API. With `LSUIElement` already set this is technically redundant on launch, **but** it's the documented way and gives you the option to call `.regular` later (e.g., if you ever add a real Preferences window and want it to focus correctly) without re-launching.

Either alone works for the "zero Dock presence" requirement. Both together is the belt-and-suspenders pattern and is what mature menu-bar apps (Rectangle, Stats, Maccy) do.

**Why not `.prohibited`?** `.prohibited` (a.k.a. `LSBackgroundOnly`) means *no UI at all* — would break the popover and the overlay. `.accessory` is the menu-bar-app activation policy.

**Popover still works fine** with `.accessory` — the popover is a `NSPanel` attached to the status item, not a regular window.

### Q4. Scheduling: Single Rolling `DispatchSourceTimer`

**Recommendation:** One `DispatchSourceTimer`, always armed for the *next* trigger. Recompute and rearm on every calendar refresh or after a fire.

```swift
final class TriggerScheduler {
    private var timer: DispatchSourceTimer?
    private var upcoming: [CalendarEvent] = []
    var onTrigger: ((CalendarEvent) -> Void)?

    func update(events: [CalendarEvent]) {
        self.upcoming = events
        rearm()
    }

    private func rearm() {
        timer?.cancel()
        timer = nil

        let now = Date()
        guard let next = upcoming
            .map { (event: $0, fireAt: $0.start.addingTimeInterval(-300)) }
            .filter { $0.fireAt > now }
            .min(by: { $0.fireAt < $1.fireAt })
        else { return }

        let interval = next.fireAt.timeIntervalSince(now)
        let t = DispatchSource.makeTimerSource(queue: .main)
        t.schedule(deadline: .now() + interval, leeway: .milliseconds(500))
        t.setEventHandler { [weak self] in
            self?.onTrigger?(next.event)
            self?.rearm()  // re-arm for the one after
        }
        t.resume()
        self.timer = t
    }
}
```

**Why this and not the alternatives:**

| Approach | Verdict | Why |
|---|---|---|
| `Timer.scheduledTimer` | Acceptable | Tied to run loop modes; can drift if the run loop is busy. Fine for 5-min granularity but `DispatchSourceTimer` is strictly better. |
| **`DispatchSourceTimer` (rolling, single)** | **Recommended** | GCD-based, predictable, `leeway` lets the kernel coalesce wakeups for battery. Cancellation is one call. |
| `DispatchSourceTimer` per event | Wasteful | If user has 30 events today, that's 30 timers. Single rolling timer is strictly simpler. |
| `NSBackgroundActivityScheduler` | Wrong tool | Designed for opportunistic background work ("sometime in this window"), not precise deadlines. Will fire late. |
| `UNUserNotificationCenter` scheduled notifications | **Wrong tool here** | These are user-facing notifications routed through NotificationCenter UI, suppressed by Focus modes, and require the user to grant notification permission. We're not showing a notification — we're triggering an animation. Using UN as our trigger source means Focus/DND will silently kill the product's only feature. Avoid. |
| `EKEventStore` + EventKit reminders | Wrong tool | EventKit is for iCal/Reminders, not Google Calendar (without a CalDAV bridge). Even with a bridge, it's a heavier dep for no gain. |

**Cancellation semantics:** Trivially handled by the "rearm on every refresh" loop. When `CalendarSync` notices an event moved or was deleted, it pushes the new event list to `TriggerScheduler.update(events:)`, which cancels the existing timer and recomputes from scratch. **No need to track per-event timer handles** — that's the whole reason for the rolling-timer pattern.

**Edge cases to handle [verify on Mac]:**
- **Sleep/wake**: GCD timers do *not* fire while the Mac is asleep, and on wake the next deadline may be in the past. Subscribe to `NSWorkspace.didWakeNotification` and call `rearm()` — any "missed" trigger whose fireAt is now past is dropped (acceptable: if you were asleep 5min before a meeting, popping a sprite as you wake helps nobody).
- **Clock changes**: Subscribe to `Notification.Name.NSSystemClockDidChange` and `rearm()`.
- **Time zone changes**: Subscribe to `NSSystemTimeZoneDidChange` and `rearm()`.

### Q5. Calendar Sync: Polling + `syncToken`, not push

**Recommendation:** Poll every 60–120 seconds with incremental sync (`syncToken`). Do NOT use Google Calendar push notifications.

**Why polling beats push for this app (HIGH confidence):**

Google Calendar push notifications (the "watch" API) deliver event changes via an HTTPS POST to a webhook URL **you provide and Google must be able to reach**. This requires:
1. A publicly routable HTTPS endpoint (so: a backend server, or ngrok-style tunnel — neither is acceptable for a desktop-only app).
2. Domain ownership verification for the receiving domain.
3. Channel renewal every ~1 week.

The product is a single-user desktop app with no backend. Push is architecturally off the table.

**Incremental sync via `syncToken` is the right call (HIGH confidence):**

1. First call: `events.list` with `timeMin=now`, `singleEvents=true`, `orderBy=startTime`, `maxResults=50`. Response includes `nextSyncToken`.
2. Subsequent calls: `events.list` with **only** `syncToken=<last token>`. Response contains only changed events (added, modified, cancelled — cancelled events have `status: "cancelled"`).
3. On `410 Gone` (sync token expired, happens after ~7 days idle or on certain server-side changes): drop the token, do a full resync.

**Polling cadence:** 60–120 seconds is the sweet spot.
- 5-minute trigger lead means any change made >5min before its target event still gets caught.
- If the user adds an event starting in <5min, we have ~60–120s to notice — that's a fundamentally unfixable race for any polling architecture. (Acceptable; this is a single-user app and the user can manually fly-now.)
- Quota: Calendar API allows ~1M queries/day per project. At 60s polling that's 1440 calls/day. Not even close to the limit.

**Reduce polling under inactivity:** When the screen is locked (`NSWorkspace.screenIsLockedNotification`) or the system is on battery and idle, you can extend polling to 5+ minutes. Optional optimization for v2.

### Q6. Module Boundaries & Dependency Graph

```
                       ┌─────────────────────┐
                       │     AppDelegate     │
                       │  (composition root) │
                       └──────────┬──────────┘
                                  │ instantiates & wires
        ┌────────────────────┬────┴────┬─────────────────────┐
        ▼                    ▼         ▼                     ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   AppState   │   │  MenuBar     │   │ OverlayWindow│   │   Trigger    │
│              │◀──│  Popover     │   │  Controller  │   │   Scheduler  │
│  (observable)│   │  (SwiftUI)   │   │              │   │              │
└──────▲───────┘   └──────────────┘   └──────┬───────┘   └──────┬───────┘
       │                                     │ owns             │ fires
       │ writes                              ▼                  │
       │                            ┌──────────────┐            │ "fly now
       │                            │FlightAnimator│◀───────────┘  for X"
       │                            └──────┬───────┘
       │                                   │ uses
       │                                   ▼
       │                            ┌──────────────┐
       │                            │  VerletRope  │
       │                            └──────────────┘
       │
       │ writes (nextEvent, lastSyncAt)
       │
┌──────┴───────┐         pushes events       ┌──────────────┐
│  Calendar    │────────────────────────────▶│  Trigger     │
│    Sync      │                             │  Scheduler   │ (same as above)
└──────┬───────┘                             └──────────────┘
       │ uses
       ▼
┌──────────────┐    OAuth header   ┌──────────────┐
│  Calendar    │──────────────────▶│    Auth      │
│   Client     │   (token from)    │ Coordinator  │
└──────┬───────┘                   └──────┬───────┘
       │                                  │ reads/writes tokens
       │ HTTPS                            ▼
       ▼                           ┌──────────────┐
  Google Calendar API              │ KeychainStore│
                                   └──────────────┘
```

**Acyclicity invariants (all enforceable by module visibility):**
- `FlightAnimator` knows nothing about calendars, OAuth, or AppState. Pure rendering.
- `VerletRope` is pure data structure; imports `Foundation` and `CoreGraphics`, nothing else.
- `CalendarClient` knows nothing about scheduling or display.
- `TriggerScheduler` knows nothing about HTTP or calendar formats — it consumes a `[CalendarEvent]` and calls a closure on fire.
- `KeychainStore` is the only writer to the Keychain.
- **`AppState` is read by views and `Calendar Sync`; written only by `AppDelegate`-resolved services.** Views never mutate it directly.

**The `EventSource` seam:**

```swift
protocol EventSource {
    func subscribe(_ handler: @escaping ([CalendarEvent]) -> Void)
}

final class CalendarSync: EventSource { /* real Google polling */ }
final class FakeEventSource: EventSource {
    // emits a fake event 30s from now, every 2 minutes; for local dev
}
```

`TriggerScheduler` is wired to an `EventSource`. In dev, `AppDelegate` injects `FakeEventSource`. In production, `CalendarSync`. **This is what enables Phase 2 (animation) to ship before Phase 4 (OAuth).**

### Q7. Suggested Build Order

The single most important architectural insight for the roadmap: **the visual mechanic can be built and validated end-to-end before any Google integration exists**, because of the `EventSource` seam. Here's the build order with rationale.

| # | Phase | What ships | Why it's first | What's stubbed |
|---|---|---|---|---|
| 1 | **App shell** | Xcode project, `@main App`, `MenuBarExtra` with a static popover ("Hello"), `AppDelegate` adapter, `LSUIElement` + `.accessory` set, app launches with no Dock icon | Foundational. Validates: project builds, no Dock presence, popover opens. | Everything inside the popover. |
| 2 | **OverlayWindowController + click-through panel** | A `NSPanel` covering the screen with a static colored rectangle, shown via a "Test overlay" button in the popover. Click-through verified (user can click underneath while it's up). All-Spaces verified (swipe to another Space, overlay still there). | This is the trickiest macOS-specific gotcha in the entire project. **Get the panel config right before building anything on top of it.** If `.canJoinAllSpaces` / `ignoresMouseEvents` / `.nonactivatingPanel` don't behave as expected on the user's macOS version, we want to discover that on day one, not week three. | No animation yet. Just a solid rectangle. |
| 3 | **FlightAnimator + VerletRope** | Sprite (one hardcoded GIF) flies left-to-right across the panel in ~3s, rope trails behind with banner text "Hello world". Triggered by "Fly now" button. CADisplayLink starts on fly, stops on completion (verify with Activity Monitor: 0% CPU at idle). | **This is the entire product visually.** If this works and feels right, the product works. We must validate the look before investing in any backend. | No real events. Banner text is hardcoded. |
| 4 | **TriggerScheduler + FakeEventSource** | Rolling `DispatchSourceTimer` fires on schedule from a fake event source emitting "fake event in 30s". Fires the animation with the fake event's title. | Validates scheduler correctness, cancellation, sleep/wake handling. Plug-compatible with the real source coming in Phase 6. | No HTTP. |
| 5 | **KeychainStore + AuthCoordinator** | Google sign-in works via loopback OAuth, tokens persisted in Keychain, refresh works on next launch. Popover shows signed-in email. | Independent of the animation pipeline. Can be built in parallel with phases 2–4 if there's a second worker. | No calendar fetches yet. |
| 6 | **CalendarClient + CalendarSync (replaces FakeEventSource)** | Real events from Google, `syncToken` incremental sync, `TriggerScheduler` now fed by real data. | Last because: with phases 1–5 done, this is "swap one implementation of `EventSource` for another." If `EventSource` was designed right in phase 4, this is mechanical. | None. |
| 7 | **Polish** | Sprite picker, launch-at-login (`SMAppService.mainApp.register()`), screen-change handling, sleep/wake handling, error states in the popover. | Polish always last. | — |

**Rationale for ordering:**
- **Risk-first**: Phase 2 (the panel) is the highest-risk macOS-specific work. Discover platform surprises before they cascade.
- **Demo-first**: After phase 3, you have a thing to show the user — the entire visual product, on a button press. Feedback can drive sprite choice, animation duration, rope feel, etc., **before** real calendar data is gating progress.
- **Seam-driven**: Phase 4 is what justifies "the animator can be built before real calendar integration" — the `EventSource` protocol makes phase 6 a swap, not a rewrite.
- **OAuth in parallel**: Phase 5 has zero dependency on phases 2–4. If you have a quiet hour, start it.

### Q8. Data Flow & State Ownership

**One root state object** (`AppState`), services write to it, views observe it. Animator owns its own ephemeral animation state (not in `AppState`).

| State | Lives in | Written by | Read by |
|---|---|---|---|
| `nextEvent: CalendarEvent?` | `AppState` | `CalendarSync` (after each poll) | `MenuBarPopoverView` (display), `TriggerScheduler` (rearm) |
| `authStatus: AuthStatus` | `AppState` | `AuthCoordinator` (after sign-in / token refresh / sign-out) | `MenuBarPopoverView` (show signed-in email or sign-in button) |
| `lastSyncAt: Date?` | `AppState` | `CalendarSync` | `MenuBarPopoverView` (debug/status display) |
| `isFlying: Bool` | `AppState` (mirror) | `OverlayWindowController` (set true on start, false on completion) | `MenuBarPopoverView` (optional: disable "Fly now" button while flying) |
| Sprite particles, rope particle positions, animation `t` | `FlightAnimator` (private) | `FlightAnimator` (per `CADisplayLink` tick) | Only `FlightAnimator`'s own draw code |
| Refresh token, access token, expiry | Keychain (via `KeychainStore`) | `KeychainStore` (called by `AuthCoordinator`) | `CalendarClient` (reads access token before each request, asks `AuthCoordinator` to refresh on 401) |
| `syncToken` (last) | `UserDefaults` (or `AppState` if you want it visible) | `CalendarSync` | `CalendarSync` |
| Upcoming events list (full, not just next) | `CalendarSync` (private) + pushed to `TriggerScheduler` | `CalendarSync` | `TriggerScheduler` |

**Keychain writer rule:** `KeychainStore` is the **only** type that calls `SecItemAdd`/`SecItemUpdate`/`SecItemDelete`. Everyone else goes through it. Prevents two layers fighting over the same item.

**Data flow on a fire:**

```
T-5:00:00.000  CalendarSync polls Google with syncToken (60s loop)
               → no changes, no-op

T-0:00:00.500  DispatchSourceTimer fires (in TriggerScheduler)
               → calls onTrigger(event) closure (set by AppDelegate)
               → AppDelegate calls OverlayWindowController.flyOnce(
                     sprite: state.selectedSprite,
                     banner: "Meeting with \(event.title) in 5 min"
                 )
               → OverlayWindowController ensures panel exists, sizes to screen,
                 orderFrontRegardless()
               → starts FlightAnimator
               → AppState.isFlying = true

T-0:00:03.500  FlightAnimator completion fires
               → OverlayWindowController calls panel.orderOut(nil)
               → AppState.isFlying = false
               → TriggerScheduler.rearm() (already called immediately after fire)
               → CADisplayLink stops (verify 0% CPU)
```

---

## Recommended Project Structure

```
Pokedesk/
├── Pokedesk.xcodeproj
├── Pokedesk/
│   ├── PokedeskApp.swift            # @main App, MenuBarExtra
│   ├── AppDelegate.swift            # composition root, owns OverlayWC, sets policy
│   ├── AppState.swift               # @Observable / ObservableObject root
│   │
│   ├── MenuBar/
│   │   ├── MenuBarPopoverView.swift # SwiftUI view inside MenuBarExtra
│   │   ├── EventRow.swift
│   │   └── SignInButton.swift
│   │
│   ├── Overlay/
│   │   ├── OverlayWindowController.swift  # NSPanel config + lifecycle
│   │   ├── FlightAnimator.swift           # CADisplayLink, sprite movement
│   │   ├── VerletRope.swift               # pure data (testable in isolation)
│   │   └── SpriteLayer.swift              # CALayer-based GIF playback
│   │
│   ├── Scheduling/
│   │   ├── TriggerScheduler.swift         # rolling DispatchSourceTimer
│   │   └── EventSource.swift              # protocol + FakeEventSource
│   │
│   ├── Calendar/
│   │   ├── CalendarSync.swift             # poll loop, syncToken, EventSource impl
│   │   ├── CalendarClient.swift           # URLSession + JSON
│   │   ├── CalendarEvent.swift            # model
│   │   └── GoogleAPITypes.swift           # raw response shapes
│   │
│   ├── Auth/
│   │   ├── AuthCoordinator.swift          # OAuth loopback + PKCE
│   │   ├── LoopbackServer.swift           # tiny local HTTP listener
│   │   └── KeychainStore.swift            # Security framework wrapper
│   │
│   ├── Resources/
│   │   ├── Sprites/                       # vendored GIFs
│   │   └── Assets.xcassets
│   │
│   └── Info.plist                          # LSUIElement = YES
│
└── PokedeskTests/
    ├── VerletRopeTests.swift               # pure data; trivial
    ├── TriggerSchedulerTests.swift         # uses fake clock + FakeEventSource
    ├── CalendarSyncTests.swift             # uses mock CalendarClient
    └── KeychainStoreTests.swift            # uses test access group
```

**Structure rationale:**
- **Top-level grouping by capability** (`MenuBar/`, `Overlay/`, `Scheduling/`, `Calendar/`, `Auth/`) maps 1:1 to the dependency graph. Easy to enforce that, e.g., nothing in `Overlay/` imports anything from `Calendar/`.
- **`AppState` and `AppDelegate` at the top** signals "these are the composition root" — newcomers find the wiring quickly.
- **Tests parallel the structure**, and the three highest-value ones (`VerletRope`, `TriggerScheduler`, `CalendarSync`) have no UI dependencies — they're pure logic and run in <1s.

---

## Architectural Patterns

### Pattern 1: Composition Root in `AppDelegate`

**What:** All long-lived services are instantiated and wired together in one place — `AppDelegate.applicationDidFinishLaunching`. No global singletons (other than `AppState.shared` if you must).

**Why for this project:** A menu-bar app has exactly one of everything. DI containers are overkill; passing dependencies down through SwiftUI's environment is awkward for non-View consumers. A 30-line `applicationDidFinishLaunching` that news up every service and connects them by setting closures and protocol properties is the most legible option.

```swift
final class AppDelegate: NSObject, NSApplicationDelegate {
    var overlayWC: OverlayWindowController!
    var scheduler: TriggerScheduler!
    var sync: CalendarSync!
    var auth: AuthCoordinator!

    func applicationDidFinishLaunching(_ notification: Notification) {
        NSApp.setActivationPolicy(.accessory)

        let keychain = KeychainStore()
        auth = AuthCoordinator(keychain: keychain)
        let client = CalendarClient(auth: auth)
        sync = CalendarSync(client: client, state: AppState.shared)

        scheduler = TriggerScheduler()
        scheduler.onTrigger = { [weak self] event in
            self?.overlayWC.flyOnce(
                sprite: AppState.shared.selectedSprite,
                banner: "Meeting with \(event.title) in 5 min"
            )
        }
        sync.subscribe { events in scheduler.update(events: events) }

        overlayWC = OverlayWindowController()

        sync.start()  // begins polling
    }
}
```

### Pattern 2: Lazy NSPanel Creation

**What:** Don't create the overlay panel until first use. Creating an `NSPanel` with a full-screen frame is cheap but not free, and there's no benefit to having it allocated before the first fly-by.

```swift
final class OverlayWindowController {
    private var panel: NSPanel?

    func flyOnce(sprite: NSImage, banner: String) {
        let panel = self.panel ?? makePanel()
        self.panel = panel
        panel.setFrame(NSScreen.main!.frame, display: false)
        panel.orderFrontRegardless()
        animator.start(sprite: sprite, banner: banner) { [weak self] in
            self?.panel?.orderOut(nil)
        }
    }
}
```

**Trade-off:** First fly-by has a tiny startup cost (~10ms) for panel allocation. Negligible.

### Pattern 3: CADisplayLink Only While Animating

**What:** The display link is started at the beginning of a fly-by and stopped at the end. **Never run a display link at idle.** This is the difference between "0% CPU when idle" (acceptable) and "constant 5% CPU" (will get the app uninstalled).

```swift
final class FlightAnimator {
    private var displayLink: CADisplayLink?

    func start(sprite: NSImage, banner: String, completion: @escaping () -> Void) {
        let link = CADisplayLink(target: self, selector: #selector(tick))
        link.add(to: .main, forMode: .common)
        self.displayLink = link
        // ... store completion, t0, sprite, banner ...
    }

    @objc private func tick() {
        // advance t, update sprite position, step rope, redraw
        if t >= 1.0 {
            displayLink?.invalidate()
            displayLink = nil
            completion?()
        }
    }
}
```

**[verify on Mac]:** `CADisplayLink` on macOS landed in macOS 14. For macOS 13 (our minimum), use `CVDisplayLink` (older C-style API) or fall back to a `DispatchSourceTimer` at 60Hz. If we decide to bump the minimum to macOS 14, `CADisplayLink` is the cleaner choice.

### Pattern 4: Rolling Single Timer (Reschedule on Every Update)

See Q4 above. The pattern is: never track per-event timer handles; always have exactly one armed timer for the next trigger and rearm on any change.

### Pattern 5: Protocol Seam for the Event Source

See Q6 (`EventSource` protocol). Pure form: define behavior, swap implementation. Enables shipping the visual mechanic before OAuth.

---

## Anti-Patterns

### Anti-Pattern 1: Using `UNUserNotificationCenter` as the trigger

**What people do:** Schedule a `UNCalendarNotificationTrigger` 5 minutes before each event, with a custom notification content that the app intercepts to launch the animation.

**Why it's wrong:** Notifications are user-facing UI. They're suppressed by Focus modes, require notification permission, and the user gets *two* signals (the system banner AND the sprite). The app's job is to display the sprite, not to ask the system to notify the user that we'd like to display the sprite.

**Do this instead:** `DispatchSourceTimer`. Direct, in-process, ignores Focus by design (which is what we want — we are the sprite system, not a normal notification).

### Anti-Pattern 2: Using a regular `NSWindow` for the overlay

**What people do:** `NSWindow` with `.borderless` style mask.

**Why it's wrong:** `NSWindow` activates the app on show, which steals focus from the user's current app — even if the window itself is click-through, you'll see the active app's menu bar flicker, and any "key window" assumptions in the user's current app break. Cmd-Tab will start including the overlay.

**Do this instead:** `NSPanel` with `.nonactivatingPanel` style mask. Panels are explicitly designed to not steal activation.

### Anti-Pattern 3: One `DispatchSourceTimer` per event

**What people do:** Iterate through all 30 of today's events and schedule a separate timer for each.

**Why it's wrong:** Cancellation when an event moves/deletes becomes a bookkeeping problem (which timer was for which event?). On every refresh you have to diff old vs new timer set.

**Do this instead:** One rolling timer. On every refresh, cancel and recompute. O(n) cost per refresh is negligible (n < 100 events) and the code is trivial.

### Anti-Pattern 4: SwiftUI `Window` for the overlay

**What people do:** Add a `Window("Overlay") { OverlayView() }` scene and try to configure it through `.windowStyle`, `.windowLevel`, etc.

**Why it's wrong:** SwiftUI's window configuration is intentionally limited and doesn't expose `collectionBehavior`, `ignoresMouseEvents`, `nonactivatingPanel`, or the full `level` enum. You end up groveling through `NSApplication.shared.windows` to find your window and reconfigure it, which is brittle across SwiftUI releases.

**Do this instead:** `NSPanel` owned by `AppDelegate`. SwiftUI inside the panel (via `NSHostingView`) if you want; just don't let SwiftUI own the window.

### Anti-Pattern 5: Putting the animation state in `AppState`

**What people do:** Add `@Published var spriteX: CGFloat`, `@Published var ropeParticles: [...]` to the root state object.

**Why it's wrong:** SwiftUI views observing `AppState` will recompute their body 60 times per second during a fly-by. Frame drops, wasted CPU, and the rope particles are not UI state.

**Do this instead:** Animation state stays inside `FlightAnimator` as private properties. Only `isFlying: Bool` is mirrored to `AppState` (and that flips twice per fly-by, not 60 times per second).

### Anti-Pattern 6: Polling Google with full `events.list` every minute

**What people do:** Hit `events.list?timeMin=now&maxResults=50` every poll.

**Why it's wrong:** Wastes bandwidth (full event payload every minute), eats quota faster, slower. And you have to diff client-side to know what changed.

**Do this instead:** First call gets `nextSyncToken`. Every subsequent call uses `syncToken=...` and gets only the deltas. Handle 410 Gone by re-doing the initial sync.

### Anti-Pattern 7: Storing OAuth tokens in `UserDefaults`

**What people do:** "It's just a desktop app, who cares."

**Why it's wrong:** `UserDefaults` is a plist on disk, world-readable inside the user's home directory. Any other app/process running as that user can read it. Refresh tokens are long-lived and grant access to the user's calendar.

**Do this instead:** `KeychainStore` (Security framework, `kSecClassGenericPassword`). One thin wrapper, ~40 LOC. Tokens are encrypted at rest and access is gated by the keychain.

---

## Data Flow Summary

### Boot

```
launch → LSUIElement keeps Dock empty
       → @main App constructs scene
       → AppDelegate.applicationDidFinishLaunching
           → NSApp.setActivationPolicy(.accessory)
           → instantiate KeychainStore → AuthCoordinator
           → instantiate CalendarClient(auth:) → CalendarSync
           → instantiate TriggerScheduler, wire onTrigger closure
           → instantiate OverlayWindowController (panel created lazily)
           → CalendarSync.start()
       → MenuBarExtra appears in menu bar
```

### Steady state (no event in next 5 min)

```
every 60s:  CalendarSync polls → updates AppState.nextEvent
                                → calls scheduler.update(events:)
                                → scheduler rearms timer for next fireAt
            zero CPU otherwise
```

### Fire

```
timer fires → scheduler.onTrigger(event)
            → AppDelegate's closure calls OverlayWC.flyOnce(...)
            → panel.orderFrontRegardless()
            → FlightAnimator.start() → CADisplayLink begins ticking
            → AppState.isFlying = true
            → ~3 seconds of ticks → animator completion
            → panel.orderOut(nil)
            → AppState.isFlying = false
            → CADisplayLink invalidated (CPU back to 0)
            → scheduler.rearm() for the next trigger
```

### User signs in

```
popover SignInButton tapped
  → AuthCoordinator.signIn()
      → starts LoopbackServer on 127.0.0.1:<port>
      → NSWorkspace.shared.open(googleAuthURL with redirect_uri=loopback)
      → user logs in in browser
      → Google redirects to loopback → AuthCoordinator gets code
      → exchanges code for tokens (PKCE)
      → KeychainStore.save(refresh, access, expiry)
      → AppState.authStatus = .signedIn(email)
  → CalendarSync notices authStatus change → begins polling
```

---

## Testability — What Can Be Tested Without Real OAuth

This is critical for the project because Claude is on Windows and the test loop is via the user on Mac. Maximizing the surface that can be exercised without OAuth roundtrips matters.

| Component | Test strategy | Needs Google? |
|---|---|---|
| `VerletRope` | Pure unit tests (XCTest). Set up particles, step, assert positions/constraints. | No |
| `TriggerScheduler` | Inject a fake clock; assert timer fires at expected delays; assert rearm on update. | No |
| `CalendarSync` | Mock `CalendarClient` returning canned JSON responses (including `syncToken` rotation, `410 Gone`, cancelled events). Assert correct event list pushed to `EventSource` subscribers. | No |
| `CalendarClient` | Integration test with `URLSession`'s mock URL protocol returning recorded fixtures. | No |
| `KeychainStore` | Test with a test access group. Round-trip a token, assert read returns it. | No |
| `OverlayWindowController` panel config | Manual: launch app, hit "Test overlay" button, swipe Spaces, click underneath. | No |
| `FlightAnimator` | Manual: hit "Fly now" with a fake banner string. Verify 60fps and CPU returns to 0 after. | No |
| `AuthCoordinator` loopback flow | Manual: actual Google sign-in. Hard to mock end-to-end; not worth it. | **Yes** |
| End-to-end (real event triggers real fly) | Manual: create a calendar event 6 minutes out, wait. | **Yes** |

**Practically:** the entire app except the final OAuth E2E test can be developed and validated with `FakeEventSource` + fixtures. This is why the build order in Q7 puts OAuth *after* the visual mechanic is proven.

---

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---|---|---|
| Google OAuth 2.0 (installed app flow) | Loopback redirect (`http://127.0.0.1:<random port>/callback`) + PKCE. Browser via `NSWorkspace.shared.open`. | Google deprecated the OOB (out-of-band, copy-paste) flow in 2022; loopback is the only supported native-app flow. PKCE is mandatory. |
| Google Calendar API v3 | `URLSession` HTTPS calls with `Authorization: Bearer <access_token>`. `events.list` with `syncToken` for incremental sync. | Read-only scope: `https://www.googleapis.com/auth/calendar.readonly`. |
| Google API client library | **Skip it.** Use raw `URLSession`. | The official `google-api-objectivec-client-for-rest` and Swift wrappers are heavy and ObjC-flavored. We hit two endpoints (token + events.list). Raw `URLSession` is ~80 LOC and easier to debug. |

### Internal Boundaries

| Boundary | Communication | Notes |
|---|---|---|
| `MenuBarPopoverView` ↔ `AppState` | SwiftUI `@EnvironmentObject` / observation | One-way: view reads, service writes |
| `MenuBarPopoverView` ↔ `AppDelegate` | Method calls on actions (e.g., "Fly now" button calls a closure passed into the view) | Avoid views directly importing service types |
| `CalendarSync` → `TriggerScheduler` | Direct method call: `scheduler.update(events:)` | One-shot push on each refresh |
| `TriggerScheduler` → `OverlayWindowController` | `onTrigger` closure set by `AppDelegate` | Decoupled; scheduler doesn't import overlay types |
| `OverlayWindowController` → `FlightAnimator` | Direct, internal to `Overlay/` module | They're siblings in the same capability |
| `CalendarClient` → `AuthCoordinator` | Protocol (`TokenProvider`) for "give me a valid access token, refresh if needed" | Lets `CalendarClient` be tested with a fake token provider |
| Everything → Keychain | Via `KeychainStore` only | Single writer rule |

---

## Scaling Considerations

This is a single-user desktop app. "Scaling" means: how does it behave with *many calendar events*, *many Spaces*, *long uptime*, *low battery*?

| Scale dimension | Behavior at high values | Concern? |
|---|---|---|
| Events on calendar today | Rolling timer is O(n) to compute next, n=100 is nothing | No |
| Days of uptime | `syncToken` works fine for weeks; `DispatchSourceTimer` is fine indefinitely. Sleep/wake handling matters. | Low |
| Number of Spaces | `.canJoinAllSpaces` + `.stationary` handles arbitrarily many | No |
| Battery | Polling once per minute + zero-CPU idle + only-display-link-while-flying = battery cost is *probably* indistinguishable from idle. **[verify on Mac]** with Activity Monitor's Energy tab. | Worth measuring |
| Multi-monitor | v1 ships single-display (per PROJECT.md). The panel attaches to `NSScreen.main`. Multi-monitor (panel per screen) is v2. | Out of scope |

### Scaling Priorities

1. **First "bottleneck": battery while idle.** If anything is wrong, this is where it shows up. Mitigation: aggressive use of `leeway` on the timer, no `CADisplayLink` at idle, polling cadence tunable. Measure with Activity Monitor.
2. **Second: clock drift / sleep handling.** If the app misses a fire after wake from sleep, it's not catastrophic but it's the product failing at its one job. Mitigation: subscribe to `NSWorkspace.didWakeNotification` and rearm.

---

## Sources

- AppKit `NSPanel` / `NSWindow.CollectionBehavior` — Apple Developer documentation (training data, HIGH confidence; these APIs have been stable since macOS 10.6).
- `NSApplication.ActivationPolicy` and `LSUIElement` — Apple "Bundle Resources" and `NSApplication` docs (HIGH).
- SwiftUI `MenuBarExtra` — Apple Developer docs, introduced macOS 13 (MEDIUM; behavior has had quirks across 13/14/15 — **[verify on Mac]**).
- Google Calendar API v3 `events.list` and incremental sync (`syncToken`, 410 Gone semantics) — Google Calendar API documentation (HIGH).
- Google OAuth 2.0 for installed/native apps — Google Identity docs, "OAuth 2.0 for Mobile & Desktop Apps", loopback IP flow + PKCE requirement (HIGH).
- `DispatchSourceTimer` semantics, `leeway`, GCD timer behavior across sleep — Apple Dispatch documentation + GCD source (HIGH for semantics, MEDIUM for sleep-wake specifics — **[verify on Mac]**).
- `CADisplayLink` on macOS — added in macOS 14; for macOS 13 use `CVDisplayLink` (MEDIUM — verify minimum target on Mac).
- Reference apps demonstrating the patterns above (training-data knowledge): Bartender, Rectangle, Stats, Maccy, AirBuddy.
- WebSearch was **not** available during this research. All "[verify on Mac]" tags should be confirmed by a quick Mac test before deep investment.

---
*Architecture research for: Native Swift macOS menu-bar app with overlay panel and Google Calendar integration*
*Researched: 2026-05-24*
