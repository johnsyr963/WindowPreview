<div align="center">

<img src="assets/window-dusk.png" width="110" alt="Window">

# Window

**A cabin window whose shade drags the page from day into night.**

<img src="assets/shade.gif" width="100%" alt="Dragging the shade down: the window closes and the whole page goes from day to night, then back">

Pull the blind and the whole page follows it, scrubbed continuously as your
hand moves — over the real sun above **Boston**.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-short-dark.png"><img src="assets/divider-short-light.png" width="440" alt=""></picture>

<p>
<img src="https://img.shields.io/badge/React-18-201F1D?style=for-the-badge&logo=react&logoColor=EDE9E2&labelColor=201F1D" alt="React 18"><img src="https://img.shields.io/badge/TypeScript-5-201F1D?style=for-the-badge&logo=typescript&logoColor=EDE9E2&labelColor=201F1D" alt="TypeScript 5"><img src="https://img.shields.io/badge/Vite-6-201F1D?style=for-the-badge&logo=vite&logoColor=EDE9E2&labelColor=201F1D" alt="Vite 6"><img src="https://img.shields.io/badge/CSS-color--mix-201F1D?style=for-the-badge&labelColor=201F1D" alt="CSS color-mix">
</p>

**[Live page →](https://trippixn.com/window)**

</div>

<div align="center">

This repo is a preview: what Window does and how it's put together. The code is private.

**One page** · **one interaction** · **three detents** · zero animation libraries

</div>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-play-dark.png"><img src="assets/icon-play-light.png" width="22" align="top" alt=""></picture> &nbsp;See it in action

<div align="center">

|  |  |
|:-:|:-:|
| <img src="assets/detents.gif" width="380" alt="Arrow keys walking the shade through its stops at sunset"> | <img src="assets/sky.gif" width="380" alt="The view through the window across one day over Boston"> |
| **Three stops.** Arrow keys walk the shade open, ajar, closed and back. | **The real sky.** Boston's actual sun, from before dawn through to night. |

*Not a theme toggle: the sky follows where the real sun is, and the cabin follows where the shade sits.*

</div>

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-bolt-dark.png"><img src="assets/icon-bolt-light.png" width="22" align="top" alt=""></picture> &nbsp;How it works

Two numbers run the page, and keeping them apart is the whole idea.

```
  the blind ──►  the cabin   every surface, mixed in oklab, day → dusk → night
  (--shade)

  the sun ────►  the sky     Boston's real solar elevation, the view as it is there
  (--sun)
```

**The blind** darkens the cabin as you drag it, because covering a window
really does darken a room. **The sun** is Boston's real elevation, computed
from the moment alone, so the view is the same whoever is looking and from
wherever. A drawn blind never moves it — a lit cabin over a dark sky is just a
night flight.

They were one number once, so the only way to reach a night sky was to pull the
blind down over it — at 8pm the window showed noon. Splitting them fixed that
and deleted a whole class of contrast bug with it.

## <picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-bars-dark.png"><img src="assets/icon-bars-light.png" width="22" align="top" alt=""></picture> &nbsp;The mechanism

The shade is a real slider. It rests on three measured detents, gives a little
past its stops the way a blind has travel in its track, and a flick throws it
the way it was already going. A drag writes one CSS custom property straight to
the document, never through React state — at 120Hz that would be a re-render per
frame producing identical markup — and every colour on the page reads off it.

It is a `role="slider"`: arrows walk the detents, `Home` and `End` throw it end
to end, a click on the glass cycles it. With JavaScript off, the facts beneath
still render, and every resting state clears WCAG AA — measured on the rendered
page, not computed from tokens.

The day-to-night scrub is `color-mix()` on a registered custom property, so the
release snap animates on the compositor with no animation library on the page.
The sky is rendered to alpha images; the cabin window itself is drawn in CSS.
Beneath it, a flight plan — school and work as a route, from Latakia to Boston.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.png"><img src="assets/divider-light.png" width="100%" alt=""></picture>

<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-dark.png"><img alt="Trippixn" src="assets/mark-light.png" width="30"></picture>

Built by **[Trippixn](https://trippixn.com)** &nbsp;·&nbsp; [discord.gg/syria](https://discord.gg/syria)

<sub>Window is a personal site. This repository is a preview — the full source, its assets and its configuration are not published.</sub>

</div>
