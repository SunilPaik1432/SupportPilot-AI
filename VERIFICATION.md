# SupportPilot AI v0.3 verification — 31 December 2026

## Verified
- **51/51** automated unit, regression and integration tests passed using Python 3.12, LangGraph, FAISS, SQLite and an actual isolated PostgreSQL 16.2 instance; no skipped tests in the final advanced run.
- **97.87% backend statement coverage** (689/704 measured statements; coverage CLI rounds to 98%). See docs/test-results.txt and docs/coverage.txt.
- React TypeScript checks and Vite production build succeeded; compiled bundle included.
- Playwright Chromium browser scenario passed against **SQLite v0.3 and PostgreSQL v0.2**: three independent customer/agent/admin sessions, customer submit, human review, approve, incoming follow-up invalidates approval, stale action rejected, reapprove, local reply, CSAT, resolve, analyze, 50-row CSV export, admin evaluation and policy, logout. No uncaught JS page errors. See docs/browser-*.txt and docs/screenshots.
- Actual native PostgreSQL integration test ran against a temporary isolated schema and verified API authentication, create, approve, send, resolve, rating and analytics. Temporary test DB not packaged.
- SQLite v0.1 migration, request concurrency, stale action, session revocation, rate limit, formula defense and first-response/resolution breach events covered.
- Advanced LangGraph+FAISS predictions and Python+sklearn predictions match exactly on the 50 supplied test inputs; v0.2 predictions.csv matches v0.1 byte-for-byte.
- Original train.csv, test.csv and scorer retain their supplied SHA-256. Predictions: 50/50 unique ordered IDs, exact required headers and valid labels/replies.
- Labelled development-data official score: 50/50 automated points. ML-only 5-fold model baseline: 37.7/50. Rules used inspection of all 150 labelled messages, so hybrid CV is **not an unbiased validation** and no hidden score has been claimed.
- Ollama mocked valid, malicious/unsupported response and timeout fallback; voice mocked successful transcript masking and local configuration failure. Actual live LLM and audio inference not tested.

- v0.3 now creates a unique random local demo password on fresh databases; tests confirm isolation, restart persistence and disabled-demo behavior. Passwords and databases are excluded from the archive.

## Not verified or not performed
- Hidden-test ground truth or human-judged reply/demo score.
- Docker Compose live build/run (Docker daemon unavailable here); Compose and GitHub Actions YAML syntax checked.
- Actual Ollama/Whisper model inference, production business integrations, public deployment or remote CI run.
- Final organizer submission; demo and remote CI status are tracked separately. Public repository: https://github.com/SunilPaik1432/SupportPilot-AI

## Reproduce
Install requirements-advanced.txt; build frontend with npm ci and npm run build. Set SUPPORTPILOT_PG_TEST_DSN to a dedicated PostgreSQL instance for full test coverage; test creates a temporary schema. Run unittest and browser script using a fresh demo server. See README.
