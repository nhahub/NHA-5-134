# ActionSync Frontend Demo

This version runs the frontend independently from AWS and the backend. The original infrastructure and Lambda source files are preserved and were not modified.

## What is included

- Public ActionSync landing page
- Demo workspace dashboard with sample meetings and search
- Audio file picker and drag-and-drop upload UI
- Local simulated processing flow
- Meeting results with Summary, Transcript, Action Items, and Decisions tabs
- Settings page
- Responsive desktop and mobile layouts

## Run locally

From the repository root:

```bash
npm install
npm run dev --workspace @meeting-platform/frontend
```

Open the local URL printed by Vite (the default is usually `http://localhost:5173`).

To build only the frontend:

```bash
npm run build --workspace @meeting-platform/frontend
```

## Demo behavior

This is a frontend-only preview. Selecting an audio file validates its extension/type and size, then simulates processing in the browser. It does **not** upload audio, call AWS, or generate real transcription/AI results. Meeting demo entries are stored in the browser's local storage. Use **Reset demo data** on the dashboard to restore the sample list.

The original AWS infrastructure, Lambda functions, services, and API code remain in the repository and are not part of this frontend-only demo flow.
