# ResumeAI — Interactive Resume Review Prototype

A browser-based UI prototype for exploring a resume review workflow. It illustrates how a candidate might upload a resume, inspect an ATS-style score and review improvement suggestions.

> **Status:** interactive frontend demo. Authentication, analysis, scores and history are simulated. No actual resume parsing, GPT calls, server, database or external ATS validation is implemented. Use sample files and fictitious credentials only.

## Engineering highlights

- Multi-screen interface with login, registration, dashboard, upload and analysis views.
- File selection and drag-and-drop interactions.
- Score breakdown, skill and keyword feedback, and simulated processing states.
- Responsive HTML, CSS and vanilla JavaScript in a self-contained file.

## Run locally

```bash
git clone https://github.com/rohitraj-tech/AI---Resume.git
cd AI---Resume
```

Open `resume-analyzer-demo.html` in a modern browser. A backend is not required.

## Architecture

```mermaid
flowchart LR
  A[Browser interface] --> B[File selection]
  B --> C[Simulated processing]
  C --> D[Static sample results]
  D --> E[Analysis dashboard]
```

## Validation

See [manual checks and release criteria](docs/QUALITY.md). No runtime performance or ATS accuracy claims have been established.

## Next steps

Implement secure authentication, server-side file parsing, real evaluation, retention controls and repeatable benchmarks before treating this as a production application.

## Browser previews

Desktop (1440 × 900) and mobile (390 × 844) screenshots were captured with Chromium in [this passing GitHub Actions run](https://github.com/rohitraj-tech/AI---Resume/actions/runs/48474666605). Download the `browser-previews` artifact from the run while it is retained (30 days). These are actual browser captures, not mockups. Screenshot generation is not a complete UI or accessibility test.

For newer captures, see [Browser preview workflow](https://github.com/rohitraj-tech/AI---Resume/actions/workflows/browser-preview.yml).
