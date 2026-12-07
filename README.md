# pipeit-weekend

A small, hands-on CI/CD learning project built with **GitHub Actions**. Every push runs a test, builds a status web page with a custom-made action, and publishes that page to **GitHub Pages**.

Built as part of the *PipeIt Weekend* course from SKILL.SCH.

**Live page:** https://emmanuelbanjo.github.io/pipeit-weekend/

---

## What it does

```
push to main ──▶ test ──▶ build ──▶ deploy
                  │         │          │
          tests/check.sh    │     GitHub Pages
                            │
             build-card action → site/index.html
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

## Built with

- [GitHub Actions](https://docs.github.com/actions): workflows and composite actions
- [GitHub Pages](https://pages.github.com/): hosting
- Bash: tests and page generation
