# Design system

A night flight. Navy sky, runway amber, cockpit instruments. The site is a "flight deck": seven
panels on one route, moved through by tabs, arrow keys, swipes or the route bar along the bottom.

## Principles
1. **One memorable thing per screen.** The hero instrument (HUD + aircraft) and the route bar carry
   the personality. Everything else stays quiet: no gradient rims, glows or shimmer on cards and buttons.
2. **Aviation vocabulary, used honestly.** Capitals and monospace only where aviation really uses
   them: waypoints on the route bar, cockpit switches, the boarding pass, the black box. Everywhere
   else labels are sentence case in the body face.
3. **Every number is real** and comes from Rohit's repos or public BTS data.
4. **Motion answers the visitor.** One arrival per panel, plus press and hover feedback. Nothing
   pulses for attention. Reduced motion turns all of it off.

## Colour (dark is default; light mode mirrors every token)
| Token | Dark | Use |
|---|---|---|
| `--bg` | `#0B1220` night | page |
| `--bg-2` | `#101A2E` cabin | inputs |
| `--ink` / `--ink-soft` / `--ink-dim` | `#EDF1F7` / `#B4C0D4` / `#8A99B3` | text, 3 levels |
| `--amber` | `#F2B33D` runway | primary action, selected state, progress |
| `--blue` | `#7FB2FF` taxi light | links, "observed" data |
| `--line` / `--line-strong` | slate at 22% / 42% | hairlines, control borders |

Amber is for **actions and current state only**, never decoration.

## Type
- **Archivo** (variable, width axis) for everything readable.
  - Headings use the wide cut, like aircraft livery lettering: h1 700 at `font-stretch: 118%`,
    h2 650 at 115%, h3 600 at 106%. Tight negative tracking at large sizes.
  - Body text 15.5/1.55 at normal width. Lines held under ~80 characters (`max-width: 56–82ch`).
- **IBM Plex Mono** only for instrument readouts: dates in lists, chart axes, HUD numbers,
  coordinates, route bar.
- Figures that line up or count use `tabular-nums`.

## Shape and depth
- Radius scale: cards `--r` 14px, controls inside cards `--r-in` 9px (concentric), chips and
  toggles fully round.
- Cards: one hairline `--line` border, translucent fill over the sky, one layered shadow `--lift`
  (a 1px contact shadow plus a soft ambient one). The current role is marked by a 2px amber top
  edge, not a glow.
- Spacing follows a 4px grid. Card padding 20/22px, 16px on phones.

## Motion
| What | Duration | Easing |
|---|---|---|
| Hover / colour change | 150ms | `--ease-out` `cubic-bezier(.23,1,.32,1)` |
| Press (`:active` scale .97) | 120ms | `--ease-out` |
| Tab indicator slide | 320ms | `--ease-out` |
| Panel arrival (32px slide + fade) | 320–360ms | `--ease-out` |
| Panel contents stagger | 400ms, 40ms steps | `--ease-out` |
| Hero aircraft fly-in | 1.4s once | `--ease-out` |
| Phone card reveal on scroll | scroll-linked (`animation-timeline: view()`) | linear |

- Hover styles are gated to `(hover: hover)` so taps don't leave sticky highlights.
- `prefers-reduced-motion: reduce` removes every animation and transition (CSS), and the scripts
  draw the sky, counters and dashboards in their final state.
- The Skills rocket launch is desktop-only. On narrow screens it would cover the cards.

## Components
- **Buttons:** `.btn` outline, `.btn--solid` / `.cta` amber. 14.5px semibold, 11×18px padding.
- **Tabs:** text only, with a sliding amber-outlined indicator. The panel order is shown by the route
  bar, not by numbers.
- **Picks:** list buttons for Experience, Projects and Off Duty. Selected = amber tint plus a 3px
  amber left edge. Horizontal scroller on phones.
- **Segmented control (`.seg`):** dashboard toggles. Selected segment filled amber.
- **Chips:** skills, each opening a "proof" popover that links to where it was used.

## Breakpoints
- `≥960px` and `≥600px` tall: one-screen deck, panels scroll inside.
- `<960px`: the page scrolls normally, tabs scroll sideways, split panels stack.
- `<520px`: single-column grids. `<400px`: AI-tool chips stack brand over product.

## Files
`index.html` content, `site.css` all styles (tokens at the top), `deck.js` navigation, theme and
counters, `sky.js` animated sky, `projects.js` dashboards, `offduty.js` Off Duty panel.
