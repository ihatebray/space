# Space

Space is a personal Windows browser built on Firefox. It's for one person and a couple of friends. What matters most, in order:

1. The interface and design (calm, rounded, light; it should feel like a native Windows 11 app).
2. Speed and low memory use.
3. Features most browsers don't have.

Web compatibility, video and extensions must keep working the way they do in Firefox, so don't remove engine features.

For how to build the look (tokens, prefs and a recipe per component), see `SPACE-LOOK.md`.

The interactive design mockup is at https://claude.ai/artifact/7bMU9d9VGGgw2iHhpCyUpe (board "Space — v2"; it replaces the older "Space — buildable version" board). This file is the written version of it.

## How to work

- Change the interface code in `browser/base/content`, `browser/components` and `browser/themes`. Don't change engine code (C++/Rust) unless a feature truly needs it.
- Develop with the artifact build in `mozconfig`. After interface-only changes, `./mach build faster` then `./mach run` is enough.
- Put Space features in their own files where possible (for example `browser/themes/shared/space/*.css` and `browser/base/content/space/*.mjs`), and keep edits to Firefox's own files small. That keeps merging new Firefox releases easy.
- Space defaults go in `browser/branding/space/pref/firefox-branding.js`.
- Work in small steps. After each feature, build, run and check it before starting the next.

## Design tokens

| Token | Value |
|---|---|
| Accent | `hsl(228, 72%, 50%)` light, `hsl(228, 72%, 68%)` dark; user-adjustable hue |
| Icon gradient | `linear-gradient(150deg, hsl(228,88%,64%), hsl(246,74%,47%))` |
| Font | Segoe UI Variable (system), Inter as fallback |
| Corners, default "round" | address pill 17px, cards 20px, window content 14px, floating surfaces 24px, tiles 16px |
| Corners, other presets | "soft" and "sharp" (smaller values) |
| Window material | Mica by default (follows the wallpaper). Options: Mica, Acrylic, "Clear Acrylic" (thinnest blur), Flat |
| Tint | Off / Subtle (default) / Strong: how much accent colour mixes into the window background |
| Theme | Light (default) and Dark |
| Motion | Short, soft easing `cubic-bezier(.2,.8,.2,1)`, 200–400ms. Turned off by an "Animations" setting and by Windows reduced-motion |

## Layout

The page sits in a rounded content card inside the window frame, with a small gap around it so the Mica frame shows. The window has standard Windows caption buttons (minimize, maximize, close), and hovering maximize must still show Windows Snap Layouts.

### Sidebar (left by default, can move right)

Vertical tabs replace the top tab strip. From top to bottom:

- A header with the profile or space name ("Personal").
- **Essentials:** a 3×2 grid of pinned site tiles (icon only, rounded tiles). They stay open and never close.
- **Folders:** named, collapsible groups of tabs, with a rotating chevron and a tab count.
- **New tab** button.
- **Today's tabs:** ordinary tabs, each with its icon, title and a close button on hover.
- A bottom row of small buttons: downloads, history, light/dark toggle, Customize.

### Address bar

There are four positions. **Floating** is the default:

- **Floating:** a pill centred over the top of the page. When idle it shrinks to about 300px wide and widens to about 560px on hover or focus. Back, forward and reload appear when it widens.
- **Top:** in the title row.
- **In the sidebar:** at the top of the sidebar.
- **Bottom:** under the page. Back and forward must show here too.

### Quick access bar

A thin rail (about 52px) on the opposite side from the sidebar. Its buttons open a 300px rounded panel that slides out:

- Bookmarks.
- History, grouped by "Today" with times.
- Downloads, with progress bars.
- Notes, a plain text area saved between sessions.
- Media, controlling whatever is playing.
- Below a divider: shortcuts to 2–3 web apps that open in the panel.

The rail can be switched off.

### Full-screen content

The window frame disappears and the page fills the window, still with rounded corners.

- Pointing at the left edge slides the sidebar in as a floating overlay.
- Pointing at the top-right corner shows a small floating bar: Customize, "Exit full-screen", minimize, restore and close.
- The first time, a toast explains both.

### Split view

Two pages side by side with a draggable divider (25–75%). The active page gets an accent outline.

### Tab sleeping

Inactive tabs unload after a set time (5 min / 15 min / 1 hr / Never; default 15 min). Sleeping tabs are dimmed (about 0.72 opacity) with a small moon, and wake when clicked. Firefox already unloads tabs, so build on its tab unloading rather than writing a new system.

### Welcome page (new tab)

Vertically centred:

- A large clock.
- A greeting ("Good afternoon").
- A search pill with a Ctrl L hint.
- The Essentials as icons.
- Two cards: "Continue reading" (recent pages) and "Today" (weather or agenda).

### Customize panel

Slides in from the right. Sections:

- **Appearance:** Light or Dark, as preview cards.
- **Colour:** 8 swatches (Blue 228, Violet 262, Pink 330, Red 4, Orange 24, Green 150, Teal 178, Sky 200) plus a hue slider and a tint level.
- **Material:** cards with small previews.
- **Layout presets:** Sidebar, Classic, Zen, Side by side.
- **Address bar position** and **tab style**, shown as small diagrams.
- **Sidebar side, Corners, Density:** segmented buttons.
- **Switches:** Full-screen content, Split view, Quick access bar, Shrink floating address bar when idle, Back and forward buttons, Animations.

## Order of work

1. Get the Space build running (branding is already done).
2. Default to vertical tabs and the rounded content card, with Mica.
3. Sidebar: Essentials, folders, today's tabs and the bottom row.
4. Floating address bar.
5. Customize panel with theme, colour and material.
6. Quick access bar.
7. Full-screen content mode.
8. Split view.
9. Tab sleeping settings and look.
10. Welcome page.

## v2 changes (these win over anything above)

- **Dark mode styles:** Graphite (default: neutral greys, frame `#1E1E20`, page `#262628`, floating surfaces `#2C2C2F`, text `#ECECEE`), Slate (cool), Mocha (warm) and True black. Light styles: Paper (default), Mist and Sand. Window tint is a 0–100% slider, kept low in dark mode so it stays neutral.
- **Spaces:** separate groups of tabs (Personal, Work, Lisbon), each with its own colour. Switch them from the sidebar footer or the sidebar header menu. Essentials are shared across all spaces.
- **Sidebar:** Expanded, Icons only (64px, labels fade out) or Auto-hide (slides in from the edge). Width is a 200–320px slider. The active tab gets an accent bar that springs in.
- **Bottom dock** replaces the full-width bottom bar: a compact floating pill under the page in use with back, forward, reload, the address, bookmark and a tab count. No empty strip.
- **Full-screen content:** pointing at the top edge slides the address bar down (nav buttons, address, split, customize). The left edge shows tabs, and the top-right corner shows Exit full-screen plus the window buttons. A small handle at the top centre hints at the pull-down.
- **Command bar** (Ctrl K, or a click on the address bar): one search box for tabs, actions (split, full-screen, theme, customize, move space) and the web.
- **Quick access dock:** a floating vertical pill. Icons magnify slightly on hover and show tooltips, and panels slide out next to it.
- **Customize** has three tabs:
  - **Look:** mode, style, accent (swatches, hue, per-space colour), material, window tint, corner roundness (0–24px), font (Segoe UI, Inter, Geist) and text size.
  - **Layout:** presets (Space, Classic, Minimal, Compact), address bar position, tab placement, sidebar mode, side, width, space around the page, density, and dock, Essentials and title toggles.
  - **Behaviour:** animation speed (Off, Calm, Normal, Snappy), tab sleeping, full-screen, split view, command bar, address bar shrinking, back and forward buttons, and close buttons.
- **Motion:** one easing curve `cubic-bezier(.22,1,.36,1)` with a springier `cubic-bezier(.34,1.5,.64,1)` for small pops. All durations scale with the animation-speed setting and turn off with Windows reduced motion.
