# How to get the Space look

This is the build guide for the look on the **"Space — v2"** board of the mockup (https://claude.ai/artifact/7bMU9d9VGGgw2iHhpCyUpe). `SPACE.md` says *what* Space is. This file says *how* to make Firefox look and move like the mockup. Where the two disagree, the mockup wins, then this file, then `SPACE.md`.

Before touching `browser/themes/`, `browser/extensions/newtab/` or `toolkit/themes/`, read the `AGENTS.md` in that folder (repo rule). Look things up with `searchfox-cli`. Every Firefox pref, file or ID named below is a starting point: confirm it exists in this checkout before building on it, because Firefox moves fast.

## 1. Architecture: one switchboard, many attributes

Don't scatter hard-coded colours. Build three pieces:

1. **Prefs** (`space.*`) hold every Customize setting. Put the defaults in `browser/branding/space/pref/firefox-branding.js`.
2. **`browser/base/content/space/SpaceTheme.sys.mjs`** reads the prefs and watches them with `Services.prefs.addObserver("space.", …)`. It writes attributes and CSS variables onto each browser window's `document.documentElement`, for example `space-mode="dark"`, `space-style="graphite"`, `space-material="mica"`, `space-addr="float"`, `space-sidebar="compact"`, plus `--space-hue`, `--space-radius`, `--space-gap` and `--space-d`. Changes must apply live without a restart, the same way they do in the mockup.
3. **`browser/themes/shared/space/*.css`** holds all styling. Split it into `tokens.css`, `frame.css`, `sidebar.css`, `urlbar.css`, `dock.css`, `fullscreen.css`, `panels.css` and `motion.css`. Register the files in the themes `jar.inc.mn` and load them from `browser.xhtml` next to the existing stylesheets. Keep edits to Firefox's own CSS as small overrides.

Never use `userChrome.css`. Everything is built in.

### Prefs

| Pref | Values | Default |
|---|---|---|
| `space.theme.mode` | light, dark, system | system |
| `space.theme.lightStyle` | paper, mist, sand | paper |
| `space.theme.darkStyle` | graphite, slate, mocha, oled | graphite |
| `space.theme.hue` | 0–359 | 228 |
| `space.theme.perSpaceColor` | bool | true |
| `space.theme.tint` | 0–100 | 35 |
| `space.theme.material` | mica, acrylic, clear, flat | mica |
| `space.theme.radius` | 0–24 | 16 |
| `space.theme.font` | segoe, inter, geist | segoe |
| `space.theme.textSize` | s, m, l | m |
| `space.layout.tabs` | sidebar, top | sidebar |
| `space.layout.sidebarMode` | expanded, compact, hidden | expanded |
| `space.layout.sidebarSide` | left, right | left |
| `space.layout.sidebarWidth` | 200–320 | 252 |
| `space.layout.addr` | float, top, sidebar, bottom | float |
| `space.layout.gap` | 0–16 | 8 |
| `space.layout.density` | compact, cozy, roomy | cozy |
| `space.layout.dock`, `.essentials`, `.pageTitle` | bool | true |
| `space.motion` | off, calm, normal, snappy | normal |
| `space.addr.shrink`, `space.addr.navButtons`, `space.cmdbar` | bool | true |
| `space.tabs.closeAlways` | bool | false |
| `space.tabs.sleepAfter` | 5, 15, 60, 0 (never) | 15 |

## 2. Design tokens (copy these exactly)

### Surfaces

`base` is the window frame colour. Its alpha comes from the material (see below). `float` is used by every floating piece: address pill, docks and menus.

| Style | base | page | float | text | text 2 | muted | faint |
|---|---|---|---|---|---|---|---|
| Paper | `rgb(244,245,247)` | `#FFFFFF` | `rgb(255,255,255)` | `#191B1F` | `#30343B` | `#6A707A` | `#A3A9B2` |
| Mist | `rgb(228,232,238)` | `#FAFBFC` | `rgb(250,251,252)` | `#171A20` | `#2C313A` | `#646B77` | `#9CA3AF` |
| Sand | `rgb(241,236,228)` | `#FFFDF9` | `rgb(255,253,249)` | `#221E19` | `#3A342C` | `#746B60` | `#ADA396` |
| Graphite | `rgb(30,30,32)` | `#262628` | `rgb(44,44,47)` | `#ECECEE` | `#D4D4D8` | `#A1A1A8` | `#6E6E75` |
| Slate | `rgb(26,29,35)` | `#21252C` | `rgb(41,46,55)` | `#E9ECF1` | `#CFD4DC` | `#9BA3AF` | `#677080` |
| Mocha | `rgb(33,30,28)` | `#2A2623` | `rgb(50,45,41)` | `#EFE9E3` | `#D8D0C8` | `#A89E94` | `#776D64` |
| True black | `rgb(0,0,0)` | `#0C0C0D` | `rgb(24,24,26)` | `#EDEDED` | `#D0D0D0` | `#9A9A9A` | `#606060` |

Lines, hover and fields:

- **Light:** line `rgba(20,25,35,.09)`, hover `rgba(20,25,35,.055)`, field `rgba(20,25,35,.05)`, active tab `#FFFFFF` with shadow `0 1px 2px rgba(20,25,35,.08), 0 0 0 1px rgba(20,25,35,.04)`.
- **Mist and Sand:** the same idea, tinted. See `LIGHT` in the mockup logic.
- **Dark:** line `rgba(255,255,255,.08)`, hover `rgba(255,255,255,.06)`, field `rgba(255,255,255,.06)`, active tab `rgba(255,255,255,.1)` with no shadow. Mocha uses `rgba(255,240,220,…)` in place of white.

### Accent (`h` = hue, or the current space's hue)

- Accent: light `hsl(h, 74%, 52%)` (36% lightness when h is 40–200, so greens stay readable); dark `hsl(h, 82%, 70%)`.
- Accent text: light `hsl(h, 72%, 44%)` (30% for h 40–200); dark `hsl(h, 90%, 76%)`.
- Accent soft background: `hsla(h, 80%, 58%, .12)` light, `.18` dark.
- Text on accent: `#FFFFFF` light, `#101114` dark.

### Tint and material

- Tint layer over the frame: `hsla(h, 70%, 60%, a)` in light, `hsla(h, 70%, 55%, a)` in dark, where `a = tint/100 × 0.13` in light and `× 0.09` in dark. Keep dark low so the greys stay neutral. This is the "Helium-style" look the user asked for.
- Frame background: `linear-gradient(tint, tint), rgba(base, A)`.

| Material | frame alpha A | float alpha | blur |
|---|---|---|---|
| Mica | .84 | .96 | Windows Mica backdrop |
| Acrylic | .64 | .82 | Acrylic backdrop (or `blur(30px) saturate(1.6)`) |
| Clear | .46 | .68 | lightest blur; edge `rgba(255,255,255,.7)` light, `.14` dark |
| Flat | 1 | 1 | none |

Floating surfaces get `backdrop-filter: blur(24px) saturate(1.5)` unless the material is Flat.

### Shape and type

- `--r` = radius (default 16px): the page card.
- `--rs` = round(r × .62): tab rows and buttons.
- `--rl` = round(r × 1.4): panels and menus.
- `--rp` = 999px when r ≥ 14, else round(r × .9): pills.
- Font: `'Segoe UI Variable Text', 'Segoe UI', Inter, system-ui`. Size 12.5 / 13.5 / 14.5px.
- Density: tab row height 30 / 34 / 38px, row gap 1 / 2 / 3px, side padding 8 / 10 / 12px.

### Shadows

- Floating, light: `0 14px 36px rgba(20,30,50,.16), 0 0 0 1px rgba(20,25,35,.07)`.
- Floating, dark: `0 16px 40px rgba(0,0,0,.5), 0 0 0 1px rgba(255,255,255,.08)`.
- Cards, light: `0 1px 3px rgba(20,25,35,.06), 0 0 0 1px rgba(20,25,35,.05)`.
- Cards, dark: `0 0 0 1px rgba(255,255,255,.05)`.

### Motion

```css
--ease: cubic-bezier(.22,1,.36,1);    /* everything */
--spring: cubic-bezier(.34,1.5,.64,1); /* small pops: active bar, switches, address pill width */
--space-d: 1;                          /* off 0, calm 1.4, normal 1, snappy .6 */
```

Write every duration as `calc(var(--space-d) * .4s)`. Add `@media (prefers-reduced-motion: reduce)` so it sets `--space-d: 0`. Typical durations:

- Sidebar width and slide: .5s.
- Panels: .45–.55s.
- Address pill width: .55s spring.
- Active-tab bar: .4s spring.
- Hover colours: .15–.3s.
- New pages fade up: .5s.

## 3. Component recipes

### Window frame and page card

- Let the Windows 11 backdrop show through the toolbox and sidebar. Check `widget.windows.mica` and how Firefox draws Mica today: search for `mica` in `widget/windows` and `browser/themes/windows`. Then make the frame backgrounds the translucent `frame` value from above.
- Make the page a rounded card. Give the tab panels box (`#tabbrowser-tabpanels`) padding equal to `--space-gap`. Give each `.browserStack`/`browser` `border-radius: var(--r)` and `overflow: clip`, with the card shadow. Remove the gap on the side that touches the sidebar so the sidebar and page sit flush, the way the mockup's `contentPad` does.
- Caption buttons stay native, so Snap Layouts on maximize keeps working. Test that early.

### Sidebar and tabs

- Use Firefox's own vertical tabs. Check `sidebar.revamp` and `sidebar.verticalTabs` and default them on in the branding prefs. Restyle the result; don't rebuild it.
- Tab row: height from density, radius `--rs`, text colour text 2. Hover uses the hover colour. The active tab uses the active colour plus a **3×14px accent bar** on its inner edge. Draw the bar with `::before`, `transform: scaleY(0→1)` and the spring curve.
- Close button: 22px, hidden until the row is hovered (fades and scales from .8) unless `space.tabs.closeAlways` is on.
- **Essentials:** pinned tabs, shown as a 3-column grid of icon tiles (2 columns when the width is under 236px, 1 when compact). Tile height is 42px with radius `--rs`. Firefox's vertical tabs already group pinned tabs, so restyle that container.
- **Folders:** Firefox tab groups (`browser.tabs.groups.enabled`). Restyle them: coloured dot, name, count and a chevron that rotates .3s. The tabs inside drop in with a short fade.
- **Icons only:** 64px wide. Labels fade out; they don't jump. Rows centre their icons and hide close buttons.
- **Auto-hide:** the sidebar becomes an overlay. Pointing at the window edge slides it in as a floating card with the floating shadow; it slides out when the pointer leaves.
- **Width:** drag handle plus the 200–320px slider. Both write `space.layout.sidebarWidth`.
- **Footer:** space switcher (30px square buttons, each with its space colour) and small buttons for downloads, history, theme and Customize.

### Spaces

- Each tab carries a space ID, saved with `SessionStore.setCustomTabValue(tab, "spaceId", …)`.
- Switching space hides other spaces' tabs with `gBrowser.hideTab`/`showTab`, selects that space's last active tab, and swaps the accent hue when per-space colour is on.
- Essentials (pinned tabs) show in every space.
- New tabs join the current space.
- Store the list of spaces (name, hue) in a pref as JSON.

### Address bar: four positions

`#nav-bar` / `#urlbar-container` is the piece that moves. Switch layouts with the `space-addr` attribute and as little DOM moving as possible. Move the node with JS only when CSS can't reach. Whatever you do, keep the urlbar results popup, keyboard focus (Ctrl L, F6) and the identity and permission icons working.

- **float** (default): a 38px pill, radius `--rp`, `float` background plus blur and floating shadow, centred 20px from the top of the page card. It is 300px wide when idle and grows to about 560px on hover or focus, with the spring curve. Back, forward and reload fade in only when it is wide. The toolbox gives up its height, so the page card reaches the top of the window, apart from the title strip with the caption buttons.
- **top:** a normal toolbar in the title strip.
- **sidebar:** sits at the top of the sidebar, full width.
- **bottom:** the **dock**. A compact pill (padding 5px, gap 4px, radius `--rp + 4px`) centred under the page in use, `gap + 12px` from the bottom, holding back, forward, reload, the address, a bookmark star and a tab count. **Never** a full-width strip. In split view it follows the focused pane, with its `left` animated .5s.

### Command bar (Ctrl K, or a click on the address bar)

- Build it on the urlbar instead of making a second search system. Open the urlbar in a centred "command" layout: 640px wide, 96px from the top, radius `--rl + 2px`, solid float background, `0 30px 80px rgba(0,0,0,.35)` shadow, and a dimmed scrim behind it.
- Results: open tabs (switch-to-tab), quick actions (check `browser.urlbar.quickactions.enabled` and add Space actions: split view, full-screen content, toggle theme, Customize, move tab to space) and web search.
- Ctrl K currently focuses web search, so rebind it.

### Quick access dock

- A floating vertical pill on the side opposite the sidebar: padding 6px, gap 2px, `float` background, floating shadow.
- Icons are 36px. On hover they grow (scale about 1.12, spring) and show a dark tooltip (`text` background, `page` text, radius 7px) beside them.
- Panels are 320px wide with radius `--rl` and slide out next to the dock (.45s).
- What each panel loads:
  - Bookmarks: `chrome://browser/content/places/bookmarksSidebar.xhtml`.
  - History: `historySidebar.xhtml`.
  - Downloads: `about:downloads`.
  - Notes: a text area saved to a file in the profile.
  - Media: built on the media control service.
  - Web apps: a `<browser>` element.

### Full-screen content (focus mode)

- Not F11. The window stays a window, but the frame chrome disappears and the page card fills it with 10px padding, still rounded.
- **Top edge:** a 44×5px handle at the top centre. Pointing at the top edge slides the address bar down as a floating pill with nav buttons, address, split and Customize (.45s, `translateY` from above).
- **Left edge:** tabs as an overlay sidebar.
- **Top-right corner:** Exit full-screen plus minimize, restore and close in a small floating pill.
- The first time, show a toast for 5s explaining all three.
- Reuse the hover and reveal logic in `browser/base/content/browser-fullScreenAndPointerLock.js` (`FullScreen`). Don't write a new pointer tracker.

### Split view

- Check whether this checkout already has Firefox split view: search `splitView` in `browser/components/tabbrowser`. If it does, restyle it. If not, build it: two browsers in the tab panel, an 8px draggable gutter (25–75%), and a 2px accent outline on the focused pane.
- Each pane is its own rounded card, with a `--space-gap` gap between them.

### Tab sleeping

- Build on Firefox's tab unloading (`TabUnloader`, `browser.tabs.unloadOnLowMemory`) plus a timer for `space.tabs.sleepAfter`.
- Sleeping tabs show at .72 opacity with a small moon badge. Clicking wakes them.

### Customize panel

- 372px wide, inset 8px from the right, top and bottom, radius `--rl`, solid float background, floating shadow. It slides in from the right (.55s).
- Three tabs (Look, Layout, Behaviour) with a sliding pill indicator under the active tab.
- Controls: preview cards for mode and style, colour swatches plus a hue slider, material cards, sliders that show their value, segmented buttons, and switches that move with the spring curve.
- Every control writes a `space.*` pref and nothing else. `SpaceTheme` does the rest, so changes show instantly.
- Make it a chrome document in a right-side panel. Reuse Firefox's sidebar box only if it doesn't fight with the tabs sidebar.
- Copy the copy (labels and order) from the mockup.

### Welcome page

- Vertically centred: large clock, greeting, search pill with a Ctrl L hint, Essentials tiles (52px, radius `r × .9`, lifting 3px on hover), then "Continue reading" and "Today" cards. Sections fade up in stages, about 60ms apart.
- The page uses the same tokens, so it follows light, dark and the accent colour.
- `browser/extensions/newtab` is large, so prefer a small Space page set as the new-tab URL over editing it. If that needs a new `about:` entry in C++, remember that C++ changes need a full build, not an artifact build.

## 4. How to check your work

- After each component, run `./mach build faster && ./mach run`. Compare a screenshot against the matching state of the mockup: same spacing, radius, colour and motion. The mockup's Customize panel can put it into every state.
- Check every component in **Paper light** and **Graphite dark** at least. Then spot-check Slate, Mocha, True black, Mist and Sand.
- Check with animation speed Off and with Windows "Animation effects" off. Nothing should slide or bounce.
- Check that YouTube, video playback, extensions (uBlock Origin), the urlbar popup, Snap Layouts and keyboard navigation still work.
- Work in the order given in `SPACE.md`, but do the token switchboard (section 1) before step 2, because everything else depends on it.
