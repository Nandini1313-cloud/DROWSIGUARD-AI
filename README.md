# DROWSIGUARD AI

**Drive Smarter. Stay Awake. Stay Safe.**

An AI-powered Driver Monitoring System that runs entirely in the browser. DROWSIGUARD AI uses Google's **MediaPipe FaceLandmarker** to track 478 real facial landmarks from your webcam, computes real Eye Aspect Ratio (EAR) and Mouth Aspect Ratio (MAR) values, extracts real head pose (pitch/yaw/roll), and raises an audio-visual-voice alert the moment sustained eye closure or head-down posture signals drowsiness.

No backend, no build step, no video ever leaves the device — everything runs client-side via WebAssembly.

## Features

- **Live AI Monitor** — real webcam feed with a live glowing face mesh, bounding box, FPS counter, and detection status
- **Real detection pipeline** — EAR, MAR, blink count, yawn count, and head pose all computed from actual landmark geometry, not simulated
- **Temporal drowsiness logic** — eyes closed ~2s *or* head down ~2s triggers a DROWSY state; recovery requires ~2s of normal posture
- **Multi-channel alerts** — fullscreen warning, repeating Web Audio alarm, spoken warning via SpeechSynthesis, and optional browser Notifications
- **Configurable settings** — EAR/MAR thresholds, trigger duration, alarm volume, voice alerts, notifications, fullscreen-on-start, camera selection
- **Live dashboard** — session duration, alert count, blink/yawn counts, and a real-time event log
- **Marketing site** — Home, Features, Technology, AI Architecture, Performance, About, Contact, Sign In/Sign Up pages, all in a dark glassmorphic automotive-HUD theme

## Tech

Plain HTML, CSS, and vanilla JavaScript (ES modules) — no framework, no build tooling required.

- [`@mediapipe/tasks-vision`](https://www.npmjs.com/package/@mediapipe/tasks-vision) (FaceLandmarker), loaded via jsDelivr CDN
- Web Audio API (alarm), SpeechSynthesis API (voice alerts), Notifications API, MediaDevices API (webcam)
- Google Fonts: Orbitron, Manrope, JetBrains Mono

## Running locally

This is a static site — no install step needed.

```bash
# from the project folder
python3 -m http.server 8080
# then open http://localhost:8080
```

Or just open `index.html` directly in Chrome or Edge. Camera access requires either `localhost` or HTTPS (browsers block webcam access on plain `http://` for non-localhost origins).

## Deploying to GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save — your site will be live at `https://<username>.github.io/<repo-name>/`.

## Notes

- The AI model (~a few MB) and WASM runtime load from jsDelivr and Google Cloud Storage at runtime. An internet connection is required on first load; some sandboxed/embedded preview environments may block these CDNs — opening the deployed site or the file directly in a normal browser resolves this.
- Sign In/Sign Up and the Contact form are front-end only in this version (no backend), included as UI scaffolding.

## License

MIT — see [LICENSE](LICENSE).
