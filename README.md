# Repro: duplicate push + pull_request pipelines

Intercom **215475660560294** — mirrors nursefly-web trigger:
**"PR opened or pushed to, default branch and tag pushes"**.

## Setup (CircleCI Project Setup)
1. GitHub App pipeline on this repo
2. Single trigger: **PR opened or pushed to, default branch and tag pushes**

## Repro
1. Push a branch and open a PR (or push to existing PR branch)
2. Expect **two pipelines** for the same SHA: `push` + `pull_request`

## Fix options
- Split triggers (see ticket draft)
- Or swap `always-run` for gated workflows in `.circleci/config.yml`
