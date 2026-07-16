# P.A.T.H.O.S.

**Profiling and Analysis of Target Human Open Source**

Interactive prototype of an end-to-end OSINT profiling pipeline: acquisition → NLP extraction → agent-based risk scoring → dashboard with PDF/CSV export.

## Run it

Open `index.html` in any modern browser. No server, no build step, no dependencies.

## What it does

- Simulates the 3-layer OSINT pipeline (L1 acquisition, L2 entity extraction, L3 risk scoring) on a fictitious target
- Displays a Social Engineering risk score, behavioural trait radar (Big Five, synthetic), and a suggested attack vector
- Exports the analysis as PDF (`jsPDF`) or CSV
- Keeps a session-local history of analysed profiles

## Notes

- **Demonstrative prototype.** All findings are synthetic and generated client-side. No real OSINT tool is invoked and no network request is made.
- **No real target should ever be used** with this build. Real profiling requires an authorised, controlled backend environment and ethical/legal clearance.

## Stack

Single self-contained HTML file. Vanilla JS + CSS. External libraries loaded from CDN: `jsPDF` + `jspdf-autotable` for report export.
