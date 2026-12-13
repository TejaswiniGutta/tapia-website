# TAPIA — Website

A static project website for **TAPIA (Trust-Aware Prompt Injection Architecture)**.

## What's included

- `index.html` — the full site (problem, architecture, live attack demo, results, case study, paper)
- `styles.css` — dark, self-contained visual system
- `app.js` — interactive trust simulation, rule/semantic message scanner, and chart rendering
- `assets/TAPIA_Paper.docx` — the source paper
- `favicon.svg` — site icon

## Run locally

No build step is required.

1. Open `index.html` directly in a browser, **or**
2. Serve the folder locally (recommended for consistent font/loading behavior):

   ```powershell
   cd tapia-website
   python -m http.server 8000
   ```

   Then open `http://localhost:8000`.

## License

Released under the [MIT License](LICENSE). © 2026 Tejaswini Gutta.

## Notes

- The "Live demo" and "Message lab" are **browser-side simulations** that follow TAPIA's published rules/thresholds (α 0.5, β 0.3, γ 0.2, λ 0.7, θ 0.6). They illustrate the decision logic; they are not the Python research harness.
- Measured results shown on the site come from the TAPIA paper (318 labelled prompts, 100 simulation trials).
