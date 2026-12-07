# PipeIt Weekend: my CI/CD pipeline

[![pipeit Weekend 2026 · Verified by SKILL.SCH](screenshots/pipeit_badge.png)](https://skill-sch.com/certificate/pipeit-efa9145a74e4)


[![pipeline](https://github.com/EmmanuelBanjo/pipeit-weekend/actions/workflows/pipeline.yml/badge.svg)](https://github.com/EmmanuelBanjo/pipeit-weekend/actions/workflows/pipeline.yml)

**Live site:** https://emmanuelbanjo.github.io/pipeit-weekend/
![live_page](screenshots/live_pipeline.png)

A CI/CD pipeline I built with **GitHub Actions** during *PipeIt Weekend* by SKILL.SCH. Every change I push is tested, a status web page is built by **my own custom GitHub Action**, and the result is published to **GitHub Pages** automatically. It also rebuilds itself every morning on a schedule.

---

## What it does

```
push to main / daily schedule / "Run workflow" button
        │
        ▼
      test   ──▶ bash tests/check.sh   (stops the pipeline if something is wrong)
        │
        ▼
      build  ──▶ my action: .github/actions/build-card   (makes site/index.html)
        │
        ▼
      deploy ──▶ GitHub Pages   (the live site above)
```

1. **Test**: `tests/check.sh` checks the repository.
2. **Build**: the custom `build-card` action writes `site/index.html`, a status card that shows who built it, the run number, the commit, the build time and what started the run.
3. **Deploy**: the generated `site/` folder is uploaded and published to GitHub Pages.

---

## Repository layout

```
.
├── .github/
│   ├── actions/
│   │   └── build-card/
│   │       └── action.yml      # Custom composite action: generates the status page
│   └── workflows/
│       ├── hello.yml           # First "hello world" workflow
│       ├── ci.yml              # Runs checks + the custom action on every push/PR
│       └── pipeline.yml        # Full test → build → deploy pipeline to GitHub Pages
├── tests/
│   └── check.sh                # Test script used by the workflows
└── README.md
```

---

## Workflows

| Workflow | File | Triggers | What it does |
|---|---|---|---|
| **hello** | `.github/workflows/hello.yml` | every push, manual | Prints a greeting and the current date. A first "is the robot working?" check. |
| **ci** | `.github/workflows/ci.yml` | every push, every pull request | Checks out the code, runs `tests/check.sh`, then runs the `build-card` action to make sure it works. |
| **pipeline** | `.github/workflows/pipeline.yml` | push to `main`, daily at 08:00 UTC, manual | Three chained jobs: `test` → `build` → `deploy`. Publishes the status card to GitHub Pages. |

### `pipeline` in detail

- **Permissions:** `contents: read`, `pages: write`, `id-token: write`, the minimum GitHub Pages deployment needs.
- **Concurrency:** group `pages` with `cancel-in-progress: true`, so a newer run replaces one still in progress.
- **Jobs:**
  - `test`: runs `bash tests/check.sh`.
  - `build` (needs `test`): runs the `build-card` action, then packages `site/` with `actions/upload-pages-artifact`.
  - `deploy` (needs `build`): publishes with `actions/deploy-pages` to the `github-pages` environment and shows the page URL on the run.

---

## Custom action: `build-card`

Location: `.github/actions/build-card/action.yml`. This is a **composite** action, so it runs plain shell steps and needs no Docker or JavaScript.

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `name` | yes | — | Your name, shown on the page |
| `message` | no | `Built automatically by my own GitHub Action` | A short message for visitors |

### Outputs

| Output | Value | Description |
|---|---|---|
| `page` | `site/index.html` | Where the page was written |

### What it generates

- `site/index.html`: a styled card that shows "✔ All checks passed", your name and message, the **run number**, the **short commit SHA**, the **build time (UTC)** and the **triggering event**.
- A short summary on the Actions run page (`$GITHUB_STEP_SUMMARY`).

### Usage

```yaml
- uses: actions/checkout@v7

- name: Build my status card
  uses: ./.github/actions/build-card
  with:
    name: Your Name
    message: Optional message for visitors
```

---

## Tests

`tests/check.sh` is meant to check that the **first line of `README.md` is a Markdown title** (it starts with `# `). It fails the build if not.

Run it locally from the repository root:

```bash
bash tests/check.sh
```

> Keep `# pipeit-weekend` (or any `# ` heading) as the first line of this README.

---

## Setting it up in your own fork

1. Fork or clone this repository.
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Change the `name` (and, if you like, the `message`) passed to `build-card` in `.github/workflows/ci.yml` and `.github/workflows/pipeline.yml`.
4. Push to `main`, or run **pipeline** by hand from the **Actions** tab (`workflow_dispatch`).
5. Your page will be at `https://<your-username>.github.io/<repo-name>/`.

---

## What I learned

- Workflows live in `.github/workflows` and run on triggers: `push`, `pull_request`, `schedule` and `workflow_dispatch`.
- `needs:` makes jobs run in order, so a failing test stops a broken site from going live.
- How to write and reuse my own action with inputs and outputs.
- How to read a red run's log and fix it.

---

## What I would add next

- [ ] Run the checks on pull requests only and protect the `main` branch
- [ ] Add a second test
- [ ] Publish my action so other repos can use it

---

## Built with

- [GitHub Actions](https://docs.github.com/actions): workflows and composite actions
- [GitHub Pages](https://pages.github.com/): hosting
- Bash: tests and page generation

---

## About

Built by **Emmanuel Banjo** during [PipeIt Weekend](https://skill-sch.com/pipeit) by SKILL.SCH.
