<div align="center">

# Judge Loop

**A live arena for improving answers through model feedback.**

[Open the demo](https://judge-loop.netlify.app/)

</div>

One model drafts an answer, another scores it, and the loop continues until the score stops improving. Watch each round arrive live and inspect how the response changes.

## Modes

- **Self-refinement** — one model reviews and revises its own answer
- **Model council** — different models write, judge, and refine
- **Prompt tuning** — compare prompt variants through repeated evaluation

The project pairs a FastAPI backend with a React and TypeScript interface. Source is organized under `backend/` and `frontend/`.
