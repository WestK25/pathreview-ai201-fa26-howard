# PathReview — versioned prompt regression testing

A focused contribution to CodePath's existing AI-powered portfolio review application, completed across AI201 Units 7–10: issue selection and reproduction, solution planning, implementation/PR, and reflection.

**[Upstream PR #116](https://github.com/codepath/pathreview-ai201-fa26-howard/pull/116)** · [Issue #12](https://github.com/codepath/pathreview-ai201-fa26-howard/issues/12) · [Contribution branch](https://github.com/WestK25/pathreview-ai201-fa26-howard/tree/test/12-versioned-prompt-snapshots) · [Changed test module](https://github.com/WestK25/pathreview-ai201-fa26-howard/blob/test/12-versioned-prompt-snapshots/tests/unit/test_prompt_templates.py) · [Plan](https://github.com/WestK25/pathreview-ai201-fa26-howard/blob/test/12-versioned-prompt-snapshots/PLAN.md)

### Problem and design

The original test computed an MD5 digest from the live prompt registry and asserted only the digest length. A meaning-changing edit to a released prompt still passed all 37 prompt tests.

The contribution replaces that assertion with fixed SHA-256 expectations per (name, version), comparing each raw template against an independent recorded digest. An inventory test detects unrecorded or removed versions. Intentional wording changes require a new version and snapshot; no production prompts were changed.

```mermaid
flowchart LR
    A[Versioned prompt registry] --> B[Raw get_template text]
    B --> C[Compute SHA-256]
    D[Recorded digest by name/version] --> E{Matches?}
    C --> E
    E -->|No| F[Named regression failure]
    E -->|Yes| G[Pass]
    A --> H[Check version inventory]
    D --> H
```

| Verification | Recorded result |
| --- | --- |
| Prompt test module | 42 passing tests |
| Unit suite | 380 passed, 53 expected failures inherited from upstream (375 passed on baseline) |
| CI | Five checks passed on the submitted PR: lint, typecheck, unit, integration job and frontend |
| Mutation checks | Rewording, whitespace change, missing snapshot for a new version and removing a recorded version detected |

The integration job collected no tests; frontend tests passed in CI rather than locally. These are recorded submission results, not a fresh run. The [upstream PR](https://github.com/codepath/pathreview-ai201-fa26-howard/pull/116) is the authoritative review and status record.

**Stack:** Python · pytest · hashlib · GitHub Actions · Git

**Development context:** AI-assisted contribution to an existing shared codebase. My work was scoped to the prompt test and planning/journal artifacts, not the full PathReview application. The [journal](https://github.com/WestK25/pathreview-ai201-fa26-howard/blob/test/12-versioned-prompt-snapshots/JOURNAL.md) records agent assistance, reproduction, decisions and verification. No upstream code or submitted PR branch was changed for this portfolio presentation.

---

*The upstream application README follows for architectural context. The contribution is on the linked branch, not this fork's default branch.*

# PathReview

**AI-powered portfolio review assistant** that helps early-career developers strengthen their professional portfolios.

PathReview analyzes GitHub profiles, resumes, and project repositories to generate structured, actionable feedback on portfolio completeness, project quality, skill gaps, and presentation improvements.

## Features

- **Profile Ingestion** — Upload a resume (PDF or Markdown), connect a GitHub profile, and link project repositories
- **RAG-Powered Feedback** — Retrieval-augmented generation produces specific, evidence-based feedback referencing your actual work
- **Multi-Tool Agent** — An AI agent orchestrates GitHub analysis, skill extraction, README scoring, and market comparison
- **Safety Guardrails** — Bias detection, content filtering, PII scrubbing, and prompt injection defense ensure feedback is constructive and safe
- **Web Dashboard** — View results, track improvement over time, and export shareable review summaries

## Quick Start

> **Windows users:** Use [Git Bash](https://git-scm.com/download/win) to run these commands, not PowerShell. See [docs/SETUP.md](docs/SETUP.md) for Windows-specific setup including installing `make`.

```bash
# Clone and enter the repo
git clone https://github.com/codepath/pathreview.git
cd pathreview

# Configure environment (add your OPENROUTER_API_KEY to .env)
cp .env.example .env

# Start backing services — must be running before make setup
docker compose up -d

# Run first-time setup (installs deps, runs migrations, seeds DB, installs frontend)
make setup

# Start the application
make run
```

Then open http://localhost:5173 in your browser.

For detailed setup instructions including platform-specific notes, see [docs/SETUP.md](docs/SETUP.md).

## Architecture

PathReview is structured as a multi-service Python + React application with five major subsystems:

| Subsystem | Directory | Description |
|---|---|---|
| API Layer | `api/` | FastAPI REST API with authentication, validation, and rate limiting |
| Ingestion Pipeline | `ingestion/` | Document parsing, chunking, and embedding generation |
| RAG System | `rag/` | Hybrid retrieval, LLM-based review generation, and quality evaluation |
| Agent System | `agent/` | Multi-tool orchestration with planning, state management, and error handling |
| Safety Layer | `safety/` | Content filtering, bias detection, PII scrubbing, and prompt defense |
| Frontend | `frontend/` | React + TypeScript dashboard with Vite |

For a detailed architecture overview, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Contributing

We welcome contributions! Please read [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) before submitting a pull request.

## Development

```bash
make help          # Show all available commands
make test-unit     # Run unit tests (~30 seconds)
make check         # Run linter + formatter + type checker
make run           # Start the dev servers
```

## License

MIT
