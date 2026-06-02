# Thermodynamics & Statistical Mechanics — Digitized Notes

Fully digitized handwritten lecture notes for CSIR NET / IIT JAM / CUET PG Physical Science, covering **40 lectures** across Kinetic Theory of Gases, Thermodynamics, and Statistical Mechanics.

---

## Structure

```
Digitized_Notes/
├── index.html        — Interactive lecture index (responsive grid, dark mode)
├── lectures.css      — Shared stylesheet for all lecture files
└── Lectures/
    ├── L01_*.html
    ├── L02_*.html
    ├── ...
    └── L40_*.html
```

Open `index.html` in any browser — no build step, no server required (local file access works).

---

## Coverage

### Part I — Kinetic Theory of Gases (L01–L02)
- KTG assumptions, pressure derivation, RMS/mean/most-probable speeds
- Maxwell-Boltzmann speed distribution, mean free path

### Part II — Thermodynamics (L03–L15)
- Zeroth, First, Second Laws; work, heat, internal energy
- Isothermal, adiabatic, polytropic, free-expansion processes
- Carnot engine, Clausius inequality, entropy calculations, T-S diagrams
- Thermodynamic potentials (U, H, F, G), Maxwell relations, Joule-Thomson effect
- Degrees of freedom, equipartition theorem, polyatomic molecules
- Worked PYQs (CSIR NET, IIT JAM, JEST)

### Part III — Statistical Mechanics (L16–L40)
- Boltzmann entropy S = k_B ln Ω, microcanonical ensemble, phase space
- Canonical ensemble and partition function; grand canonical ensemble, fugacity
- Classical ideal gas, quantum harmonic oscillator, two-level systems
- MB / BE / FD statistics; degeneracy regimes
- Bose-Einstein condensation (T_c, condensate fraction)
- Fermi gas: density of states, Fermi energy, electronic specific heat
- Ising model, random walk, binomial distribution
- Black-body radiation: Wien displacement law, Stefan-Boltzmann law, emissivity
- Phase transitions: Ehrenfest classification (1st and 2nd order), Clausius-Clapeyron, Ehrenfest equations
- Brownian motion: Einstein-Stokes relation D = k_BT / 6πηr
- Diffusion equation: derivation, Gaussian solution, Smoluchowski equation

---

## Features

- **MathJax 3** — all equations rendered from LaTeX source
- **Dark / light mode** — toggle persists via `localStorage`; initialises before first paint (no flash)
- **Responsive grid** — `auto-fill` columns stay ~230 px wide at any viewport; scales from 2 columns on phones to 7+ on wide monitors
- **Colour-coded blocks** per content type:

  | Class | Colour | Used for |
  |---|---|---|
  | `.result` | Blue | Key results and boxed answers |
  | `.derivation` | Slate | Step-by-step derivations |
  | `.problem` | Red | PYQ / exam problem statements |
  | `.solution` | Green | Solutions |
  | `.note` | Amber | Caveats, common mistakes |
  | `.key` | Gold | Summary tables, key formulas |
  | `.example` | Emerald | Worked examples |
  | `.pyq` | Indigo | Full PYQ blocks (problem + solution) |
  | `.chaos` | Purple | Advanced / supplementary topics |

- **Navigation** — every lecture has top and bottom nav with prev/next links and a theme toggle
- **Dynamic index** — `fetch HEAD` probes each file; missing lectures show "Coming soon" automatically

---

## How to use

1. Clone or download this directory.
2. Open `Digitized_Notes/index.html` in a browser (Chrome, Firefox, Safari, Edge).
3. Click any card to open that lecture.
4. Use the `←` / `→` nav links to move between lectures.
5. Toggle `🌙 / ☀` to switch dark / light mode.
