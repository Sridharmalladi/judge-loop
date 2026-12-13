# Judge Loop

An interactive demo for improving an answer with model feedback. Try a prompt, compare revisions, and see what changed between rounds. [Open the demo](https://judge-loop.netlify.app/).

## Modes

- **Self-refinement** — one model reviews and revises its own answer
- **Model council** — different models write, judge, and refine
- **Prompt tuning** — compare prompt variants through repeated evaluation

The project pairs a FastAPI backend with a React and TypeScript interface. Source is organized under `backend/` and `frontend/`.
