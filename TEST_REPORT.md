# Test report

- Preview 0.1: GitHub Pages returned HTTP 200. Chrome: created a synthetic Academic profile, chose Task 1, saved a sample draft, reloaded, and recovered the text.
- Preview 0.2: inline JavaScript parsed successfully before push. Local Chromium launcher is present but its browser binary is missing; live cloud Chrome is available for verification.
- Real microphone capture, mobile devices, and listening audio quality still need verification. No AI assessment is deployed.

- Simulated a delayed microphone permission request that resolved after navigation. The old input stream was stopped before creating a recording.
- After pushing d9f3687, Chrome reload and an independent HTTP fetch still showed Preview 0.1. The public URL works; publication of Preview 0.2 remains unconfirmed.
