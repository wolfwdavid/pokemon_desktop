# Pitfalls Research

**Domain:** Native Swift macOS menu-bar app with full-screen click-through animated overlay + Google Calendar OAuth + sprite-with-verlet-rope animation
**Researched:** 2026-05-24
**Confidence:** MEDIUM (training-data + community-knowledge based; web verification was unavailable during research, so confidence is downgraded one notch across the board. Anything tagged **VERIFY** below is a known-risk claim the user/Mac-side should sanity-check on real hardware before locking the design.)

> **Reading note for the roadmapper:** Every Critical pitfall here has a "Phase to address" tag using these short names: **Overlay**, **OAuth**, **Scheduler**, **Animation**, **Distribution**, **MenuBar**, **Energy**. Map those to whatever the roadmap phases end up named.

---

## Critical Pitfalls

### Pitfall 1: NSWindow vs NSPanel — the wrong base class makes "always on top across Spaces" impossible without ugly hacks

**What goes wrong:**
Developer reaches for `NSWindow`, sets `.level = .statusBar` and `.canJoinAllSpaces`, and is mostly fine — until the user enters a true full-screen app (Safari fullscreen, Keynote present, Zoom share-screen). The overlay disappears entirely. Or it shows briefly then gets shoved behind. Or Mission Control treats it as a real window and tiles it. Or activating the parent app steals focus from whatever the user was typing in.

**Why it happens:**
`NSWindow` defaults treat the window as a real app window — it wants to become key/main, it participates in window cycling, and `.fullScreenAuxiliary` collection behavior doesn't compose cleanly with all the other flags you need. `NSPanel` is the documented "utility window" base class and respects `.nonactivatingPanel` style mask, which keeps it from stealing focus on click (relevant even with click-through, because of edge cases with hover/synthetic events). The two classes have subtly different collectionBehavior interaction — particularly with `.fullScreenAuxiliary` + `.canJoinAllSpaces` + `.stationary` together.

**How to avoid:**
- Use `NSPanel` (not `NSWindow`) with style mask: `[.borderless, .nonactivatingPanel]`
- Set `.level = .screenSaver` or `.statusBar` (screenSaver sits above full-screen apps in most cases; statusBar is below the menu bar). **Try `.screenSaver` first for the fly-by overlay.**
- `collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]`
- `isMovableByWindowBackground = false`
- `hasShadow = false`
- `backgroundColor = .clear`, `isOpaque = false`
- `acceptsMouseMovedEvents = false`
- For click-through: `ignoresMouseEvents = true` (this is the actual click-through mechanism; do NOT rely on transparent regions alone)
- Explicitly test in: regular Space, Mission Control invocation, fullscreen Safari, fullscreen Keynote, screen-share in Zoom, secondary display only

**Warning signs:**
- Overlay shows on desktop but not in fullscreen Chrome → wrong level or missing `.fullScreenAuxiliary`
- App becomes "active" (menu bar changes) when overlay appears → using NSWindow, or panel missing `.nonactivatingPanel`
- Overlay appears in Mission Control as a window thumbnail → missing `.stationary` and/or `.ignoresCycle`
- Cmd-Tab cycles through your overlay window → missing `.ignoresCycle`

**Phase to address:** **Overlay** (foundational — must be solved before any sprite/rope work because everything else assumes the host surface behaves)

---

### Pitfall 2: Click-through is "almost" working — the 0.01% click-stealing bug

**What goes wrong:**
`ignoresMouseEvents = true` is set, the overlay looks click-through, demo works perfectly. Then a user reports: "Sometimes when the Pokémon flies by, my click on the underlying button doesn't register." Reproduces only intermittently. Worse case: the overlay briefly captures keyboard focus mid-animation, eating a character the user was typing.

**Why it happens:**
- The window's `ignoresMouseEvents` is correct, but a child view (e.g., the rope `CALayer` parent or a `NSHostingView` wrapping SwiftUI) has its own hit-testing that returns non-nil
- `acceptsFirstMouse` defaults can cause a single click to still register when transitioning windows
- If you draw with a `NSView` whose `hitTest(_:)` you didn't override, AppKit may return self for any non-transparent pixel
- Animations that briefly toggle visibility (e.g., a fade-in that momentarily sets alpha) can flip event handling

**How to avoid:**
- Override `hitTest(_:)` on every custom view in the overlay hierarchy to return `nil`
- Use `NSView`-level `ignoresMouseEvents`-equivalent by overriding `mouseDown`, `mouseDragged`, etc. as no-ops AND returning nil from hitTest (belt + suspenders)
- For the SwiftUI rope renderer (if used), wrap in a `NSHostingView` subclass that returns nil from `hitTest`
- Write an integration test: have the overlay visible at full opacity over a TextEdit window with a known string, send a synthetic click via `CGEvent` at coordinates that overlap a button in TextEdit, assert the button got clicked. Repeat 100x in CI.
- Manual verification: open Activity Monitor, position it under where the sprite will fly, run a fly-by, click the "CPU" tab header during the fly — it should select instantly

**Warning signs:**
- Intermittent reports of "missed clicks"
- Keyboard focus shifts when overlay appears
- Activating window underneath requires two clicks during a fly-by

**Phase to address:** **Overlay** (and an automated regression test should land in the same phase — this regresses silently)

---

### Pitfall 3: Verlet rope feels rubber-band-y, not "alive"

**What goes wrong:**
You implement the textbook Verlet algorithm (positions + previous positions + verlet integration + constraint relaxation), watch the banner flop behind the sprite, and... it looks wrong. Either too stretchy (banner trails like a slinky), too stiff (it just rotates rigidly), or jitters at rest. The reel reference looks fluid and weighty; yours looks like a cheap JavaScript demo.

**Why it happens (these are Verlet-rope-specific, not generic physics):**
- **Iteration count too low:** Constraint relaxation needs **8–20 iterations per frame**, not 1–2. With 1 iteration, the rope visibly stretches under acceleration. Most blog tutorials use 1–3 because they're animating slow scenes.
- **Time-step dependent gravity:** Using `gravity * dt` once per frame when dt varies (because you're driving from `CADisplayLink` callback time) makes the rope feel different at 60 vs 120 Hz. Verlet integration handles dt incorrectly if you don't use the "time-corrected Verlet" formulation: `next = pos + (pos - prev) * (dt / prev_dt) + accel * dt * dt`
- **Endpoint snapping (the big one):** When the sprite changes direction or velocity instantaneously (e.g., spawn at left edge with high velocity), the rope's first segment is teleported to the new sprite position, but the rest of the segments lag — this creates the "rubber band" snap. Solution: when assigning the head segment position, also nudge the second segment proportionally, OR ramp up sprite velocity over the first ~5 frames.
- **Sub-pixel jitter at rest:** Floating-point constraint solving doesn't reach exact equilibrium. Looks fine in motion, looks like static at rest. Solution: apply velocity damping (multiply implicit velocity by ~0.99 per frame) AND snap to 0.5px increments when total kinetic energy < threshold.
- **Self-collision missing:** Real ropes don't pass through themselves. Banner ropes don't actually need full self-collision, but if the rope tip can swing through the sprite (which it can with naive Verlet), it looks broken. Add a minimum-distance constraint between rope head and sprite center.
- **"Stiffness" comes from segment count + iteration count, not a spring constant:** Many devs add a "stiffness" multiplier to the constraint, which destroys Verlet's stability. The right knob is: more segments = floppier (counterintuitive), more iterations = stiffer.

**How to avoid:**
- Start with: 10–12 segments, 15 constraint iterations, gravity = (0, 980 px/s²), damping = 0.99, time-corrected integration
- For a banner specifically (rectangular trailing object), constrain TWO ropes — one to top-front of banner, one to top-back — so the banner has natural orientation without explicit rotation
- Build a "rope tuning playground" SwiftUI panel (sliders for segments / iterations / gravity / damping) BEFORE wiring rope to the actual fly-by. Tune visually against the reel frames in `.reel_frames/`.
- Capture a 3-second screen recording every time you change a constant; A/B compare with the reel side-by-side
- Decouple physics tick from render tick — run physics at fixed 120Hz internal step (substepping), render at display refresh

**Warning signs:**
- Rope visibly "snaps" when sprite spawns or reverses → endpoint snapping, need ramp-up
- Rope looks great at 60Hz, weird on 120Hz ProMotion display → not using time-corrected Verlet
- Banner spins wildly → only one rope attachment, banner has no orientation constraint
- Slight visible shimmer when sprite is briefly stationary → no rest damping, need to snap to half-pixel

**Phase to address:** **Animation** (rope-tuning is its own sub-phase; do it isolated before integrating with the calendar trigger pipeline)

---

### Pitfall 4: NSImageView animates GIFs but at terrible perf (and looks awful upscaled on Retina)

**What goes wrong:**
You drop an animated GIF into `NSImageView`, it animates! Ship it. Then: the sprite is 32×32 native, scaled up 4× to be visible on a 2880px-wide screen → blurry mess. Frame timing is inconsistent (NSImageView decodes per frame, not pre-decoded). CPU spikes to 15% during a 3-second fly-by because the decoder is single-threaded.

**Why it happens:**
- `NSImageView` decodes GIF frames lazily via `NSImage`/`NSBitmapImageRep`'s built-in animation, which is famously inefficient — it re-decodes on each tick rather than caching
- Default scaling is bilinear, which blurs pixel-art
- The animation timing is driven by ImageIO's frame duration metadata, but `NSImageView`'s timer isn't synced to display refresh
- Retina (`@2x`) auto-detection looks for `sprite@2x.gif` filenames; if your GIFs are 32×32 with no `@2x` variant, AppKit upscales them as if they were `@1x` and they look terrible

**How to avoid:**
- **Pre-decode at load time:** Use `CGImageSourceCreateWithURL`, iterate frames once, extract each frame as a `CGImage` into an in-memory array along with per-frame durations. Store as `[(CGImage, TimeInterval)]`.
- **Render via CALayer with `contents` property + CADisplayLink:** On each display tick, compute which frame should be shown given elapsed time, set `layer.contents = frames[i].image`. This is ~0% CPU and frame-accurate.
- **For pixel-art sprites, set `layer.magnificationFilter = .nearest`** (kCAFilterNearest) — bilinear scaling murders pixel art. With nearest-neighbor at integer multiples (2x, 3x, 4x), pixel art stays crisp.
- **Pre-scale at load time** to the target display size with nearest-neighbor instead of relying on render-time scaling — eliminates per-frame scaling cost
- **For Retina:** Since these are pixel-art GIFs at low res, treat them as resolution-independent — render to the desired logical size with nearest-neighbor, NOT as @2x assets
- **Alternative library:** Look at SDWebImage's `SDAnimatedImage` — battle-tested AppKit/UIKit GIF decoder with proper caching. Probably overkill for ~10 sprites but worth knowing exists.

**Warning signs:**
- CPU > 5% during a fly-by (should be <2%)
- Sprite appears blurry or "soft" — scaling filter is bilinear, not nearest
- Frame timing inconsistent across runs — using NSImageView built-in
- First fly-by stutters, subsequent ones are smooth — lazy frame decoding (pre-decode at app launch fixes this)

**Phase to address:** **Animation** (pair with rope physics in the animation phase)

---

### Pitfall 5: Google OAuth "unverified app" warning scares users into bouncing

**What goes wrong:**
You implement OAuth perfectly, user clicks "Sign in with Google," and gets a full-screen scary red warning: *"Google hasn't verified this app. The app is requesting access to sensitive info. Only continue if you trust the developer."* This warning appears for any OAuth client that hasn't gone through Google's verification process, which for `calendar.readonly` (a "sensitive scope") **is required** unless the app has ≤100 test users.

**Why it happens:**
- Google classifies scopes: `calendar.readonly` is "sensitive" (not "restricted," which would be even worse). Apps using sensitive scopes need verification, OR they need to mark themselves as "Testing" with the user added as a test user.
- For a single-user hobby app: **publishing to "production" requires verification**, but you can stay in "Testing" mode indefinitely with up to 100 test users
- Without verification or test-user enrollment, all users get the unverified warning
- The warning is dismissible with "Advanced" → "Go to <app> (unsafe)" but it's intimidating

**How to avoid (for a single-user app like Pokémon Desktop):**
- Keep the Google Cloud OAuth client in **"Testing" mode** indefinitely (do NOT publish to production)
- Add the single user's Google account as a test user in the OAuth consent screen config
- Test users see a less-scary "This app isn't verified" screen with clear "Continue" button rather than the full red warning
- Document this clearly in the README — "Add your Google account as a test user at console.cloud.google.com → APIs & Services → OAuth consent screen → Test users"
- Use the **minimum scope**: `https://www.googleapis.com/auth/calendar.events.readonly` is even narrower than `calendar.readonly` and may avoid "sensitive" classification (**VERIFY** Google's current scope classification — they reorganize periodically; check console.cloud.google.com → API library when setting up)
- If you ever distribute to >1 user: budget 2–6 weeks for Google's verification review, plus a privacy policy URL and a homepage URL

**Warning signs:**
- First-time user reports a red warning page → app is in Production mode without verification (move to Testing)
- "Access blocked" error → user's Google account not added as test user
- Refresh tokens expire after 7 days → app is in Testing mode and that's **the documented behavior for Testing mode** (acceptable for a single-user app; user re-auths weekly). For production refresh tokens that don't expire, need verification.

**Phase to address:** **OAuth** (decide Testing-vs-Production posture early; affects README, scope choice, and token-refresh handling)

---

### Pitfall 6: Loopback redirect with macOS sandbox = listening on localhost is blocked

**What goes wrong:**
Google's recommended desktop OAuth flow uses a loopback redirect: app opens browser → user authenticates → browser redirects to `http://127.0.0.1:<random-port>/callback?code=...` → your app's local HTTP server captures the code. With sandboxing enabled (required for App Store, optional otherwise), the `com.apple.security.network.server` entitlement is needed to listen on a port. Without it: bind fails silently, OAuth flow hangs forever.

**Why it happens:**
- macOS sandbox blocks incoming network connections by default
- The entitlement `com.apple.security.network.server` allows the app to act as a server
- For an unsandboxed app (no App Store), this isn't an issue, but if you ever flip sandboxing on, it breaks
- Also: if you pick a fixed port and it's already in use, bind fails — must use port 0 (OS-assigned) and discover the chosen port

**How to avoid:**
- **For a non-sandboxed hobby app:** skip sandbox in Xcode project settings (entitlements file removes `com.apple.security.app-sandbox`). This is fine for a non-App-Store distribution.
- **If sandboxed:** add `com.apple.security.network.server` to entitlements
- Use port 0 to let OS pick an ephemeral port, read back the actual port, build the redirect URI dynamically: `http://127.0.0.1:\(port)/callback`
- Register the OAuth client as type "Desktop app" in Google Cloud Console — this enables loopback redirects without you needing to pre-register specific ports
- Use a battle-tested OAuth library: **AppAuth-iOS/macOS** (Google-maintained, handles the loopback server + PKCE + token storage hooks). Do NOT roll your own HTTP server for this; the edge cases (concurrent requests, partial CR-LF handling) are not worth re-discovering.

**Warning signs:**
- OAuth flow opens browser, user authenticates, browser shows "site can't be reached" → server isn't binding (sandbox entitlement or port collision)
- Auth works once, then fails on second attempt → previous server didn't release port
- Auth works in debug build, fails in release build → release build has different entitlements

**Phase to address:** **OAuth** (use AppAuth-macOS from day 1; saves a week of edge-case debugging)

---

### Pitfall 7: Unsigned-app distribution to a single user — "damaged or unsigned" Gatekeeper warning

**What goes wrong:**
You build the app on the user's Mac, copy `.app` to /Applications, double-click → *"Pokémon Desktop is damaged and can't be opened. You should move it to the Trash."* OR *"Pokémon Desktop can't be opened because Apple cannot check it for malicious software."* The user (even if technically savvy) panics.

**Why it happens:**
- Without a paid Apple Developer ID ($99/year), the app cannot be signed with a Developer ID certificate, and therefore cannot be notarized
- macOS Gatekeeper checks the **quarantine attribute** (`com.apple.quarantine`) on files downloaded via browser/AirDrop/messaging. If the file has quarantine + isn't notarized → blocked.
- Without quarantine attribute → no Gatekeeper check → app runs fine. Files built locally on the same Mac don't get the quarantine bit.
- Self-signed (ad-hoc signed: `codesign --sign -`) apps will run if not quarantined, but show the "unidentified developer" prompt the first time

**How to avoid (no paid dev account):**
- **Recommended path for single-user:** build the app directly on the user's Mac via Xcode. Locally-built apps don't have the quarantine bit, so they run without any warning. This is the simplest path and avoids notarization entirely.
- **If transferring the .app:** strip the quarantine attribute after copy:
  ```
  xattr -dr com.apple.quarantine /Applications/PokemonDesktop.app
  ```
  Document this command in the README under "Install from release zip."
- Ad-hoc sign during build (`codesign --sign - --deep --force PokemonDesktop.app`) to make stack traces readable and prevent the "modified" warning on subsequent launches
- Set `LSUIElement = YES` in Info.plist (menu-bar app, no Dock icon) — orthogonal to signing but reduces "is this malware?" suspicion
- **If David ever wants to distribute to others:** $99/year is the only sane path. There is no free notarization. Self-distribution via GitHub Releases of an unsigned .app means every recipient must run `xattr -d` — friction.

**Warning signs:**
- "App is damaged" on launch → quarantine bit present AND not notarized
- "Cannot be opened because developer cannot be verified" → not signed at all
- App launches but crashes immediately with no log → wrong architecture (arm64 vs x86_64) or codesign mismatch
- App works on dev Mac, fails on test Mac → quarantine attribute on copied .app

**Phase to address:** **Distribution** (one-line README note; not a real engineering effort, but easy to forget and confusing if hit)

---

### Pitfall 8: SMAppService login-at-launch — Helper bundle mistakes silently fail

**What goes wrong:**
`SMLoginItemSetEnabled` is deprecated since macOS 13. The replacement is `SMAppService`. Devs migrate, see no compile errors, ship — but the app doesn't actually launch at login. No error. No log. Just silent failure.

**Why it happens:**
- `SMAppService.mainApp(...)` works if you just want the main app to launch at login — straightforward (this is probably what we want here)
- `SMAppService.loginItem(identifier:)` requires a properly-bundled helper at `Contents/Library/LoginItems/<HelperBundle>.app` — common mistake is putting it elsewhere
- Helper bundle ID must be registered in main app's Info.plist (`SMLoginItem` array)
- Code signing must match between main app and helper (same Team ID — but for an unsigned local build, both must be unsigned the same way)
- `register()` throws — devs ignore the error
- Most insidious: **user toggles "Allow in the background" off in System Settings → Login Items, and your `register()` succeeds silently but the item is disabled. There's no API to detect this state reliably across versions.** (**VERIFY** current macOS 14/15 behavior; status reporting has improved but is inconsistent)

**How to avoid:**
- **For this project, use `SMAppService.mainApp(...)`** — single call, no helper bundle needed. The main app itself launches at login. This is the right choice for a menu-bar app that's already lightweight.
- Always check and surface errors from `register()` — log to file, show in menu-bar popover
- After registering, check `SMAppService.mainApp.status` — if it's `.requiresApproval`, show a popover hint: "Open System Settings → General → Login Items to enable"
- On first launch, do NOT auto-register — add a "Launch at login" toggle in the popover; user explicitly enables it
- macOS 13+ minimum is already in constraints, which matches `SMAppService` availability — no fallback needed

**Warning signs:**
- "Launch at login" toggle in app looks ON, but app doesn't actually launch at next reboot → silently disabled in System Settings, or never actually registered
- App launches at login but a duplicate also launches → double-registration or helper + main both registered
- App crashes on first launch after registration → keychain/preferences not yet initialized at login context

**Phase to address:** **MenuBar** (login-item registration belongs with the menu-bar surface, not with the overlay)

---

### Pitfall 9: Polling Google Calendar API every 30s drains battery and burns quota

**What goes wrong:**
Easy first pass: `Timer.scheduledTimer(withTimeInterval: 30, repeats: true)` polls Calendar API for upcoming events. Works. Then: user reports macOS Battery panel flags the app as "significant energy impact." Or worse: Google starts returning 429 (quota exhausted) because the user has the app on three Macs hitting the same OAuth client.

**Why it happens:**
- A 30s polling cadence wakes the CPU from idle 2,880 times/day — even if each wake is trivial, it prevents the SoC from reaching deep sleep states
- Apple's `Timer` is not "energy-aware" — it fires precisely on schedule, blocking nap/sleep
- Google Calendar API default quota: 1,000,000 requests/day per project, 60 reads/min/user (**VERIFY** current 2026 quotas — Google changes these)
- A polling-based approach also misses real-time updates (event added 10s ago not seen until next poll)
- The right pattern is **push notifications**, not polling

**How to avoid:**
- **Use Calendar API's `watch` endpoint + webhooks for events.** Problem: webhooks require a public HTTPS endpoint, which a desktop app doesn't have. So either:
  - **Option A (recommended for v1):** Poll at long interval (5–10 minutes) for the events list, and use **local timers** to fire the 5-min-before-event triggers between polls. The poll just refreshes the "what's upcoming in the next hour" cache.
  - **Option B (rejected for v1):** Use Google's `incrementalSync` with `syncToken` — same as polling but only fetches deltas. Cheaper quota-wise. Still polls.
- Use `NSBackgroundActivityScheduler` instead of `Timer` for the periodic poll — it batches work with system wake-ups, respects energy state, can be deferred when on battery
- Cache events locally; only re-fetch on schedule OR on app-foreground OR on system wake-from-sleep
- Use `URLSession` with `waitsForConnectivity = true` so polls don't fire and fail when offline
- Set a sensible `URLRequest.cachePolicy` and respect `ETag`/`If-Modified-Since` to avoid full-payload re-fetches
- Implement exponential backoff on 429/5xx (start at 60s, cap at 1 hour)

**Warning signs:**
- macOS Activity Monitor → Energy tab shows "High" impact for the app at idle → polling too aggressively, or using `Timer` not `NSBackgroundActivityScheduler`
- HTTP 429 from Google → quota exceeded (or polling too fast)
- Battery time-to-empty drops noticeably when app is running → CPU not reaching deep idle (common cause: short-interval Timer)
- App misses an event trigger by 10+ seconds → trigger fired during system sleep, no wake

**Phase to address:** **Scheduler** (and **Energy** — these are joined at the hip)

---

### Pitfall 10: Triggers fire wrong (or not at all) after sleep, clock change, or DST

**What goes wrong:**
User schedules a meeting at 3pm. App schedules `Timer.scheduledTimer(withTimeInterval: secondsUntil2:55pm, ...)`. User closes laptop at 1pm, opens at 4pm. The Timer either:
- Fires immediately at 4pm (showing fly-by for a meeting that started an hour ago) — useless
- Never fires at all because the runloop was suspended — silent miss
- Fires at 4pm but the elapsed time it computed is wrong because dates were cached pre-sleep

Or: user travels from Pacific → Eastern timezone mid-day. All cached "seconds until event" are now wrong. Or: DST transitions silently shift trigger by 1 hour.

**Why it happens:**
- `Timer` measures relative time from scheduling instant; doesn't track wall-clock changes
- Sleep suspends the runloop; timers scheduled before sleep may fire late or not at all (behavior depends on macOS version and power state)
- Computing trigger-time as "now + Δ seconds" is wrong; need to compute as **absolute wall-clock time** and re-derive Δ at each evaluation
- Calendar events have timezones in their data; comparing in local time naively breaks for events in other zones
- Recurring events with exceptions (RRULE + EXDATE + RECURRENCE-ID) are a known nightmare — Google API does return per-instance events if you query `events.list?singleEvents=true`, which is the correct pattern. Devs who query raw recurring rules and try to expand client-side will get DST wrong.

**How to avoid:**
- **Always query Google Calendar with `singleEvents=true` and `timeMin`/`timeMax`** — Google expands recurrences (including exceptions) server-side, returns concrete instances with absolute UTC start times. Don't expand RRULEs yourself.
- Store trigger times as **absolute `Date` (UTC under the hood)**, not as "offset from now"
- Subscribe to system wake notification: `NSWorkspace.shared.notificationCenter.addObserver(forName: NSWorkspace.didWakeNotification, ...)` — on wake, re-evaluate all scheduled triggers: anything that should have fired in the last N minutes either fires now (if event is still upcoming) or is dropped (if event is past)
- Subscribe to `NSSystemTimeZoneDidChange` notification — recompute all trigger times
- Subscribe to `NSSystemClockDidChange` — same
- Use `DispatchSourceTimer` with absolute deadline (`.now() + .seconds(delta)`) and re-arm on each wake instead of long-lived timers
- Define "fire policy": if a trigger was missed by >2 minutes (event already started/ended), don't fire — log it as missed
- For the 5-minute-before trigger: store "fire at = event.startTime - 5min" as absolute UTC. On every wake / poll / clock change, scan all upcoming events, schedule a single `DispatchSourceTimer` for the next nearest fire-at. Re-evaluate after each fire.

**Warning signs:**
- After closing laptop overnight, morning fly-by happens for a meeting that started 2 hours ago
- Daylight Saving Sunday: triggers fire 1 hour off
- Cross-timezone meeting (set by another attendee in their TZ) fires at wrong local time
- Multiple back-to-back triggers fire simultaneously after wake (because they all "expired" during sleep)

**Phase to address:** **Scheduler** (this is the highest-risk pitfall — the user will lose trust if the trigger is unreliable; budget proportional time)

---

### Pitfall 11: Memory leaks specific to long-lived menu-bar apps

**What goes wrong:**
App runs fine for 8 hours, then is using 800 MB of RAM. User reboots. Or: app crashes after 3 days of uptime.

**Why it happens (menu-bar-app-specific):**
- **Long-lived NSPanel retained by closures:** the overlay window is created on first fly-by and never released; each subsequent fly-by retains a reference via closure capture, leaks the previous panel
- **Timer not invalidated:** `Timer` retains its target; if the target also retains the Timer (via `var timer: Timer?`), retain cycle. `Timer` lives forever even after the panel is "gone."
- **`CADisplayLink` retained by closure:** same pattern as Timer
- **NotificationCenter observers not removed:** every fly-by adds a wake-notification observer, never removes it. After 1000 fly-bys, 1000 observers all fire on wake.
- **Pre-decoded GIF frames cached forever:** `[CGImage]` arrays for all 10 sprites = ~50–100 MB resident, may be fine, may be a problem
- **URLSession not invalidated:** default URLSession retains delegates; custom URLSessions need explicit `invalidateAndCancel()`

**How to avoid:**
- Run the app under Xcode's **Leaks** instrument for a full day periodically — any leak in a menu-bar app compounds over uptime
- Use **weak self** in every closure that captures self inside long-lived objects (Timer callbacks, CADisplayLink callbacks, NotificationCenter blocks)
- For NotificationCenter: use the block-based API, store the returned observer token, remove explicitly in deinit
- The overlay panel should be a singleton (lazy-created once, reused across fly-bys) OR fully torn down (`orderOut`, set to nil, all listeners removed) after each fly-by — pick one pattern, don't half-do either
- Pre-decode GIFs lazily: decode on first fly-by per sprite, evict from cache if not used in 1 hour (or just keep all 10 — 100MB is fine for a desktop app)
- Add a "fly-by count" counter in the popover (debug only) — if memory grows linearly with this counter, you have a leak
- Use `os_signpost` to log fly-by lifecycle events, then check Instruments for unbalanced create/destroy

**Warning signs:**
- App memory grows over hours (check Activity Monitor)
- "Background activity" energy report flags app overnight even when no fly-by happened → orphaned Timer firing
- After many fly-bys, app becomes laggy or animations stutter → too many CADisplayLinks running
- Crash log mentions `EXC_RESOURCE` → memory limit exceeded

**Phase to address:** **MenuBar** (lifecycle hygiene) and **Animation** (per-fly-by cleanup)

---

### Pitfall 12: Multi-monitor — which screen does the fly-by happen on?

**What goes wrong:**
User has a 14" MBP closed (clamshell mode) with one external 4K display. App fly-by happens on the **internal screen** (which is closed), so user sees nothing. Or: user has two displays, fly-by happens only on the "main" one but user is currently looking at the other.

**Why it happens:**
- `NSScreen.main` returns the screen with the key window — which for a menu-bar app might be wrong (it's whatever the user clicked last)
- `NSScreen.screens[0]` returns the screen at origin (0,0) — often but not always the "primary"
- Clamshell mode: the internal screen is still in `NSScreen.screens` until the lid is fully closed and the display is asleep, but may have zero size or be the "primary"
- An overlay window covers the bounds of whatever frame you give it — if you compute screen frame at fly-by-start and user changes displays mid-flight, you're hosed

**How to avoid:**
- Constraint says v1 ships single-display, but the code should still **pick a sensible screen**:
  - Use the screen containing the menu bar's mouse cursor at fly-by time: `NSScreen.screens.first { $0.frame.contains(NSEvent.mouseLocation) }`
  - Fall back to `NSScreen.main`
  - Fall back to `NSScreen.screens.first(where: { $0.frame.size.width > 0 })`
- Subscribe to `NSApplication.didChangeScreenParametersNotification` to detect display reconfiguration
- Document v1 limitation in PROJECT.md (already noted: multi-monitor is v2)
- For v2: per-screen overlay panels, fly-by either on a single configured "primary," or sequential across all displays

**Warning signs:**
- User reports "I didn't see the Pokémon but my coworker says it's working" — fly-by on wrong screen
- Fly-by appears on a tiny portion of an ultrawide display — using wrong screen's frame for sprite path
- Crash on undocking external display mid-fly-by → screen reference invalidated

**Phase to address:** **Overlay** (screen selection logic) — even though multi-monitor is v2, single-display has the "which one is it?" question too

---

### Pitfall 13: OAuth tokens in plain UserDefaults / file — security failure

**What goes wrong:**
Lazy implementation: write access_token + refresh_token to `UserDefaults` or a JSON file in `~/Library/Application Support/`. They're sitting in plaintext on disk. Any other process running as the user can read them and impersonate the user against Google. With `calendar.readonly` the blast radius is "read all calendar data," but if the app is later given write scope, blast radius expands.

**Why it happens:**
- Keychain is fiddly; the macOS Keychain API is verbose and confusing; "I'll do it later" → never
- For a single-user dev app, the threat model feels low. It isn't — desktop apps are common malware targets specifically because tokens are often in plaintext.

**How to avoid:**
- **Use the macOS Keychain.** Use the `Security` framework via a wrapper like `KeychainAccess` (Carthage/SPM package, widely used) or write a ~30 LOC wrapper around `SecItemAdd`/`SecItemCopyMatching`
- Store: `access_token`, `refresh_token`, `token_expiry`. Tag with service = your bundle ID, account = google email.
- Use **access control** flags: `kSecAttrAccessibleWhenUnlocked` (keychain item is decryptable only when user is logged in)
- Do NOT log tokens (not even in debug logs)
- On revocation/logout: `SecItemDelete` AND call Google's revoke endpoint to invalidate server-side
- Constraint already says "tokens in Keychain" — make sure this is wired up in the OAuth phase, not punted to a later phase

**Warning signs:**
- Tokens visible in plain text in any file under `~/Library/`
- Tokens logged to Console.app during auth flow
- Refresh token works after deleting the app's container — should be invalidated

**Phase to address:** **OAuth**

---

### Pitfall 14: Accessibility / VoiceOver — animated overlay either reads chaotically or is invisible to a11y

**What goes wrong:**
For a primarily visual notification, this is lower priority. But: if VoiceOver is on, the overlay either reads "Pokémon image animation" repeatedly (annoying) or reads the meeting title/countdown text from the banner (useful, if done right). Worse: a screen reader user has NO way to dismiss or know the overlay is happening if it's purely visual.

**Why it happens:**
- Overlay window with `ignoresMouseEvents = true` is also typically invisible to VoiceOver unless explicitly exposed
- For a fly-by notification, you actually want it to be NOT in the accessibility tree (it's decorative; the real notification should go through `UNUserNotificationCenter` for a11y users)

**How to avoid:**
- Send a parallel notification via `UNUserNotificationCenter` when the trigger fires — this gives VoiceOver users the real signal
- Mark the overlay window as accessibility-hidden: `setAccessibilityElement(false)` on the panel and all subviews
- Make the menu-bar popover fully accessible (this is the primary surface for a11y users — show next event, time until, etc.)

**Warning signs:**
- VoiceOver user reports app is silent / unusable
- Accessibility Inspector shows the overlay panel as a focusable element

**Phase to address:** **MenuBar** (for the popover) + **Overlay** (for the hide-from-a11y bit) + **Scheduler** (parallel notification dispatch)

---

## Technical Debt Patterns

Shortcuts that seem reasonable but create long-term problems.

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Roll your own loopback HTTP server for OAuth | No dependency | 1 week of edge cases (port collision, partial writes, IPv4-vs-IPv6) | **Never** — use AppAuth-macOS |
| Roll your own GIF decoder (raw ImageIO) | Learn the format | Re-discover all the frame-cache bugs | **Acceptable here** (only ~10 sprites, decode-once-cache pattern is ~50 LOC); BUT if you ever need broader format support, switch to SDWebImage |
| Use `Timer` instead of `DispatchSourceTimer` + wake-listeners | One line of code | Triggers fire wrong after sleep/wake (Pitfall 10) | **Never for triggers**; OK for short-lived debounce timers |
| Poll Google API every 30s | Real-time-feeling | Battery drain + quota burn (Pitfall 9) | Never; use 5+ min poll + local timers |
| Skip Keychain, write tokens to a JSON file | "I'll Keychain it later" | Security debt that bites the first time anyone audits | Never (Keychain is ~30 LOC) |
| Ship without ad-hoc codesigning | Faster build | First-launch friction, broken stack traces | Acceptable for daily dev builds; sign before any "release" |
| Use NSImageView for GIF | One line of code | Bad perf + bad scaling (Pitfall 4) | Never for sprite playback |
| Hardcode primary display in fly-by | Skip a function | Breaks on clamshell + external (Pitfall 12) | Acceptable for v1 if documented (it is); fix in v2 |
| Don't add user as test user; ship in Production mode | "Looks more legit" | Sensitive-scope verification required, weeks of review | Never for single-user; use Testing mode |
| Wrap rope in `NSHostingView` (SwiftUI) without hitTest override | SwiftUI is comfier | Click-stealing bug (Pitfall 2) | OK if you override hitTest; otherwise never |

---

## Integration Gotchas

Common mistakes when connecting to external services.

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Google Calendar API | Querying `events.list` without `singleEvents=true` and trying to expand RRULEs locally | Always use `singleEvents=true`, let Google expand recurrences server-side |
| Google Calendar API | Polling at fixed interval, ignoring `If-Modified-Since` / `ETag` | Cache response, send conditional GET, get 304 cheap |
| Google OAuth | Hardcoding redirect URI to a specific port | Use port 0, discover actual port, build URI dynamically (Pitfall 6) |
| Google OAuth | Storing client_secret in app binary | For desktop apps it's necessary (Google's docs acknowledge desktop clients can't keep secrets); PKCE mitigates. Don't pretend it's secret. |
| macOS Keychain | Using `kSecAttrAccessibleAlways` | Use `kSecAttrAccessibleWhenUnlocked` — minimum necessary |
| macOS Login Items | Calling `register()` and assuming it worked | Check `.status`, surface `.requiresApproval` to user |
| macOS Notifications | Not requesting `UNAuthorizationStatus` before scheduling | Request explicitly on first relevant action; fail gracefully if denied |
| macOS Sleep/Wake | Trusting Timer to fire after wake | Subscribe to `NSWorkspace.didWakeNotification` and re-evaluate (Pitfall 10) |
| Xcode + Bundle ID | Reusing a Bundle ID across dev/prod with different signing | Different bundle IDs for debug builds (`com.wolfwdavid.pokemon-desktop.debug`) avoids keychain collisions |

---

## Performance Traps

Patterns that work at small scale but fail as usage grows.

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| `NSImageView` for GIF playback | 5–15% CPU during fly-by, blurry sprite | Pre-decode frames, CALayer.contents + CADisplayLink (Pitfall 4) | Always — visible from v1 |
| `Timer` at 30s polling | Battery drain at idle | `NSBackgroundActivityScheduler` at 5min+ (Pitfall 9) | After 1 day on battery |
| Verlet rope with 1–2 iterations | Stretchy banner during fast acceleration | 8–20 iterations (Pitfall 3) | Always — visible in first demo |
| Rope physics on display refresh tick (variable dt) | Different feel at 60 vs 120 Hz | Fixed-timestep physics substepping | On ProMotion Macs |
| Pre-decoded GIFs cached forever for all sprites | ~100 MB resident | Acceptable for 10 sprites; evict LRU if scaling to many | At 100+ sprites |
| New `URLSession` per request | Connection re-handshake every call | One shared `URLSession` for Google API | Quota stress / many polls |
| NotificationCenter observers added per fly-by, never removed | Wake callback fires N times per wake after N fly-bys | Add observer at app launch, remove at app quit, NOT per fly-by (Pitfall 11) | After ~50 fly-bys |
| Running CADisplayLink even when no animation is happening | Continuous wake-from-idle, 0.5–2% baseline CPU | Pause CADisplayLink between fly-bys (`isPaused = true`) | Always — energy regression |
| Rope rendered with `NSBezierPath` per frame | 5+% CPU on the rope alone | Use CAShapeLayer with path; or batch render | At 20+ segments or high refresh rate |

---

## Security Mistakes

Domain-specific security issues beyond general web security.

| Mistake | Risk | Prevention |
|---------|------|------------|
| OAuth tokens in plaintext file/UserDefaults | Token theft → calendar read access for attacker | macOS Keychain with `kSecAttrAccessibleWhenUnlocked` (Pitfall 13) |
| Logging access_token to Console.app or file | Tokens leak in screenshots, logs uploaded to support | Never log tokens; redact in any debug output |
| Not revoking token on "Sign out" | Token stays valid server-side even after local deletion | Call Google's `/revoke` endpoint AND delete from Keychain |
| Embedding `client_secret` and pretending it's a secret | False sense of security | Acknowledge desktop clients can't keep secrets; use PKCE; minimum scope |
| Requesting `calendar` (read/write) when `calendar.readonly` suffices | If app is compromised, attacker can write/delete events | Use `calendar.events.readonly` (narrowest possible) |
| HTTP loopback redirect without binding to 127.0.0.1 specifically (binding 0.0.0.0) | Other devices on LAN could attempt connection | Bind to 127.0.0.1 explicitly, never 0.0.0.0 |
| Accepting auth code from any browser request without state parameter validation | CSRF on the OAuth handshake | Generate random `state` per auth attempt, verify in callback (AppAuth-macOS does this) |
| App-level entitlements wider than needed (network.server when not needed) | Larger attack surface | Add entitlements only as needed; remove sandbox if not pursuing App Store |
| Refresh token stored without `kSecAttrSynchronizable = false` | If iCloud Keychain enabled, refresh token syncs cross-device | Set `kSecAttrSynchronizable = false` for desktop-app tokens |

---

## UX Pitfalls

Common user experience mistakes in this domain.

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| First-launch dumps user straight into Google OAuth flow | Confusing — "what's this app, why is it asking for my calendar?" | First launch shows menu-bar popover with explanation + "Connect Google Calendar" button |
| Unverified-app red warning with no in-app context | User bounces, never signs in | Show pre-OAuth screen: "You'll see Google's 'unverified app' warning — that's expected because this is a personal-use app. Click Advanced → Continue." |
| No way to test the fly-by without waiting for a real meeting | User can't tell if app is working | "Fly now" test trigger in popover (already in requirements) |
| Fly-by happens during full-screen video / presentation | Disruptive at the worst moment | Detect fullscreen apps and either suppress (config) or delay until next reasonable moment. (Decide policy: this app is intentionally interruptive, so probably DON'T suppress — but make the behavior explicit.) |
| App icon in Dock (default for SwiftUI app) | "Why is this in my Dock?" | `LSUIElement = YES` in Info.plist (menu-bar-only) |
| Sprite flies during user's active typing/coding | Annoying — visual distraction during deep work | This is by design (calendar meeting is imminent), but consider: detect screen-recording state and suppress (you'd be screen-recording the fly-by otherwise) |
| Login-at-login fails silently when user denies in System Settings | Toggle says "On" in app, doesn't work | Detect `.requiresApproval` status, show banner in popover linking to System Settings |
| OAuth flow opens in default browser, but app loses focus and never regains it | User authenticates, comes back to your app, sees nothing happened | Bring app to front on OAuth callback receipt; show success state in popover |
| 5-minute trigger doesn't account for "meetings starting now" (e.g., walked away, came back, meeting is in 30s) | Fly-by either fires for past events or skips imminent ones | Catch-up fire policy on wake (Pitfall 10) |
| No visible failure mode when Google API call fails | User has no idea why no fly-by happened today | Surface last-fetch-status in popover ("Last sync: 3 min ago" or "Sync failed: try reconnecting") |

---

## "Looks Done But Isn't" Checklist

Things that appear complete but are missing critical pieces. Run this before each milestone close.

- [ ] **Click-through overlay:** Visually works — verify by clicking through to a button in another app DURING a fly-by (Pitfall 2)
- [ ] **Cross-Space overlay:** Tested in fullscreen Safari + fullscreen Keynote + Zoom screen-share (Pitfall 1)
- [ ] **Sleep/wake trigger:** Schedule a trigger for 2 minutes out, sleep the laptop for 5 minutes, wake — verify either fires immediately (catch-up) or is logged as missed (Pitfall 10)
- [ ] **Timezone change:** Manually change TZ in System Settings during an upcoming-event window — triggers re-compute (Pitfall 10)
- [ ] **OAuth token persistence:** Quit and relaunch app — does NOT re-prompt for OAuth (refresh token works from Keychain)
- [ ] **OAuth token in Keychain not file:** Verify via `security dump-keychain` or `~/Library/` inspection (Pitfall 13)
- [ ] **Login-at-launch actually works:** Restart Mac, log in, verify app is in menu bar (Pitfall 8)
- [ ] **Login-at-launch toggle reflects actual state:** Toggle off in System Settings, app's toggle should detect and reflect (Pitfall 8)
- [ ] **GIF playback CPU < 2% during fly-by:** Activity Monitor with all other apps quiet (Pitfall 4)
- [ ] **GIF playback CPU = 0% when idle:** CADisplayLink paused between fly-bys (Pitfall 11)
- [ ] **Memory stable over 8-hour run:** Activity Monitor before/after, no growth (Pitfall 11)
- [ ] **Verlet rope at 120Hz feels same as 60Hz:** Test on ProMotion Mac if available (Pitfall 3)
- [ ] **Verlet rope doesn't snap on sprite spawn:** Visual inspection vs reel frames (Pitfall 3)
- [ ] **Fly-by works on external display when laptop is clamshell:** (Pitfall 12)
- [ ] **Google API failures handled gracefully:** Turn off WiFi, app shouldn't crash; turn back on, should resume
- [ ] **Quarantine bit removal documented:** README has the `xattr -d` command for users (Pitfall 7)
- [ ] **`LSUIElement = YES` set:** No icon in Dock when app runs
- [ ] **Notification permission requested:** For a11y parallel notification (Pitfall 14)
- [ ] **Manual "fly now" trigger works:** From popover, with current next-event data
- [ ] **Sprite picker persists:** Change sprite, restart, still on chosen sprite
- [ ] **`xcrun simctl` / Instruments leak check clean:** Run Leaks for one full hour with periodic fly-bys

---

## Recovery Strategies

When pitfalls occur despite prevention, how to recover.

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Overlay click-through broken in production | LOW | Hot-fix via override hitTest, ship as point release; users will notice fast |
| Login-at-launch silently disabled | LOW | In-app banner detecting `.requiresApproval`, link to System Settings |
| OAuth tokens stored insecurely (shipped that way) | MEDIUM | Migrate to Keychain on next launch; re-trigger OAuth if migration fails; document in changelog |
| Memory leak found in production | MEDIUM | Instruments to identify, fix retain cycle, ship patch; users restart app |
| Verlet rope tuning regression after refactor | LOW | Roll back rope constants to last known good, re-test against reel frames |
| Google verification suddenly required (Google policy change) | HIGH | If user count exceeds Testing-mode limit: either pursue verification (weeks), or document the workaround prominently |
| Timer fires wrong after sleep | MEDIUM | Hot-fix to add wake-listener + re-evaluation; users may have missed a day of triggers |
| GIF playback eats battery | LOW | Pause CADisplayLink when not animating; ship patch |
| Sprite shows on wrong display | LOW | Pick screen by mouse-cursor location; ship patch |
| Distribution: user can't open the app (quarantine) | LOW | Document `xattr -d` in README; consider $99 dev account |

---

## Pitfall-to-Phase Mapping

How roadmap phases should address these pitfalls. (Phase names are suggested; roadmapper should normalize.)

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| #1 NSWindow vs NSPanel — wrong base class | **Overlay** | Manual test in fullscreen Safari/Keynote, Mission Control |
| #2 Click-through 0.01% bug | **Overlay** | Automated `CGEvent`-based click test in CI; manual test over Activity Monitor |
| #3 Rope feels rubber-band-y | **Animation** | Side-by-side video diff against `.reel_frames/`; tuning playground built first |
| #4 GIF perf + scaling | **Animation** | CPU < 2% during fly-by; pixel-art looks crisp at 4x |
| #5 OAuth unverified warning | **OAuth** | First-run flow includes user-facing copy explaining the warning |
| #6 Loopback redirect + sandbox | **OAuth** | AppAuth-macOS integration test; sandbox entitlement audit |
| #7 Unsigned distribution | **Distribution** | README includes `xattr -d` command; local-build path tested |
| #8 SMAppService Helper silent fail | **MenuBar** | Reboot test: app launches at next login |
| #9 Polling drains battery | **Scheduler** / **Energy** | Activity Monitor → Energy = Low/None after 1hr; NSBackgroundActivityScheduler used |
| #10 Sleep/wake/clock-change triggers | **Scheduler** | Sleep-the-laptop integration test; TZ-change test |
| #11 Memory leaks in long-lived app | **MenuBar** / **Animation** | Instruments Leaks clean after 8 hours; memory delta < 20MB across 100 fly-bys |
| #12 Multi-monitor screen selection | **Overlay** | Test on clamshell+external; document v1 single-display behavior |
| #13 Tokens in plaintext | **OAuth** | `security dump-keychain` shows tokens; no plaintext under `~/Library/` |
| #14 a11y invisible / chaotic | **MenuBar** + **Scheduler** | VoiceOver smoke test; UNUserNotificationCenter parallel notification fires |

**Phase ordering implication:**

1. **Overlay phase first** — must work in isolation before any animation or trigger pipeline. Otherwise rope/sprite work happens against a broken substrate.
2. **OAuth phase second (or parallel with Overlay)** — independent surface; getting tokens flowing unblocks Scheduler. Use AppAuth-macOS, decide Testing-mode-forever posture, store in Keychain.
3. **Animation phase third** — sprite + rope tuned in isolation (no real triggers, just "fly now" button). Build the tuning playground first.
4. **Scheduler phase fourth** — combines OAuth (event source) + Animation (consumer). Sleep/wake handling lands here; this is the highest-risk phase.
5. **MenuBar polish phase fifth** — login-at-launch, popover UX, accessibility, error surfacing.
6. **Distribution/release phase last** — README, ad-hoc signing, quarantine docs, dogfood for a week.

**Pitfalls that span multiple phases** (and need a coordinator):
- Memory leaks (#11) — affects Animation AND MenuBar phases
- Accessibility (#14) — affects MenuBar, Overlay, Scheduler

---

## Sources

- macOS overlay/click-through knowledge: training-data synthesis from years of community blog posts, Apple sample code (HUDWindow, etc.), and Stack Overflow patterns. **Confidence: MEDIUM** — these patterns are stable but specific API behavior on macOS 14/15/16 should be verified on the user's Mac before locking design.
- Verlet physics: standard algorithm references (Jakobsen's 2001 "Advanced Character Physics" is the canonical paper); tuning advice from game-dev community experience. **Confidence: HIGH** — the algorithm is mature, tuning knobs are well-known.
- Google OAuth for desktop apps: Google's published documentation pattern (loopback redirect, PKCE, Testing-vs-Production OAuth consent). **Confidence: MEDIUM** — Google changes scope classifications and verification requirements periodically; **VERIFY** current state at console.cloud.google.com when implementing.
- AppAuth-macOS recommendation: Google-maintained library, widely used. **Confidence: HIGH**.
- SMAppService: documented Apple replacement for SMLoginItemSetEnabled (deprecated macOS 13). **Confidence: MEDIUM-HIGH** for the API; **VERIFY** current System Settings UX (Apple has moved Login Items UI between macOS 13/14/15).
- Notarization-free distribution: well-documented `xattr -d com.apple.quarantine` workaround. **Confidence: HIGH** — stable for years.
- GIF playback in AppKit: known-bad NSImageView pattern; CALayer.contents + CADisplayLink is the standard alternative. **Confidence: HIGH**.
- Sleep/wake timer behavior: standard NSWorkspace.didWakeNotification pattern. **Confidence: HIGH**.
- Calendar API singleEvents=true: documented Google API best practice. **Confidence: HIGH**.

**Research limitation note:** WebSearch and most WebFetch tools were denied during this research session; findings rely on training-data synthesis (Jan 2026 cutoff) and the user-provided risk areas in `<milestone_context>`. Before locking architectural decisions in Phase Planning, the Mac-side build runner should sanity-check:
1. macOS 14/15/16 actual behavior of NSPanel + `.fullScreenAuxiliary` + `.screenSaver` level (some power-user Apple-internal changes happen quietly between point releases)
2. Current Google OAuth scope classification for `calendar.events.readonly` (was "sensitive" historically; may have moved)
3. Current Google API quota numbers (numbers in Pitfall 9 are approximate)
4. SMAppService Login Items current System Settings location and UX

---
*Pitfalls research for: macOS menu-bar overlay app + Google Calendar + verlet-rope sprite animation*
*Researched: 2026-05-24*
