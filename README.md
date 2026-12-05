# OkkhorSathi (অক্ষরসাথী)

**Team LexiBrigade** · Aethermind 2026 National Innovation Challenge · Category: Education (EdTech)

Early dyslexia risk screening and structured learning support for families and teachers in
Bangladesh — in **Bangla and English, treated equally**.

Screening is free. Learning support is the paid tier that sustains the service.

> Screening reports possible risk indicators. It is **not** a diagnosis.

## Round 1 submission scope

This repository contains the **Round 1 static frontend prototype only**.

Per Rulebook Sections 3.2 and 5.3, before **December 11, 2026 at 12:00 PM** the repository may
contain only the static frontend mockup and documentation. There is no backend, database,
API integration, audio capture, or AI/ML code here.

## Pages

| File | Purpose |
| :--- | :--- |
| `index.html` | Landing page — product framing, five screening domains, five-step journey, free/paid split, SDG alignment |
| `screening.html` | Free early check — learner setup, bilingual sample activity, domains covered, sample indicator summary |
| `therapy.html` | Learning support — profile, adaptive vs. manual plan selection, a practice block, parent/teacher reporting |
| `styles.css` | Shared stylesheet |
| `.nojekyll` | Tells GitHub Pages to serve the files directly instead of running Jekyll |

Live site: <https://maybebullet.github.io/Aethermind-LexiBrigade/>

## Technical notes

- **Zero JavaScript.** All interaction is CSS-only: radio inputs drive the English/Bangla
  activity switch on the screening page and the adaptive/manual switch on the support page.
- No build step. No frameworks. Plain HTML and CSS, served as-is.
- Fonts: Atkinson Hyperlegible (English) and Noto Sans Bengali (Bangla), loaded from Google Fonts,
  with system fallbacks.
- Layout is responsive down to narrow phone widths.

## Preview locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8000
```

## AI and third-party tool disclosure

Per Rulebook Section 7.2:

- **AI coding assistance:** the HTML/CSS in this repository was drafted with the help of an
  AI coding assistant (OpenCode) and reviewed and edited by the team.
- **No AI-generated imagery or video** is used in this prototype.
- **Third-party assets:** Google Fonts (Atkinson Hyperlegible, Noto Sans Bengali). No other
  external libraries, APIs, or datasets are used.

## Round 3 (build phase)

From **December 11, 2026 (12:00 PM)** to **December 20, 2026 (11:59 PM)** the adaptive screening
and support logic will be built: speech and reading-signal analysis, the indicator model, and the
adaptive practice sequencer. Those decisions are out of scope for this prototype.

## Licence

MIT — see `LICENSE`.
