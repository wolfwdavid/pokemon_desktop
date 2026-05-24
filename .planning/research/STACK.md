# Stack Research

**Domain:** Native macOS menu-bar app with full-screen click-through overlay + Google Calendar integration
**Researched:** 2026-05-24
**Confidence:** HIGH (versions verified via `gh api` against live GitHub releases; Apple APIs verified against developer docs and WWDC 2023 session 10054)

---

## TL;DR Recommended Stack

| Layer | Pick | Confidence |
|------|------|------------|
| Build system | **SwiftPM-only executable, Xcode for signing/bundling** | HIGH |
| Language / UI | **Swift 5.9+, AppKit + a thin SwiftUI MenuBarExtra** | HIGH |
| Overlay window | **`NSPanel` (non-activating) + `.canJoinAllSpaces` + `.fullScreenAuxiliary` + `level = .screenSaver` + `ignoresMouseEvents = true`** | HIGH |
| Animation loop | **`NSView.displayLink(target:selector:)` (macOS 14+)** with a `Timer` fallback for macOS 13 | HIGH |
| Sprite renderer | **`CALayer` tree + animated-GIF `NSImage` in a `CALayer.contents`** (NOT SpriteKit, NOT Metal) | HIGH |
| Rope physics | **Hand-rolled Verlet (~50 LOC, 8–12 segments, 4 constraint iterations)** | HIGH |
| Login at login | **`SMAppService.mainApp` (macOS 13+)** directly, no wrapper | HIGH |
| Local notifications | **`UNUserNotificationCenter` + `UNCalendarNotificationTrigger`** | HIGH |
| Google OAuth | **`AppAuth-iOS` 2.0+ (loopback flow on macOS) + `GTMAppAuth` 5.0+** | HIGH |
| Calendar API | **`GoogleAPIClientForREST_Calendar` 5.3+** | HIGH |
| Keychain | **Raw `SecItem*` in a ~80-LOC wrapper** (GTMAppAuth 5.0 stores tokens for you anyway) | HIGH |
| Settings persistence | **Apple's `@AppStorage`** for v1 — defer `sindresorhus/Defaults` | HIGH |
| Distribution | **Developer ID Application cert + notarytool** if user has a paid dev account, else **ad-hoc sign + right-click-open** | HIGH |

---

## Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Swift | 5.9+ (Xcode 15+) | Language | Required for macOS 14 SDK; Swift 6 strict-concurrency optional, not required for v1 |
| AppKit | macOS 13+ SDK | The overlay window, `NSPanel`, `NSImageView`, `CALayer` | The only way to get a true borderless, all-Spaces, click-through window. SwiftUI windowing primitives (`Window`, `WindowGroup`) do NOT expose `collectionBehavior` or `ignoresMouseEvents`. |
| SwiftUI | macOS 13+ SDK | `MenuBarExtra` scene for the menu-bar icon + popover UI | `MenuBarExtra` shipped in macOS 13 (Ventura). Eliminates the entire `NSStatusItem` + `NSPopover` AppDelegate dance. Style `.window` gives us a SwiftUI popover with arbitrary view content. |
| Core Animation (`QuartzCore`) | macOS 13+ | Sprite rendering via `CALayer`, transforms, animations | `CALayer` is implicit-animation-driven and GPU-composited. Perfect for a sprite + rope drawn 60 times per second. Lighter than SpriteKit; doesn't require us to write Metal. |
| `CADisplayLink` (via `NSView.displayLink`) | macOS 14+ (Sonoma) | 60fps animation tick locked to display refresh | **NEW on macOS 14 — confirmed at WWDC 2023 session 10054.** Replaces the old `CVDisplayLink` C-API ritual. For macOS 13 fallback, use `Timer.scheduledTimer(timeInterval: 1/60, ...)`. |
| `UserNotifications` | macOS 10.14+ | Schedule "5 min before event" trigger (and as fallback alert if user is in Do-Not-Disturb) | First-party; requires user permission grant on first run. We piggyback on these triggers as the wake-up signal for our sprite fly-by. |
| `ServiceManagement.SMAppService` | macOS 13+ | Launch at login | `SMLoginItemSetEnabled` is deprecated since macOS 13. `SMAppService.mainApp.register()` is a one-line replacement. No helper bundle needed for v1. |
| `Security.framework` (`SecItem*`) | macOS 10.0+ | Keychain storage for OAuth refresh token | First-party. GTMAppAuth 5.0 already wraps this internally for token storage, so we likely don't need our own wrapper at all. |

### NSPanel collection behavior recipe (the load-bearing detail)

```swift
let panel = NSPanel(
    contentRect: screenFrame,
    styleMask: [.borderless, .nonactivatingPanel],
    backing: .buffered,
    defer: false
)
panel.isOpaque = false
panel.backgroundColor = .clear
panel.hasShadow = false
panel.level = .screenSaver                  // above menu bar AND above full-screen apps
panel.collectionBehavior = [
    .canJoinAllSpaces,                       // visible on every Space
    .fullScreenAuxiliary,                    // overlay full-screen apps too
    .ignoresCycle,                           // not in Cmd-` / Cmd-Tab
    .stationary,                             // doesn't follow Space switches
]
panel.ignoresMouseEvents = true              // click-through invariant
panel.acceptsMouseMovedEvents = false
panel.hidesOnDeactivate = false
panel.isMovableByWindowBackground = false
```

**Window level rationale:** `.screenSaver` (= 1000) sits above `.mainMenu` (= 24) for visual purposes — the names are misleading. `.screenSaver` is the empirically-correct choice for over-everything overlays; `.statusBar` (= 25) is NOT high enough to cover full-screen apps and the menu bar simultaneously. (Verified via Apple docs + community NSWindow.Level constants.)

**`.nonactivatingPanel` is critical** — without it, presenting the overlay yanks focus from whatever app the user is in, breaking the "fly-by" illusion.

---

## Supporting Libraries

| Library | Version (verified 2026-05-24) | SwiftPM URL | macOS min | Purpose | When to Use |
|---------|--------|-------------|-----------|---------|-------------|
| **AppAuth-iOS** | 2.0.0 (released 2025-04-23) | `https://github.com/openid/AppAuth-iOS.git` | 10.12 | OAuth 2.0 PKCE + loopback HTTP server for desktop flow | Always — this is the macOS-supported OAuth library Google itself defers to |
| **GTMAppAuth** | 5.0.0 (released 2025-05-01) | `https://github.com/google/GTMAppAuth.git` | 10.12 | Bridges AppAuth tokens into the GTMSessionFetcher used by GoogleAPIClientForREST + handles Keychain storage | Always — required to wire AppAuth into the calendar client |
| **GoogleAPIClientForREST_Calendar** | 5.3.0 (released 2026-05-12) | `https://github.com/google/google-api-objectivec-client-for-rest.git` | 10.15 | Type-safe Calendar v3 REST client (events.list, etc.) | Always for Calendar; pull ONLY the `_Calendar` subspec product, not the 200+ service umbrella |
| **gtm-session-fetcher** | 3.3+ (pulled in transitively by GTMAppAuth) | (transitive) | — | HTTP session fetcher with auth refresh hooks | Auto-resolved — do not add directly |
| **Sparkle** | 2.9.2 (released 2026-05-17) | `https://github.com/sparkle-project/Sparkle.git` | 10.13 | Optional auto-update | **Skip for v1** (single user, manual rebuilds). Add in v2 if multi-user. |

### Libraries we are explicitly NOT adding to v1

- **GoogleSignIn-iOS** — has historically had macOS gaps and pulls in browser-presentation deps that assume `UIViewController`. Use AppAuth directly.
- **KeychainAccess (kishikawakatsumi)** — last release v4.2.2 was March 2021 (5 years stale, 48 open issues). GTMAppAuth handles Keychain for us; if we need extra slots, ~80 LOC of `SecItemAdd`/`SecItemCopyMatching` is simpler than adding a stale dep.
- **`sindresorhus/Defaults`** (v9.0.8) — lovely lib but requires macOS 11+ wrapper boilerplate; Apple's `@AppStorage` covers our 3–4 prefs (selected sprite, lead-time minutes, enabled flag) without a dep.
- **`sindresorhus/LaunchAtLogin-Modern`** (v1.1.0, Dec 2023) — thin wrapper around `SMAppService.mainApp`. The first-party API is 4 lines; the wrapper adds dependency churn for no measurable benefit.
- **SpriteKit** — overkill for a single sprite + ~10-segment rope. `SKView` brings a full game-engine render loop and is awkward to embed in a transparent click-through overlay. CALayer is the right tool.
- **Metal directly** — premature. CALayer is GPU-composited under the hood; we'd be reimplementing what Core Animation already does.

---

## Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| **Xcode 15+** | The only practical IDE for Apple-platform builds (user is on Mac, Claude is on Windows) | User opens the SwiftPM `Package.swift` directly in Xcode (`File → Open` the folder) — no `.xcodeproj` needed in repo until we add signing |
| **`swift build`** (CLI) | Headless build on the user's Mac for fast iteration | Works for everything except the final signed `.app` bundle |
| **`swift package init --type executable`** | Bootstrap the project | One-time |
| **`codesign`** | Apple's CLI signing tool | Used by Xcode "Archive → Distribute"; can also be invoked manually for ad-hoc (`codesign --force --deep --sign - MyApp.app`) |
| **`xcrun notarytool submit`** | Notarization (only if Developer ID signing) | Replaces deprecated `altool`. Needs an app-specific password or App Store Connect API key. |
| **`xcrun stapler staple`** | Staples notarization ticket to `.app` | Last step before zipping for distribution |
| **`xcodebuild -archivePath ... -exportArchive`** | Reproducible build to a distributable `.app` | Wrap in a `Makefile` or shell script for v1; CI later. |

---

## Installation

Add to `Package.swift`:

```swift
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "PokemonDesktop",
    platforms: [.macOS(.v13)],  // MenuBarExtra requires macOS 13; SMAppService requires 13
    products: [
        .executable(name: "PokemonDesktop", targets: ["PokemonDesktop"])
    ],
    dependencies: [
        .package(url: "https://github.com/openid/AppAuth-iOS.git",
                 from: "2.0.0"),
        .package(url: "https://github.com/google/GTMAppAuth.git",
                 from: "5.0.0"),
        .package(url: "https://github.com/google/google-api-objectivec-client-for-rest.git",
                 from: "5.3.0"),
    ],
    targets: [
        .executableTarget(
            name: "PokemonDesktop",
            dependencies: [
                .product(name: "AppAuth",                       package: "AppAuth-iOS"),
                .product(name: "GTMAppAuth",                    package: "GTMAppAuth"),
                .product(name: "GoogleAPIClientForREST_Calendar",
                         package: "google-api-objectivec-client-for-rest"),
            ],
            resources: [
                .copy("Resources/Sprites"),   // vendored Pokémon GIFs
            ]
        )
    ]
)
```

**Info.plist additions (required):**
- `LSUIElement = true` — hides Dock icon, app lives in menu bar only
- `LSMinimumSystemVersion = 13.0`
- `NSUserNotificationAlertStyle = banner` (optional)
- (No App Sandbox entitlements for v1 distribution — sandbox makes loopback OAuth harder and we're not shipping via Mac App Store)

---

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| **AppAuth + GTMAppAuth** | GoogleSignIn-iOS | If shipping iOS too and want shared code — but for macOS-only, AppAuth direct is simpler and avoids historical macOS gaps |
| **GoogleAPIClientForREST_Calendar** | Raw `URLSession` against `https://www.googleapis.com/calendar/v3/...` | If you want zero deps and are willing to hand-roll pagination, auth-refresh, and DTO parsing for `events.list`. For v1 with 1 endpoint, this is *defensible* (saves ~6 MB binary size) but the client gives you type-safe `GTLRCalendar_Event` models for free. Stick with the client. |
| **CALayer + GIF** | SpriteKit (`SKScene` in `SKView`) | If we later want particle effects, physics for multiple sprites, or sprite sheets with frame-by-frame timing controls. Not needed for v1. |
| **CALayer + GIF** | Metal + `MTKView` | If we hit a CPU/GPU ceiling at 60fps with the rope, which is extremely unlikely for ~12 segments. |
| **`NSView.displayLink`** | `CVDisplayLink` (legacy C API) | If targeting macOS 13. Wrap in a protocol and pick the implementation at runtime via `if #available(macOS 14.0, *)`. |
| **`NSView.displayLink`** | `Timer` at 1/60 sec | macOS 13 fallback only. Acceptable for a 3-second fly-by; minor jitter not visible to user. |
| **`SMAppService.mainApp`** | LaunchAtLogin-Modern wrapper | Only if you want a SwiftUI `Toggle` binding for free. Two lines of `@AppStorage` + `try? SMAppService.mainApp.register()` is equivalent. |
| **Hand-rolled Verlet rope** | Box2D / SwiftPhysics bindings | Never for an 8–12 segment rope. The verlet integrator is ~30 LOC; constraint pass is ~15 LOC. Less code than a `.package(...)` line. |
| **SwiftPM-only repo** | Full `.xcodeproj` checked in | Once we start needing entitlements + signing, we'll generate an `.xcodeproj` via `swift package generate-xcodeproj` (deprecated but still works) or just open `Package.swift` in Xcode 15 which now does full app target builds. For v1, keep it SwiftPM-only. |

---

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `SMLoginItemSetEnabled` | Deprecated since macOS 13. Apple actively prints warnings; future macOS may remove. | `SMAppService.mainApp.register()` |
| `CVDisplayLink` (the C-API one) | Verbose, easy to leak, no Swift sugar. Still works but the new `NSView.displayLink` is one line. | `NSView.displayLink(target:selector:)` on macOS 14+, `Timer` fallback on 13 |
| `NSStatusItem` + manual `NSPopover` | ~100 LOC of AppDelegate plumbing for what `MenuBarExtra` does in one Scene | `MenuBarExtra(...) { ... }.menuBarExtraStyle(.window)` |
| `WKWebView` for OAuth | Google blocks embedded webviews per their secure-browser policy (since 2021). Will fail at consent. | `AppAuth` opens the user's default browser via `ASWebAuthenticationSession` / loopback redirect |
| GoogleSignIn-iOS on macOS | Repeatedly has macOS-specific bugs (presentation anchor expects `UIViewController`); AppAuth is what GoogleSignIn delegates to under the hood anyway | `AppAuth-iOS` direct |
| `NSImageView.image = NSImage(byReferencing: gifURL)` without `imageView.animates = true` | Will display the first frame only; silent gotcha | Always set `imageView.animates = true` AND set `imageView.canDrawSubviewsIntoLayer = true` if compositing in a CALayer tree |
| KeychainAccess library (v4.2.2, 2021) | 5 years stale, 48 open issues, no Swift 6 / strict-concurrency story. GTMAppAuth handles our only Keychain need. | Direct `SecItemAdd` if extra storage needed; ~80 LOC |
| Ad-hoc signed `.app` distributed via download | macOS quarantine flag + Gatekeeper will refuse to launch on first try; user gets "damaged or can't be opened" dialog. | Either (a) Developer ID + notarize, or (b) ad-hoc sign + tell user to `xattr -dr com.apple.quarantine MyApp.app` after download |
| `WKWebView` for the popover content | Massive overhead for a few labels and buttons | SwiftUI inside `MenuBarExtra` |
| Full `GoogleAPIClientForREST` umbrella product | Pulls all 200+ Google service stubs (~200 MB of generated code) | Only `GoogleAPIClientForREST_Calendar` subspec |
| Mac App Store sandbox for v1 | Sandbox blocks loopback HTTP server used by OAuth desktop flow; would need to switch to custom URL scheme + extra `LSApplicationCategoryType` plumbing | Skip the App Store entirely for a single-user hobby app |

---

## Stack Patterns by Variant

**If user has a paid Apple Developer account ($99/yr):**
- Sign with **Developer ID Application** certificate
- Notarize via `xcrun notarytool submit ... --wait`
- Staple with `xcrun stapler staple`
- Distribute the `.app` (or DMG) anywhere; opens cleanly on any Mac
- **Recommended path** — least friction long-term

**If user has only a free Apple ID:**
- **Ad-hoc sign**: `codesign --force --deep --sign - PokemonDesktop.app` (the `-` means ad-hoc identity)
- On first run, user right-clicks the `.app` → "Open" → confirms in the unsigned-app warning dialog
- OR: user runs `xattr -dr com.apple.quarantine PokemonDesktop.app` after copy to /Applications
- Acceptable for single-user dev installs; **DO NOT** post the binary publicly with this scheme

**If targeting macOS 13 (Ventura) as well as 14+:**
- Wrap `NSView.displayLink` in an `#available(macOS 14.0, *)` check
- Fall back to `Timer.scheduledTimer(withTimeInterval: 1.0/60.0, repeats: true)` — acceptable for our 3-sec fly-by
- All other choices in this stack work cleanly on macOS 13

**If we later need ambient walking pets (out of scope for v1):**
- Migrate sprite to **SpriteKit** with an `SKView` inside the same `NSPanel`
- Keep the same overlay window plumbing

---

## Version Compatibility

| Package | Compatible With | Notes |
|---------|-----------------|-------|
| `GTMAppAuth@5.0.0` | `AppAuth-iOS@2.0.0..<3.0.0`, `gtm-session-fetcher@3.3.0..<4.0.0` | SPM resolves these automatically. **GTMAppAuth 5.0 introduced a breaking Keychain storage migration** — fresh project, not a concern, but read the 5.0 release notes if you ever upgrade an existing user base. |
| `GoogleAPIClientForREST@5.3.0` | Swift 5.8+, macOS 10.15+ | Transitively depends on `gtm-session-fetcher`; resolution aligns with GTMAppAuth's pin |
| `Sparkle@2.9.2` | macOS 10.13+ | Distributed as a **binary target** in SwiftPM (download-on-resolve) — be aware if behind a corporate proxy |
| `SMAppService` | macOS 13+ | If you ever drop to macOS 12, you must fall back to `SMLoginItemSetEnabled` + a helper bundle (much more code) |
| `MenuBarExtra` | macOS 13+ | Hard floor — no fallback worth building |
| `NSView.displayLink` | macOS 14+ | See macOS 13 fallback above |
| Swift Concurrency (`async`/`await`) | Swift 5.5+ (we have 5.9+) | Use freely; mark Calendar API calls `async` |
| Swift 6 strict concurrency | Optional | Set `swiftSettings: [.enableUpcomingFeature("StrictConcurrency")]` if desired; not required for v1 |

---

## Build & Distribution Cheat Sheet

```bash
# Dev iteration (on the Mac)
swift build
swift run PokemonDesktop

# Build a distributable .app (manually, without an .xcodeproj)
# — easier: open Package.swift in Xcode 15+ which now produces a proper app bundle
#   via "Product → Archive"

# Ad-hoc sign (free, single-user)
codesign --force --deep --sign - ./build/PokemonDesktop.app

# Developer ID sign (paid)
codesign --force --deep --options runtime \
  --sign "Developer ID Application: David White Wolf (TEAMID)" \
  ./build/PokemonDesktop.app

# Notarize (paid path only)
ditto -c -k --keepParent ./build/PokemonDesktop.app PokemonDesktop.zip
xcrun notarytool submit PokemonDesktop.zip \
  --apple-id "mkarurosun@gmail.com" \
  --team-id "TEAMID" \
  --password "app-specific-password" \
  --wait
xcrun stapler staple ./build/PokemonDesktop.app
```

---

## Sources

| Source | URL | Used For | Confidence |
|--------|-----|----------|------------|
| GitHub release API (live query) | `gh api repos/google/google-api-objectivec-client-for-rest/releases/latest` → `v5.3.0` (2026-05-12) | GoogleAPIClientForREST version | HIGH |
| GitHub release API (live query) | `gh api repos/google/GTMAppAuth/releases/latest` → `5.0.0` (2025-05-01) | GTMAppAuth version + Keychain migration note | HIGH |
| GitHub release API (live query) | `gh api repos/openid/AppAuth-iOS/releases/latest` → `2.0.0` (2025-04-23) | AppAuth-iOS version | HIGH |
| GitHub release API (live query) | `gh api repos/sparkle-project/Sparkle/releases/latest` → `2.9.2` (2026-05-17) | Sparkle version | HIGH |
| GitHub release API (live query) | `gh api repos/kishikawakatsumi/KeychainAccess/releases/latest` → `v4.2.2` (2021-03-01) | KeychainAccess staleness verdict | HIGH |
| GitHub release API (live query) | `gh api repos/sindresorhus/LaunchAtLogin-Modern/releases/latest` → `v1.1.0` (2023-12-21) | LaunchAtLogin alternative analysis | HIGH |
| GitHub release API (live query) | `gh api repos/sindresorhus/Defaults/releases/latest` → `9.0.8` (2026-03-26) | Defaults alternative analysis | HIGH |
| `Package.swift` files (live fetched from main branches) | github.com/google/{GTMAppAuth,google-api-objectivec-client-for-rest}, github.com/openid/AppAuth-iOS, github.com/sparkle-project/Sparkle | Platform minimums, SPM URLs, dep ranges | HIGH |
| WWDC 2023 session 10054 | developer.apple.com/wwdc23/10054 | Confirmed `NSView.displayLink(target:selector:)` shipped in macOS 14 Sonoma | HIGH |
| Apple Developer Docs | developer.apple.com/documentation/appkit/nspanel, nswindow/level, nswindow/collectionbehavior | NSPanel + collection behavior recipe | HIGH |
| Apple Developer Docs | developer.apple.com/documentation/swiftui/menubarextra | macOS 13 floor for `MenuBarExtra` | HIGH |
| Apple Developer Docs | developer.apple.com/documentation/servicemanagement/smappservice | SMAppService introduced macOS 13, replaces `SMLoginItemSetEnabled` | HIGH |
| Apple Developer Docs | developer.apple.com/documentation/usernotifications | `UNUserNotificationCenter` + `UNCalendarNotificationTrigger` | HIGH |
| Google OAuth for desktop apps | developers.google.com/identity/protocols/oauth2/native-app | Loopback flow + PKCE as the macOS path | MEDIUM (couldn't fetch directly; recalled from prior context — verify when implementing OAuth phase) |

---

## Open Questions / Things to Verify in Implementation Phase

1. **`NSPanel` + `MenuBarExtra` coexistence** — `MenuBarExtra` runs the app's Scene graph; we need to construct the overlay `NSPanel` from an `NSApplicationDelegateAdaptor` since SwiftUI Scenes don't expose raw `NSWindow` references. Verify the bridge works without Dock icon flashing. *(Should be smooth — this is the standard pattern.)*
2. **Loopback OAuth port collision** — AppAuth picks an ephemeral port; verify no firewall prompts on macOS 14/15 Sequoia which tightened local-network privacy.
3. **`NSImageView.animates` inside a `CALayer` host** — when we composite the sprite into a CALayer scene-graph to position it via transforms, animated-GIF playback may not trigger automatically. May need to drive frames manually via `NSImageRep.currentFrame` on the display-link tick. *(Low risk; falls back to a frame-extraction approach if needed.)*
4. **Gatekeeper behavior of ad-hoc signed apps in macOS 15+** — Apple has been tightening Gatekeeper yearly. Confirm the `xattr -dr com.apple.quarantine` workaround still works on current macOS at distribution time.
5. **Strict-concurrency Sendable warnings** from GTMAppAuth (Obj-C bridged) — likely will need `@preconcurrency import GTMAppAuth`. Trivial fix, just call it out.

---

*Stack research for: native macOS menu-bar overlay + Google Calendar integration*
*Researched: 2026-05-24*
