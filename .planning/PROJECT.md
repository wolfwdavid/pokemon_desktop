# Pokémon Desktop

## What This Is

A macOS menu-bar app that lives quietly in the background. Five minutes before any Google Calendar event, a Pokémon sprite flies across the user's entire screen (over every window, across every Space) dragging a verlet-rope banner that displays the meeting title and countdown — e.g. *"Meeting with Andrew in 5 min"*. Inspired by Tom Boutin's "quakpit" airplane-banner reel; the sprite vocabulary is borrowed from the `vscode-pokemon` extension (animated GIFs, gens 1–4).

For one user: David. Single-purpose calendar-notification toy, not a desktop-pet platform.

## Core Value

**Calendar meetings are impossible to miss because a Pokémon physically flies across your screen 5 minutes before each one, carrying a readable banner.** If the flight + banner readability + 5-minute trigger work, the product works. Everything else is polish.

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- Current scope. Building toward these. -->

- [ ] User can sign in with Google and grant Calendar read access
- [ ] App fetches the primary Google Calendar's upcoming events on a periodic schedule
- [ ] App schedules a notification trigger 5 minutes before each upcoming event
- [ ] When a trigger fires, a Pokémon sprite animates left-to-right across the entire screen, over all windows, on all Spaces
- [ ] A rope-physics banner trails behind the sprite displaying the event title and countdown ("Meeting with X in 5 min")
- [ ] The overlay is click-through (does not block the user's clicks underneath)
- [ ] App lives in the menu bar with a tray icon; popover shows next event and a manual "fly now" test trigger
- [ ] App launches at login and persists Google auth tokens securely in the macOS Keychain
- [ ] User can pick which Pokémon flies (small set; one default is fine for v1)

### Out of Scope

<!-- Explicit boundaries. Includes reasoning to prevent re-adding. -->

- Ambient walking/idle Pokémon on the desktop all day — that's a different product (vscode-pokemon-on-desktop); we are single-mechanic
- Multiple Pokémon teams, evolution, battles, shiny odds — feature creep from vscode-pokemon
- Click interactions with the flying sprite (drag, feed, etc.) — the overlay is click-through by design
- Non-Google calendars (Outlook, iCal, .ics import) — Google OAuth is the v1 contract; others are v2 candidates
- Windows or Linux support — explicitly a macOS app
- Notification sound effects — visual-only; the user's audio focus belongs to whatever they're doing
- In-app event creation/editing — read-only consumer of Calendar
- Multiple-monitor handling beyond "primary display" — v1 ships single-display; multi-monitor is v2

## Context

- **Inspiration reel:** Tom Boutin's "quakpit" — pink airplane crosses macOS screen pulling a verlet-rope banner ("Meeting with Andrew in 5 min"). Sample frames in `.reel_frames/` (gitignored). The rope physics behind the plane is the defining visual detail.
- **Sprite reference:** `jakobhoeg/vscode-pokemon` (Apache-2.0 wrapper, fan-use Pokémon GIFs). Animated GIFs for gens 1–4 are publicly available; we'll vendor a small subset rather than ship hundreds.
- **Dev/test split:** Claude Code is running on Windows (project path `C:\Users\Mkaru\repos\macbook_app\pokemon`). User has a Mac to test on. Practical implication: Claude writes Swift code blind on Windows; user runs Xcode/`swift build` and reports back. Tight feedback loop is essential.
- **Repo:** `https://github.com/wolfwdavid/pokemon_desktop` (empty, public, `origin` already set).

## Constraints

- **Tech stack**: Native Swift + AppKit + SwiftUI for menu-bar surface — Picked over Electron/Tauri for true macOS overlay polish (NSPanel `.canJoinAllSpaces` + `.statusBar` level + click-through is the textbook approach and Electron is noticeably worse here)
- **Platform**: macOS 13+ (Ventura) target — MenuBarExtra SwiftUI requires macOS 13; lets us avoid AppDelegate boilerplate for the tray
- **Build environment**: Xcode required, on the user's Mac — Claude cannot compile/run Swift from the Windows dev machine; user is the build runner
- **Auth**: Google OAuth via loopback redirect (installed-app flow), tokens in Keychain — No backend server; per Google's OAuth 2.0 for desktop apps, loopback IP + Keychain storage is the supported pattern
- **Calendar permissions**: read-only `calendar.readonly` scope — Minimum-necessary access; we never write to the user's calendar
- **Performance**: 60 fps sprite + rope while flying (~3 seconds per fly-by), zero CPU when idle — A menu-bar app that burns battery is uninstalled fast
- **Click-through invariant**: The overlay window must never intercept clicks even momentarily — Anything else feels broken; this is non-negotiable
- **Sprite assets**: Vendored fan-use Pokémon GIFs, non-commercial — Matches `vscode-pokemon`'s legal posture; small set (~10) not the full Pokédex
- **License**: MIT or Apache-2.0 for our code; sprites carry their own implied fan-use status — Keep our license clean even if assets are gray-area

## Key Decisions

<!-- Decisions made during initialization. Open ones flagged for the user to override. -->

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Native Swift + AppKit (not Electron/Tauri) | User has Mac; overlay-across-Spaces + click-through is best-in-class on AppKit; rope physics at 60fps is trivial on CADisplayLink | — Pending |
| macOS 13+ minimum | MenuBarExtra ergonomics; covers >90% of active Macs in 2026 | — Pending |
| Google Calendar OAuth in v1 (not mocked, not .ics) | User explicitly requested real OAuth; mocking adds throwaway scaffolding | — Pending |
| Single-mechanic v1 (no ambient pets, no multi-team) | User explicitly rejected scope expansion | — Pending |
| **Verlet rope**: roll our own (~50 LOC) | The rope is 8–12 segments; a library is overkill and Swift has none popular enough to be safer than 50 LOC | ⚠️ Flag if you'd rather pick a library |
| **Sprite source**: vendor ~10 GIFs from vscode-pokemon repo at planning time | Avoids runtime fetching; we don't need all 493 gen 1–4 Pokémon for a single-mechanic app | ⚠️ Flag if you want different/more sprites |
| **OAuth UX location**: first-run flow inside the menu-bar popover, no separate prefs window in v1 | One surface for everything; prefs window is v2 if needed | ⚠️ Flag if you want a settings window |
| **Trigger lead time**: hardcoded 5 minutes in v1, configurable later | Matches the reel exactly; "configurable" is a v2 surface | — Pending |
| GSD model profile: Inherit (Opus 4.7 for all agents) | User explicitly chose; depth matters for greenfield | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd:transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-05-24 after initialization*
