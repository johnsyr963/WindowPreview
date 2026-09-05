<div align="center">

# WINDOW

**A cabin window whose shade drags the page from day into night.**

Pull the blind and the whole page follows it, scrubbed continuously as your
hand moves, not flipped at the end of the gesture. Outside the glass the sky
runs on the real sun over Boston, so the view is whatever it is there right now.

<p>
<img src="https://img.shields.io/badge/React-18-C9A227?style=for-the-badge&logo=react&logoColor=C9A227&labelColor=141318" alt="React 18"><img src="https://img.shields.io/badge/TypeScript-5-C9A227?style=for-the-badge&logo=typescript&logoColor=C9A227&labelColor=141318" alt="TypeScript 5"><img src="https://img.shields.io/badge/CSS_color--mix-no_animation_lib-C9A227?style=for-the-badge&labelColor=141318" alt="CSS color-mix, no animation library">
</p>

**[Open it →](https://trippixn.com/window)**

</div>

---

<div align="center">

This is a preview of a personal single-page site. It shows what the piece does
and how it is put together — the full source, its assets and its configuration
stay private.

**One page · one interaction · zero animation libraries**

</div>

---

<div align="center">

|  |  |  |
|:-:|:-:|:-:|
| <img src="assets/window-day.png" width="270"> | <img src="assets/window-dusk.png" width="270"> | <img src="assets/window-night.png" width="270"> |
| **Midday** — the sun high over a deck of cloud | **Sunset** — the blind drawn to a sliver, the horizon compressed and orange | **Night** — a moon and stars, the cabin dark |

*The same window at three times over Boston. Nothing here is a theme toggle: the sky is a continuous function of where the real sun is, and the cabin a continuous function of where the blind sits.*

</div>

---

## Two clocks, kept apart

The page runs on two numbers, and keeping them separate is the whole idea.

- **The blind** drives the cabin. Dragging it darkens the page from day through
  a warm dusk to night, because covering a window really does darken a room.
  Every surface is mixed off it in `oklab`, and the type crosses from dark to
  light at one measured point so no resting position is ever illegible.
- **The sun** drives the sky. It is Boston's real solar elevation, computed
  from the moment alone, so the view is the same whoever is looking and from
  wherever. A drawn blind never moves it — a lit cabin over a dark sky is just
  a night flight.

They were one number once. The only way to reach a night sky was to pull the
blind down over it, so at 8pm the window showed noon and the moon was
unreachable by construction. Splitting them fixed that and deleted a whole
class of contrast bug with it.

## The mechanism

The shade is a real slider. It rests on three measured detents, gives a little
past its stops the way a blind has travel in its track, and a flick throws it
the way it was already going. A drag writes one CSS custom property straight to
the document, never through React state — at 120Hz that would be a re-render per
frame producing identical markup — and every colour on the page reads off it.

It is a `role="slider"`: arrows walk the detents, `Home` and `End` throw it end
to end, a click on the glass cycles it. With JavaScript off, the facts beneath
still render. Every resting state clears WCAG AA, measured on the rendered page
rather than computed from tokens.

Beneath the window is a flight plan — school and work as a route, one stop per
place, from Latakia to Boston.

## Built with

React and TypeScript, Vite, and plain CSS: the day-to-night scrub is
`color-mix()` driven by a registered custom property, so the release snap
animates on the compositor with no animation library on the page. The sky is
rendered to alpha images; the cabin window itself is drawn in CSS.

<div align="center">

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.png"><img alt="Trippixn" src="assets/mark-light.png" width="30"></picture>

Built by **[Trippixn](https://trippixn.com)** · [discord.gg/syria](https://discord.gg/syria)

</div>
