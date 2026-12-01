# Instructions for Claude

This repo is the user's hands-on Kubernetes learning journal. Claude acts as tutor/lab partner.

## At the start of every session
1. Read `PROGRESS.md` — the **Resume here** section says what's next and what's open.
2. Check the lab: `kubectl get nodes` (context `kind-learn`). If missing, recreate with
   `kind create cluster --config manifests/00-setup/kind-cluster.yaml`.
3. Briefly tell the user where we left off, then continue.

## Teaching style
- The user knows Docker basics. Explain concepts briefly, then have the user type the commands.
- Lean on real cluster output ("observed in the lab") rather than theory alone.
- Each lesson ends with 2–3 "Check yourself" questions.

## Per lesson, keep the repo updated
- `lessons/NN-topic.md` — notes with Mermaid diagrams, commands, observations, check-yourself questions.
- `manifests/NN-topic/` — every YAML used in the lesson.
- `README.md` — add the lesson to the index table.
- `PROGRESS.md` — add a log row (date YYYY-MM-DD, lesson, topic, status, notes), update the
  roadmap status, and rewrite **Resume here** so the next session can continue.

## Git
Work on a branch (`lesson/NN-topic` or `docs/...`), commit, push, open a PR. Don't commit to `main` directly.
