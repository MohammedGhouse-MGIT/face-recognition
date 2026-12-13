# Faceflow AI — Local Vision Studio

An interactive, local-first browser demo for real-time face detection and **opt-in** matching against a short-lived session roster. Face descriptors stay in page memory and are discarded when the tab closes or the roster is cleared.

> Use only with informed consent. This is an educational prototype, not an authentication or access-control system. Similarity matching can be wrong and performance varies with lighting, camera quality, and demographics.
>
> - <img
  src="https://github.com/MohammedGhouse-MGIT/face-recognition/blob/main/Faceflow%20AI%20%E2%80%94%20Local%20Vision%20Studio%20-%20Google%20Chrome%2012_12_2026%201_28_20%20PM.png?raw=true"
  alt="Faceflow AI Local Vision Studio preview"
  width="100%"
/>

## Features

- Live camera face detection and bounding boxes using face-api.js.
- Optional face descriptor enrollment and nearest-neighbor matching in the browser.
- Threshold control, frame rate and inference timing metrics.
- Eight-person session roster with per-person remove and clear-all controls.
- Sample mode for exploring the interface without a camera (UI preview only; it does not synthesize detections).
- No application backend, analytics, or image uploads. The model files load from jsDelivr on first use; after they load, inference is local.


## Requirements

- Node.js 20 or newer and npm.
- A modern browser with WebGL support.
- Camera permission for live mode. Browsers require a secure origin; `localhost` qualifies.
- Internet access once to install npm packages and fetch model files.

## Run locally

```bash
npm install
npm run start
```

Open the local URL printed by Vite (usually `http://127.0.0.1:5173`). Click **Start camera**, approve permission, and wait for the model status to say `MODELS READY`. For matching, ask a participant to agree, have just one face visible, enter their chosen name, and select **Enroll**. Clear the roster or close the tab to discard descriptors.

For a production/offline deployment, vendor the pinned model files into the app, serve only over HTTPS, review the library/license and threat model, and add product-specific consent and retention controls. Do not use this prototype for decisions about people.

## Architecture

```mermaid
flowchart LR
  A[Camera permission] --> B[HTML video element]
  B --> C[TinyFaceDetector]
  C --> D[Landmarks + descriptor]
  D --> E[Canvas overlays + metrics]
  D --> F{Opt-in session roster?}
  F -->|No| E
  F -->|Yes| G[FaceMatcher · local memory]
  G --> H[Name or Unknown]
  H --> E
  I[Clear roster / close tab] --> J[Discard descriptors]
```

See [docs/architecture.svg](docs/architecture.svg) for a rendered diagram.

## Example execution output

Illustrative output format only (values below are placeholders, not recorded results or a benchmark):

```text
LOCAL · LIVE       MODELS READY
Faces detected     1
Frame rate         18.4 FPS
Inference          54 MS
Session roster     1 / 8   Alex — ENROLLED
```

Expected terminal startup (Vite chooses a port if 5173 is busy; versions and startup time vary):

```text
> faceflow-ai-local-demo@1.0.0 start
> vite --host 127.0.0.1

  VITE v6.x.x  ready in 300 ms
  ➜  Local:   http://127.0.0.1:5173/
```

## Project layout

```text
faceflow-ai/
├── index.html             # app shell
├── README.html            # visual project guide
├── README.md              # quickstart and technical notes
├── package.json
├── src/main.js            # camera, inference, matching and controls
├── src/style.css          # responsive dark studio interface
└── docs/architecture.svg  # flow diagram
```

## Design notes

The app reads camera frames only after the user presses **Start camera**. Audio capture is disabled. Enrollment stores three face descriptors per participant in a JavaScript object in memory; no face image is written to disk or sent to a server. A matching result means the descriptor is near a roster sample under the selected distance threshold; it does not prove identity. Stop the camera to end capture; clear the roster to discard enrolled templates immediately.

## License

Demo source is provided under the MIT License; see [LICENSE](LICENSE). Third-party packages and model weights remain under their respective licenses.
