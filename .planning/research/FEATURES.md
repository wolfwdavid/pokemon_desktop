# Feature Research

**Domain:** macOS menu-bar calendar-notification overlay (single-mechanic toy)
**Researched:** 2026-05-24
**Confidence:** MEDIUM (derived from PROJECT.md + category conventions for menu-bar utilities, calendar tools, and Google OAuth desktop flows; WebSearch was unavailable so live competitor comparison was not possible — category claims rest on training-era knowledge of Itsycal, Fantastical, Cron/Notion Calendar, Bartender, Stats, and the Google OAuth 2.0 for installed apps guide)

> **Scope discipline reminder.** This is a single-mechanic product per PROJECT.md: *Pokémon flies across the screen 5 minutes before each Google Calendar event.* Every feature below is judged against that one sentence. If a feature doesn't make the fly-by better, the calendar plumbing more reliable, or the menu-bar surface less embarrassing, it's an anti-feature.

---

## Feature Landscape

### Table Stakes (Users Expect These)

#### A. Menu-bar utility table stakes

These are the conventions any macOS menu-bar app inherits. Missing any one of these and the app feels like a half-finished hack — even David, the only user, will notice.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Tray icon (template image, monochrome, dark/light adaptive) | Every menu-bar app has one; coloured icons look like malware | S | Use SF Symbol or a 22pt template PNG; `MenuBarExtra` handles `.template` rendering. Pick something Pokémon-evocative but legally safe (a pokéball outline is iconic but trademarked — a generic ball or paw silhouette is safer) |
| Click tray icon → popover (not a menu) | Calendar/utility apps universally use popovers because they hold structured UI, not just commands. Itsycal, Fantastical, Stats, Bartender all do this | S | `MenuBarExtra(style: .window)` on macOS 13+; window dismisses on outside-click |
| "Quit" item | macOS convention; no way to fully exit otherwise on a `LSUIElement` app | S | Cmd+Q from popover or a button at the bottom |
| "Launch at login" toggle (default ON for v1, per PROJECT.md "App launches at login") | Calendar utility is useless if user has to remember to start it | S | `SMAppService.mainApp.register()` (macOS 13+); single API call, no helper bundle |
| "About" surface (version, link to repo, license) | Bare-minimum trust signal; users want to know what's running in their menu bar | S | Single line in popover or a hidden About sheet; show app version + "open repo" link |
| `LSUIElement = true` in Info.plist (no Dock icon, no main window) | Menu-bar utilities don't show in Dock or Cmd-Tab. Itsycal, Bartender, Stats all do this | S | Info.plist flag; nothing else. Without this, app shows up in Dock and feels wrong |
| Graceful handling of "user dragged us out of menu bar" (Sonoma+ feature) | macOS Sonoma lets users hide menu-bar items; app must not crash if the popover anchor disappears | S | `MenuBarExtra` handles this for you; just don't rely on tray-icon coordinates for anything |
| Single instance (don't launch twice) | Confusing UX if two tray icons appear | S | `NSRunningApplication` check at launch, or rely on macOS app singleton behaviour for `LSUIElement` apps |
| Notarisation + Developer ID signature | Unsigned/un-notarised apps trigger Gatekeeper warnings the user must right-click around. Even for personal use, code-signing keeps the OS from quarantining the binary on each rebuild | M | Requires Apple Developer Program ($99/yr). If David doesn't have one, document the right-click-to-open workaround |

#### B. Calendar-utility table stakes

These are what users expect from anything that says "I'll tell you about your calendar." Compare Itsycal, Fantastical mini, Cron/Notion Calendar — every one of these is present.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Next-event preview in popover ("Next: Meeting with Andrew, 14:30, in 23 min") | The one piece of info the user always wants when they click the tray icon | S | Top of popover; one line; bold the title, dim the time-until |
| Time-until display that updates live (no stale "in 5 min" that's been there for an hour) | If the popover is open and the time doesn't tick, the app feels frozen | S | `TimelineView(.periodic(from: .now, by: 60))` in SwiftUI updates every minute without any manual timer |
| List of today's remaining events (not just "next") | Single-next is too thin; users want to see the shape of the rest of the day | S | Scrollable list under the "next" line; clip to today |
| Event details on hover/click (title, time, calendar name, location, attendees if any) | Otherwise the popover is just a teaser and users go to Calendar.app anyway | S–M | Show title + start/end + calendar colour-dot; full attendee list is M (Google Calendar API returns it but rendering avatars is a rabbit hole — skip) |
| Calendar selection (which calendars trigger fly-bys) | Users have shared calendars (holidays, birthdays, team) they do NOT want a Pokémon flying for. Even a "primary only" v1 should surface this as a list, even if it's read-only "we're using: Primary" | S (read-only display) / M (multi-select with persistence) | PROJECT.md says "primary Google Calendar" for v1, but the popover should still tell the user which one is being watched. Multi-select is a v1.x add |
| Manual "Refresh now" / "Re-sync" button | Sync is async and can fail; users need a way to force it without quitting | S | Single button; show last-sync timestamp next to it |
| Sync status indicator (last synced 2 min ago, or "syncing...", or red dot on auth failure) | When the Pokémon doesn't fly, the user needs to know if it's because (a) no event, (b) sync failed, or (c) the app is broken | S | Three-state badge in popover footer |
| All-day event handling (skip them, or fly at a specific time) | Birthdays and holidays are all-day; flying a Pokémon at midnight for "Mom's Birthday" is wrong | S | Skip all-day events in v1; surface this as a known limitation in About |
| Declined-event handling (don't fly for events the user declined) | If the user said no to a meeting, they don't want a 5-min warning for it | S | Filter on `responseStatus == "declined"` in the Google Calendar event |
| Time-zone correctness (event in Europe at 23:00 local → fires at the user's local 5-min-before) | Calendar bugs around DST and travel are the most-reported issues in every calendar app's history | M | Always work in absolute `Date` (UTC instant) for scheduling, format to local for display. Test across DST boundary |

#### C. OAuth desktop-app table stakes

The Google OAuth 2.0 for desktop apps flow has well-known UX requirements. Skip any of these and the user gets stuck.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| First-run consent flow ("Sign in with Google" button → browser → loopback redirect → tokens in Keychain) | App is dead-on-arrival without this | M | Loopback redirect (`http://127.0.0.1:RANDOM_PORT`); spin up `NWListener` on launch of auth flow, kill it on completion. PKCE required (Google now requires it for installed apps) |
| Visible "Signing you in…" state while browser is open (don't just go silent) | If the popover looks frozen, user clicks again, breaks the loopback handoff | S | Disable the button, show spinner + "Complete sign-in in your browser" |
| Token refresh (silent, before access token expires) | Access tokens last 1 hour; without refresh, user re-auths every hour | S | Google's refresh-token flow is one POST; do it on next API call if expiry < 5 min away |
| Sign-out / disconnect | Users expect to be able to revoke; required for App Store review and for trust | S | Delete tokens from Keychain + revoke at `https://oauth2.googleapis.com/revoke` |
| Re-auth flow when refresh token is revoked (user manually unlinked at myaccount.google.com, password change, 6-month inactivity) | Refresh tokens *do* expire/get revoked. App must detect 401/`invalid_grant` and prompt re-sign-in instead of silently failing forever | M | On `invalid_grant`, clear tokens, set "needs re-auth" state, surface big "Sign in again" CTA in popover. Do NOT retry-loop |
| Keychain storage for tokens (not UserDefaults, not a plist) | Tokens are credentials. macOS Keychain is the correct location; users expect it; security reviewers require it | S | `kSecClassGenericPassword`, service = bundle ID, account = user email |
| Network-failure recovery (offline → online: re-sync silently, don't break the schedule) | Laptops sleep, wifi drops; the app must wake up and resume cleanly | S | On `NWPathMonitor` "satisfied" event, trigger a re-sync; on API timeout, retry with exponential backoff (max 3 tries, then surface error) |
| Minimum-scope request (`calendar.readonly` ONLY) | Per PROJECT.md constraint and Google's verification policy (broader scopes trigger app verification, which David doesn't want) | S | One scope string in the auth URL |
| Clear "what we access" copy on the sign-in screen ("We read your primary calendar events. We never write, never share, never store events on a server.") | Google's consent screen is generic; in-app copy reassures the user before they click | S | One paragraph above the "Sign in with Google" button |

#### D. Fly-by mechanic table stakes

What the *defining feature* itself needs to feel finished. PROJECT.md gives the visual spec; this row makes it operationally complete.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Sprite flies across primary display, left-to-right, ~3 seconds, over all windows/Spaces | Core mechanic per PROJECT.md | M | `NSPanel` with `.statusBar` window level, `collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary, .stationary]`, `ignoresMouseEvents = true` |
| Verlet-rope banner trailing the sprite with event title + countdown ("Meeting with Andrew in 5 min") | The defining visual; without rope physics this is just a sliding GIF | M | ~50 LOC verlet integration per Key Decisions; 8–12 segments; render on `CADisplayLink` at 60fps |
| Click-through (overlay never intercepts clicks, not even for one frame) | Non-negotiable per PROJECT.md Constraints | S | `ignoresMouseEvents = true` on the `NSPanel`; verify with `defaults write` test or by clicking through during a fly-by |
| Sprite picker (user can choose which Pokémon flies; small set is fine) | PROJECT.md Active requirement | S | Grid of ~10 sprite thumbnails in popover; persist choice in `UserDefaults`; default to Charizard or similar wing-having sprite that makes sense as "flying" |
| Manual "Fly now" test trigger in popover | PROJECT.md Active requirement; essential for debugging and for the "show a friend" demo | S | Button that fires the fly-by with a hardcoded "Test flight" banner. Critical: this also tells the user the app *works* before their next real meeting |
| Idempotent triggers (one fly-by per event, even across app restarts) | If the app restarts at 14:24 and the meeting is 14:30, it must not fire twice (once-already-fired-pre-restart, once-now). And if the user opens the popover at 14:26 it must not re-trigger | M | Persist "last-fired-for-event-id" set in `UserDefaults`; clear entries older than 1 day. Trigger = event ID has not been fired AND now is within (event_start - 5min, event_start - 4min] |
| Zero CPU when idle (no fly-by in progress) | PROJECT.md Constraints; menu-bar apps that burn battery get uninstalled | M | `CADisplayLink` only runs during fly-by; calendar poll is on a `Timer` with ≥60s interval; overlay window is created on-demand and `orderOut` immediately after fly-by completes |
| Pokémon sprite is recognisable / readable at fly-by speed | If you can't tell what Pokémon it is during the 3-second flight, the "Pokémon" half of the product is invisible | S | Use 64×64 or 96×96 GIFs (vscode-pokemon's "large" size); test at the actual fly-by speed before locking sprite size |
| Banner text is readable at fly-by speed | A banner you can't read is just a streak of pixels | S | Sans-serif, bold, ~18–22pt, white text with black 1px outline (works on any wallpaper); test with a busy wallpaper |

#### E. Fly-by edge cases (required handling)

These are the "what happens when…" cases that must have a defined answer before v1 ships, even if the answer is "we ignore it." Each one will hit David in the first week of using the app.

| Edge Case | Required Behaviour for v1 | Complexity | Notes |
|-----------|---------------------------|------------|-------|
| Back-to-back events (3 events all starting in the same 5-min window, e.g. 14:30, 14:31, 14:32) | Queue the fly-bys; fire them sequentially (one finishes, next starts). Do NOT overlap (two sprites with two banners on screen at once = chaos). Do NOT skip (silently dropping events = users miss meetings) | M | FIFO queue; each fly-by ~3s, so 3 back-to-back = 9s of overlay. Acceptable. If queue is >5 deep, collapse to one fly-by with banner "3 meetings in 5 min" |
| Two events at the exact same start time (different calendars) | Same as above: queue, don't overlap | S | Same queue; tie-break by event ID alphabetical |
| App was quit when trigger should have fired | On next launch, look at events whose trigger window is still open (start_time - 5min ≤ now ≤ start_time). If yes, fire it now (better late than never, if event hasn't started yet). If event has already started, do not fire (would be confusing/late) | S | Replay logic on launch; same idempotency set means we won't double-fire |
| Mac was asleep when trigger should have fired | macOS pauses `Timer` while asleep; on wake, check same "still in trigger window?" logic | S | `NSWorkspace.didWakeNotification`; same replay logic as above |
| User quits the app mid-flight (Cmd+Q during a fly-by) | Overlay window is torn down immediately; no zombie sprite stuck on screen; quit is honoured | S | `applicationWillTerminate` removes the overlay panel |
| User opens popover and hits "Fly now" during a real fly-by | Queue the test flight after the real one; don't interrupt | S | Same FIFO queue |
| Event title is extremely long ("Q3 OKR Planning + Cross-functional Sync with Eng, Design, PM, and Marketing — Bring Laptops") | Truncate with ellipsis OR shrink font OR wrap. Pick one. v1: truncate at ~50 chars + ellipsis | S | The banner has finite width; if text overflows, truncate |
| Event title is empty / no title set | Use "(No title) in 5 min" so the banner still says *something* | S | Defensive default |
| Event has been moved/deleted since last sync (we scheduled a fly-by for 14:30 but the user moved it to 16:00) | Do not fire the stale trigger. Re-sync should rebuild the trigger schedule on every poll | M | Don't pre-schedule N triggers far in advance; re-evaluate "what should fire in the next 60 seconds?" on every poll. Cheap and correct |
| Calendar API returns error / network is down at sync time | Surface in popover sync-status indicator; continue using last-known events for triggers; don't crash | S | Stale events still trigger correctly (Pokémon will still fly for the meeting we already know about); only NEW events are missed |
| User puts Mac into "Do Not Disturb" / Focus mode | v1: still fly (the overlay isn't a notification, it's a window, so Focus mode doesn't auto-suppress it). Document this. v1.x: respect Focus | S (do nothing) / M (Focus integration) | The whole point is "impossible to miss"; suppressing it during Focus is actually wrong for v1 |
| User is in full-screen app (Keynote, Zoom in fullscreen) | Sprite still flies over fullscreen apps. `collectionBehavior` must include `.fullScreenAuxiliary` for this to work | S | Set the flag once at panel creation. Without it, fullscreen apps hide the overlay — defeats the entire product |
| User is screen-sharing / recording (Zoom share, OBS) | Sprite appears in the share/recording. v1: this is fine and arguably hilarious. Document it. v1.x: optional "hide during screen share" toggle | S | No work in v1; CGWindowList API can detect active screen recording in v1.x |
| External monitor connected (PROJECT.md says single-display v1) | Fly on the primary display only; ignore extended displays | S | `NSScreen.main` only; document the limitation |
| Sprite GIF fails to load (corrupted file, removed from bundle) | Fall back to a default sprite; log error; don't crash | S | Defensive image-loading; default sprite is bundled as a `Data` fallback |

---

### Differentiators (Competitive Advantage)

Things that would make this feel more polished than the reel, while staying inside the single-mechanic boundary. These compete against the question *"why is this better than just watching the reel?"* — the answer is *because it's real, on your real calendar, and feels finished.*

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Per-Pokémon flight choreography (Charizard wing-flaps + arc, Pikachu runs along bottom, Lapras drifts low and slow, Gyarados serpentine) | Makes the sprite picker meaningful — picking a Pokémon actually changes the show. Currently in PROJECT.md the picker is cosmetic only | M | Each sprite has a `FlightStyle` enum (`flying`, `running`, `drifting`, `serpentine`); rope attach point and flight path vary. ~4 styles cover 10 sprites |
| Smart sprite selection per event type (calendar event keywords → sprite) | "Lunch with Sarah" gets Snorlax; "Standup" gets Pikachu; "Interview" gets Mewtwo. Delights without UI | M | Simple keyword → sprite map (~20 rules); user can disable for "random" mode. Falls back to user's default if no keyword matches |
| Banner shows attendee name when 1:1 ("Meeting with Andrew") vs event title for groups ("Q3 Planning") | The reel literally says "Meeting with Andrew" — extract the human name for 1:1s to match | S | If `attendees.length == 2` (you + one other), use other's `displayName`; else use event title |
| "Snooze this fly-by" while a flight is in progress (or right before) | If David is mid-presentation and a Pokémon is about to fly, he wants a panic button. Even though the overlay is click-through, a tiny "snooze next 10 min" item in the menu-bar popover serves this | S | Boolean state in tray; if active, suppress all fly-bys for N minutes; auto-clears |
| Pre-flight "head start" peek (sprite peeks in from left edge 10 seconds before the full flight, then retreats, then commits) | Gives the user a 10-second heads-up to the heads-up — gentler than a sudden 3-second cross-screen flight | M | Cute, but adds complexity to the trigger state machine. Skip unless v1 feels too abrupt in testing |
| Banner has subtle particle trail / sparkle following the rope | Polish detail that elevates the rope physics from "physics demo" to "intentional aesthetic" | M | `CAEmitterLayer` with a small white sparkle; 10–20 particles; cheap. Test with low-end Intel Macs for perf |
| "Streak" indicator in popover ("12 meetings caught this week thanks to Pokémon") | Light gamification; gives the popover something fun to show besides the next event | S | Increment a counter on each fly-by; show "Lifetime: X meetings announced" |
| Customisable lead time (5 min default, configurable 1–15 min) | PROJECT.md says hardcoded 5min for v1; this is the most obvious v1.x add | S | Stepper in popover; one `UserDefaults` key; recompute trigger schedule on change |
| Day-end "today, recapped" fly-by (5pm: sprite carries a banner with "5 meetings down, see you tomorrow") | Cute punctuation to the workday | S | Single scheduled event at 17:00 local; user can disable |
| Multiple sprite "team" rotation (cycles through your selected 3 favourites, never repeats two in a row) | Less repetitive than a single fixed sprite without going full "team management" feature creep | S | Multi-select in picker; round-robin with no-repeat memory |
| Auto-update via Sparkle | Allows shipping v1.x improvements without manual download. Stats, Bartender, Itsycal all use Sparkle | M | Sparkle framework + hosted appcast XML on GitHub Pages. Requires Developer ID signing. Skip if "I'm the only user, I'll rebuild" is fine |
| Easter-egg sprites on special days (Eevee on Eevee day, legendary sprites on holidays) | Pure delight; low cost; rewards observation | S | Date-based override map; ~5 entries |
| "Heads-down" mode (suppress fly-bys when calendar has "Focus" or "DND" or "Heads down" in title for the current time block) | Calendar-driven respect for deep work without OS Focus integration | S | Check current event's title for keywords; suppress fly-by if a "focus" event is active |
| Banner can include the meeting's video-call link (zoom.us/j/... shortened to "Zoom →") and… (NOTE: clickable would violate click-through; just *display* it) | Sees the link as it flies by; can copy it from the popover. Pure visual. | S | Regex-extract URL from event description; show as icon on banner; never make banner clickable |
| Sound option (cry of the flying Pokémon at the start of the flight) — *flag for PROJECT.md update* | The most-requested "but where's the sound?" answer. PROJECT.md explicitly says no sound, but call this out as the most common ask | S | Per-sprite WAV file; user opt-in; default OFF. **Conflict with PROJECT.md Out of Scope** — flag for owner decision |

---

### Anti-Features (Commonly Requested, Often Problematic)

Each anti-feature has a reason, not just a label. Pulled from PROJECT.md Out of Scope and expanded with category-typical scope traps.

#### From PROJECT.md (expanded with reasoning)

| Anti-Feature | Why Requested | Why Problematic | Alternative |
|--------------|---------------|-----------------|-------------|
| Ambient walking/idle Pokémon all day on the desktop | Looks fun in a demo video; reminds people of Shimeji/vscode-pokemon | Different product entirely. Requires per-frame CPU all day (battery), needs full pet-state machine (hunger, animations, click interactions), explodes scope from "calendar notifier" to "desktop pet platform." Single-mechanic is the whole thesis | If David wants ambient pets, install vscode-pokemon-on-desktop. This app stays focused on the fly-by |
| Multiple Pokémon teams, evolution, battles, shiny odds | "It would be cool if my Charmander evolved" / inherited from gaming muscle memory | Compounds combinatorial complexity (state machine, persistence, balancing); pulls UX from "calendar utility" to "game"; legal exposure goes from "fan use of sprites" to "implementing Pokémon mechanics," which is much riskier | Stay sprite-cosmetic. The sprite is a delivery vehicle for a banner, nothing more |
| Click interactions with the flying sprite (drag, feed, pet) | "I want to interact with it!" — gut reaction | Breaks the click-through invariant, which is *the* non-negotiable from PROJECT.md. Even a 100ms intercept window means David clicks a button under the banner and the click hits the sprite instead — feels broken | The popover is the interaction surface. The overlay is for one thing: announcing meetings |
| Non-Google calendars (Outlook, iCal, .ics import) | "I have multiple calendar accounts" | Each integration is its own auth flow, sync logic, edge cases, rate limits. iCal is read-via-EventKit (different permissions model); Outlook needs Microsoft Graph OAuth (different consent screen, different token model); .ics polling is its own beast. Triples the integration surface for v1 | v2 candidate per PROJECT.md. v1 proves the mechanic against the one calendar David actually uses |
| Windows or Linux support | "Could you port it?" | The whole tech stack (AppKit `NSPanel`, `.canJoinAllSpaces`, `MenuBarExtra`, SMAppService, Keychain) is macOS-only. Porting = full rewrite in Electron, which PROJECT.md explicitly rejected because click-through and across-Spaces overlay are worse there | Stay native. If a cross-platform version becomes interesting later, it's a separate product |
| Notification sound effects | "Where's the Pokémon cry?" — most-requested feature, guaranteed | PROJECT.md: "the user's audio focus belongs to whatever they're doing." If David is in a meeting and a Pikachu cry plays over his Zoom, the product becomes the problem. Visual-only respects the user's audio context | Listed above as differentiator with explicit OFF-default toggle, flagged as needing PROJECT.md owner decision. If shipping, **must default to OFF** and gate behind explicit opt-in |
| In-app event creation/editing | "While I'm here, let me make an event" | Doubles the scope (write scope on Calendar API requires app verification by Google — multi-week process), adds a whole UI surface, makes the app a calendar client instead of a calendar consumer | Cmd-click the event in the popover → opens Calendar.app or calendar.google.com. We are a *consumer* of the calendar |
| Multi-monitor handling beyond primary display | "I have an external monitor for meetings, can the sprite fly on that one?" | Multi-display brings: which monitor? all monitors? user-configurable? handling display hot-plug? handling Sidecar/iPad? Cleanly handled in v2 once primary-only is solid | Document the single-display limitation in About. v2 candidate |

#### Additional anti-features (category-typical scope traps)

| Anti-Feature | Why Requested | Why Problematic | Alternative |
|--------------|---------------|-----------------|-------------|
| Full settings/preferences window (`NSWindow` with tabs) | "Surely a real app has a Settings window" | PROJECT.md Key Decision: "OAuth UX location: first-run flow inside the menu-bar popover, no separate prefs window in v1." Prefs windows add another window class, NSWindowController, restoration logic, and require an app-name in Cmd-Tab. Popover is enough for v1's ~5 settings | Settings live in the popover. When settings count exceeds ~8 toggles, v2 introduces a prefs window |
| Statistics / analytics / "meetings per week" dashboard | "I want to see my time" | Different product (Rize, Timing). The popover is for "what's next," not "what was past" | The "streak" differentiator is the maximum acceptable dose of this |
| Cloud sync of settings / sprite picker across machines | "I want my settings on my other Mac" | Requires a backend, account system, sync conflict resolution. David is one user on one Mac per PROJECT.md | iCloud Key-Value Store *if* this ever becomes wanted (no backend, free); but defer until asked |
| Telemetry / crash reporting / analytics | "Sentry would help me debug" | Privacy posture: the app reads David's calendar. Sending *anything* to a server breaks the "no backend, no data leaves the machine" implicit contract. Adds a privacy disclosure burden | `os_log` to local Console.app is enough. David is the user *and* the developer |
| Custom sprite upload (user adds their own GIFs) | "Can I add my dog as a sprite?" | UI for sprite import, validation (size, format, frame count), persistence, security review (loading arbitrary user files), error states for malformed GIFs | v2 candidate. v1 ships with the curated ~10 |
| Slack/Discord/Teams integration ("flash meeting in Slack too") | "While you're notifying, notify everywhere" | Each integration is a full auth + API surface. The fly-by *is* the notification. If David misses it, he was AFK and no Slack ping would have helped | Single channel: the screen |
| Recurring-event special handling (different sprite for "standup" recurring events) | "My daily standup should be Pikachu every day" | The "Smart sprite selection per event type" differentiator already covers this via keyword matching — recurrence detection is extra plumbing for no extra value | Keyword matching covers it; sprite-per-event-id would be the next step if requested |
| Browser extension / web companion | "Let me set sprites from Chrome" | Different distribution channel, different security model, doubles the codebase | Mac app only |
| Onboarding tutorial / coach marks ("This is the tray icon! Click here to sign in!") | "Real apps have onboarding" | David is the only user and also wrote the spec. Empty-state copy + a "Sign in with Google" button is sufficient onboarding | Good empty-state copy in the popover, no animated tour |
| Pokédex info on the banner ("Charizard, Fire/Flying type") | "Show stats since it's a Pokémon" | Banner real estate is for the meeting info. Pokémon trivia competes with the meeting title for attention — defeats the point | The sprite IS the Pokémon reference. Don't put text on the banner that isn't meeting-related |
| Calendar event colour-matching ("Pokémon glows the colour of the calendar") | "Match my colour-coded calendar" | Sprites don't tint cleanly (GIF palettes); rope tinting would work but adds asset pipeline. Marginal value | If desired, tint the rope only (not the sprite) in v1.x |
| "Snooze all fly-bys for N hours" via menu-bar shortcut | "Sometimes I just don't want it today" | The "Snooze this fly-by" differentiator + heads-down mode covers this. A persistent global mute is a feature people forget they enabled, then complain the app is broken | Per-fly-by snooze + Heads-down mode are the answer |
| Apple Watch / iOS companion app | "Push the same notification to my watch" | Whole new platform, codebase, App Store submission. macOS Notification Centre forwards to Watch automatically if David wants belt-and-braces | Out of scope; not even v2 |
| AI-generated banner copy ("Your standup is in 5 min — you've got this!") | "LLM everything" | Latency, privacy (event titles to an LLM), cost, doesn't make the banner more readable. The literal event title is the right copy | Show the event title verbatim |

---

## Feature Dependencies

```
Calendar plumbing (sync events from Google) [v1 P1]
    └──requires──> Google OAuth flow (sign-in, tokens, refresh) [v1 P1]
                       └──requires──> Keychain integration [v1 P1]

Fly-by trigger (5 min before each event) [v1 P1]
    └──requires──> Calendar plumbing [v1 P1]
    └──requires──> Idempotency store (don't double-fire) [v1 P1]
    └──requires──> Overlay panel (NSPanel + canJoinAllSpaces) [v1 P1]
                       └──requires──> Click-through invariant (ignoresMouseEvents) [v1 P1]

Sprite picker [v1 P1, per PROJECT.md]
    └──requires──> Sprite asset pipeline (~10 GIFs vendored) [v1 P1]
    └──enhances──> Per-Pokémon flight choreography [v1.x differentiator]

Smart sprite per event-type [v1.x differentiator]
    └──requires──> Sprite picker [v1 P1]
    └──requires──> Multi-sprite asset pipeline [v1 P1]

Heads-down mode [v1.x differentiator]
    └──requires──> Calendar plumbing [v1 P1]
    └──enhances──> Fly-by trigger [v1 P1]

Banner text ("Meeting with Andrew in 5 min") [v1 P1]
    └──requires──> 1:1-detection logic (use attendee name) [v1.x differentiator]
                       └──requires──> Calendar API returns attendees (already in v1 read scope, no extra auth)

"Snooze this fly-by" [v1.x differentiator]
    └──requires──> Popover UI [v1 P1]
    └──conflicts──> "Streak" counter (snoozed fly-bys shouldn't count) [v1.x differentiator]

Sparkle auto-update [v1.x differentiator]
    └──requires──> Developer ID signing [v1 P1 if shipping to anyone else; v1.x if only David's machine]

Customisable lead time [v1.x differentiator]
    └──conflicts──> Idempotency window (currently hardcoded to 5min-1min trigger window; must parameterise)
```

### Dependency Notes

- **Click-through invariant is the load-bearing wall.** Every interaction-shaped feature (drag the sprite, click the banner, hover effects) collapses against it. PROJECT.md is explicit: this is non-negotiable. If a feature request requires breaking click-through, it's automatically rejected.
- **Idempotency store gates the trigger reliability.** Without it, restarts and re-syncs cause double-fires. With it, the trigger can re-evaluate on every poll cheaply and correctly. Build this *with* the trigger, not after.
- **Sprite asset pipeline gates everything sprite-related.** ~10 vendored GIFs is small enough that the "pipeline" is "drop them in `Resources/Sprites/`," but the flight-choreography and smart-selection differentiators need each sprite tagged with metadata (`flightStyle`, `keywords`). Decide the metadata schema in v1 even if only one default sprite uses it.
- **Multi-monitor is a v2 cliff.** Everything in v1 assumes `NSScreen.main`. The day we add a second monitor, *every* overlay-positioning calculation has to be re-thought. Worth a clean architectural break, not a feature-flag.
- **Customisable lead time conflicts with idempotency window.** v1 trigger logic is "fire if event.start - 5min ≤ now ≤ event.start - 4min." Making lead time configurable means the window itself becomes variable, and we need to be careful that changing the setting at 14:27 doesn't re-trigger a meeting whose now-extended trigger window suddenly includes "now."

---

## MVP Definition

### Launch With (v1)

The bare minimum to validate the core thesis: *Pokémon flying across the screen 5 min before a meeting makes meetings impossible to miss.*

- [ ] **Google sign-in (loopback OAuth) + Keychain token storage** — Without this there's no calendar. P1.
- [ ] **Token refresh + re-auth on invalid_grant** — Without this the app silently dies after 1 hour or after a password change. P1.
- [ ] **Calendar sync (primary calendar, periodic poll, ≥60s)** — The event source. P1.
- [ ] **Trigger evaluation (idempotent, re-evaluated each poll, handles app-was-quit and Mac-was-asleep replays)** — The schedule engine. P1.
- [ ] **Overlay panel (NSPanel, canJoinAllSpaces, fullScreenAuxiliary, statusBar level, ignoresMouseEvents)** — The window where the fly-by happens. P1.
- [ ] **Sprite fly-by (left-to-right, ~3s, 60fps via CADisplayLink)** — The visual. P1.
- [ ] **Verlet-rope banner with event title + "in 5 min"** — The defining detail per PROJECT.md and the reel. P1.
- [ ] **Menu-bar tray icon + popover** — The control surface. P1.
- [ ] **Popover shows: next event, today's remaining events, sync status, sign-out, "Fly now" test button, sprite picker, quit** — Minimum useful popover. P1.
- [ ] **Launch at login (SMAppService)** — Per PROJECT.md Active. P1.
- [ ] **Idempotency persistence (UserDefaults set of fired event IDs, daily cleanup)** — Prevents double-fires. P1.
- [ ] **Edge cases: back-to-back queue, all-day skip, declined skip, empty-title fallback, long-title truncation, stale-event invalidation, sleep/wake replay** — Required for the app to not feel broken in week 1. P1.
- [ ] **Defensive: graceful network failure (sync errors surface in popover; last-known events still trigger)** — P1.

### Add After Validation (v1.x)

Add once the core mechanic is proven and David is using it daily.

- [ ] **Per-Pokémon flight choreography** — Add when the single flight-style starts feeling repetitive (1–2 weeks of use)
- [ ] **Smart sprite per event type** — Add when David asks "can lunch meetings be Snorlax?"
- [ ] **1:1 attendee-name banner ("Meeting with Andrew")** — Add immediately if v1 banners with raw titles feel less personal than the reel
- [ ] **Snooze this fly-by** — Add the first time a Pokémon flies during something David didn't want interrupted
- [ ] **Customisable lead time** — Add when 5 min proves consistently wrong (most likely too late for travel-included events)
- [ ] **Heads-down mode** — Add when David wants to use the app during deep-focus blocks without flying interruptions
- [ ] **Multi-calendar selection** — Add when David adds a second calendar source and wants to filter
- [ ] **Sparkle auto-update** — Add when the cycle "build locally → copy DMG to Mac → reinstall" becomes annoying
- [ ] **Streak counter** — Add for fun once everything else feels stable

### Future Consideration (v2+)

Defer until v1 + v1.x have proven the product.

- [ ] **Multi-monitor support** — Architectural cliff; needs a clean break, not a feature flag
- [ ] **Non-Google calendars (Outlook, iCal, .ics)** — Each is its own auth + sync surface
- [ ] **Settings window** — When in-popover settings exceed ~8 toggles
- [ ] **Custom sprite upload** — Requires validation/security work
- [ ] **Focus-mode integration** — macOS Focus API; only if "always fires" proves wrong
- [ ] **Pre-flight peek (heads-up to the heads-up)** — Only if v1's sudden full-flight feels too abrupt
- [ ] **Day-end recap fly-by** — Pure polish, deferrable indefinitely
- [ ] **Easter-egg date-based sprites** — Pure polish, deferrable indefinitely

---

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Google OAuth + Keychain | HIGH | MEDIUM | P1 |
| Token refresh + invalid_grant recovery | HIGH | LOW | P1 |
| Calendar sync (primary, periodic) | HIGH | LOW | P1 |
| Trigger evaluation (idempotent) | HIGH | MEDIUM | P1 |
| Overlay panel (all-Spaces, click-through, fullscreen-aux) | HIGH | MEDIUM | P1 |
| Sprite fly-by animation (60fps) | HIGH | MEDIUM | P1 |
| Verlet-rope banner | HIGH | MEDIUM | P1 |
| Menu-bar tray + popover (next event, today, sync status, "Fly now", sign-out, sprite picker, quit) | HIGH | MEDIUM | P1 |
| Launch at login | MEDIUM | LOW | P1 |
| Sleep/wake + restart replay logic | HIGH | LOW | P1 |
| Back-to-back fly-by queueing | MEDIUM | LOW | P1 |
| All-day / declined / empty-title handling | MEDIUM | LOW | P1 |
| Per-Pokémon flight choreography | MEDIUM | MEDIUM | P2 |
| Smart sprite per event-type | MEDIUM | MEDIUM | P2 |
| 1:1 attendee-name banner | MEDIUM | LOW | P2 |
| Snooze this fly-by | MEDIUM | LOW | P2 |
| Customisable lead time | MEDIUM | LOW | P2 |
| Heads-down mode (keyword-based) | MEDIUM | LOW | P2 |
| Multi-calendar selection | LOW (single user) | LOW | P2 |
| Sparkle auto-update | LOW | MEDIUM | P2 |
| Streak counter | LOW | LOW | P3 |
| Easter-egg date sprites | LOW | LOW | P3 |
| Particle trail on rope | LOW | MEDIUM | P3 |
| Day-end recap fly-by | LOW | LOW | P3 |
| Pre-flight peek | LOW | MEDIUM | P3 |
| Multi-monitor | MEDIUM | HIGH | P3 (v2) |
| Non-Google calendars | LOW (single user, uses Google) | HIGH | P3 (v2) |
| Settings window | LOW | MEDIUM | P3 (v2) |
| Custom sprite upload | LOW | MEDIUM | P3 (v2) |

**Priority key:**
- P1: Must have for launch (v1)
- P2: Should have, add post-validation (v1.x)
- P3: Nice to have, future consideration (v2+)

**Complexity key (S/M/L per quality-gate spec):**
- S (hours): Single function, single state, well-trodden path
- M (a day): Multiple components, one or two edge cases, integration glue
- L (multi-day): New subsystem, multiple edge cases, async coordination

(The matrix above uses HIGH/MEDIUM/LOW for cost. The detailed S/M/L sizing is inline in each table-stakes / differentiator row.)

---

## Competitor Feature Analysis

| Feature | Itsycal | Fantastical (menu-bar mini) | Cron / Notion Calendar | Our Approach |
|---------|---------|------------------------------|------------------------|--------------|
| Tray icon | Date number ("24") | Logo | Logo + day | SF Symbol or pokéball-evocative template icon |
| Popover content | Mini month + agenda list | Full agenda + quick-add | Full agenda + Zoom join | Next event + today's list + sync status + "Fly now" + sprite picker + quit |
| Next-event preview | Yes | Yes | Yes | Yes (top line of popover) |
| Calendar sources | macOS EventKit (proxy for all) | EventKit + native Google/Exchange | Native Google | **Native Google only** (per PROJECT.md) |
| Pre-meeting notification | OS-native (banner) | OS-native + custom alerts | OS-native + join-button | **Sprite fly-by across screen** (this is our entire reason to exist) |
| Snooze | OS-level (notification snooze) | In-app per event | In-app per event | "Snooze this fly-by" (v1.x), Heads-down mode (v1.x) |
| Quick-add event | Yes (natural language) | Yes (natural language, signature feature) | Yes | **No** — anti-feature; we're read-only |
| Settings window | No (popover only) | Yes (separate window) | Yes | **No** for v1 (popover only); revisit at v2 |
| Auto-update | Sparkle | Sparkle / App Store | Auto / App Store | Sparkle in v1.x |
| Launch at login | Yes | Yes | Yes | Yes (SMAppService) |
| Multiple calendars | Yes (EventKit shows all) | Yes (multi-account) | Yes (multi-account) | Primary only v1; multi-select v1.x; multi-account v2 |
| Across all macOS Spaces | N/A (notifications) | N/A (notifications) | N/A (notifications) | **Yes** — canJoinAllSpaces (our differentiator) |
| Over fullscreen apps | N/A (notifications, hidden by some fullscreen apps) | N/A | N/A | **Yes** — fullScreenAuxiliary (our differentiator) |
| Click-through overlay | N/A | N/A | N/A | **Yes** — ignoresMouseEvents (our defining constraint) |

**The honest competitive position:** Itsycal/Fantastical/Cron are *better* calendar utilities. They have more calendar sources, real settings, quick-add, multi-account. We are deliberately a *worse* calendar utility along every conventional axis, in exchange for the *only* product on the market where a verlet-roped Pokémon physically flies across your screen to tell you about a meeting. The popover only needs to be good enough that the fly-by feels like part of a finished product, not a tech demo.

---

## Sources

- **PROJECT.md** at `C:\Users\Mkaru\repos\macbook_app\pokemon\.planning\PROJECT.md` — primary source for scope, constraints, key decisions, and Out of Scope reasoning. HIGH confidence.
- **macOS menu-bar utility category conventions** (Itsycal, Bartender, Stats, Fantastical, Cron/Notion Calendar) — training-era knowledge of category UX patterns; no live verification was possible because WebSearch was denied in this run. MEDIUM confidence on specific competitor feature claims; HIGH confidence on the *category-level* patterns (tray icon + popover, launch at login, no Dock icon via LSUIElement, About surface) which have been stable for 10+ years.
- **Google OAuth 2.0 for installed/desktop apps** (developers.google.com guidance for loopback redirect, PKCE, refresh tokens, `invalid_grant` handling, scope minimisation) — MEDIUM confidence; the flow has been stable since 2019, PKCE requirement was added in 2022. Should be re-verified at implementation time.
- **Tom Boutin's "quakpit" reel** (referenced in PROJECT.md `.reel_frames/`) — direct visual inspiration; not independently verified in this research.
- **jakobhoeg/vscode-pokemon** (referenced in PROJECT.md) — sprite vocabulary source; not the interaction model.
- **AppKit overlay patterns** (`NSPanel` + `.statusBar` level + `collectionBehavior.canJoinAllSpaces` + `ignoresMouseEvents`) — well-documented Apple-developer-forum / Stack Overflow pattern for the "draws over everything, intercepts nothing" overlay. HIGH confidence on the API surface; LOW confidence on the specific incantation needed for `fullScreenAuxiliary` to play nice with Stage Manager — flag for verification at implementation time.

### Confidence caveats and flags for owner decision

1. **WebSearch was denied this run** — all category-comparison claims rest on training-era knowledge. Re-verify Itsycal/Fantastical/Cron features at implementation time if any of them inform a P1 decision.
2. **Sound effects** are listed as a differentiator and also as an anti-feature per PROJECT.md. Flagged as needing owner decision; recommended default is **stay anti-feature** unless David explicitly wants opt-in cries.
3. **Stage Manager interaction** with `.fullScreenAuxiliary` overlays is the most likely AppKit gotcha not covered by PROJECT.md. Flag for implementation-time research.
4. **Notarisation** is listed table stakes but requires $99/yr Apple Developer Program. If David doesn't want to pay, document the right-click-to-open workaround and downgrade this row.

---
*Feature research for: macOS menu-bar calendar-notification overlay (single-mechanic Pokémon fly-by toy)*
*Researched: 2026-05-24*
