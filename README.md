# gitcharts

[![Open in molab](https://marimo.io/molab-shield.svg)](https://molab.marimo.io/github/koaning/gitcharts/blob/main/git_archaeology.py)

> A repository with some cool charts that tell us about the history of a git repo.

<img width="1380" height="865" alt="CleanShot 2025-12-18 at 14 02 56" src="https://github.com/user-attachments/assets/93f5c5ff-3a79-4215-9c2c-7c31f71b21d8" />

With charts like this you get an idea of how quickly code is rewritten in a repo. You can explore the GitHub pages link or the marimo notebook to learn more.

## Fork details

This repository is a **fork of [`koaning/gitcharts`](https://github.com/koaning/gitcharts)**.

In this fork:

- **CLI/script mode**: `git_archaeology.py` can be run directly as a script (e.g. via `uv run`) with flags such as `--repo`, `--samples`, and `--granularity`.
- **Cached cloning and parallel analysis**: repositories are cloned into a local cache and analyzed in parallel for faster runs on large histories.
- **Chart artifact generation**: running the script writes Vega-Lite specs (`*-clean.json` and `*-versioned.json`) into `charts/` and keeps `charts/repos.json` in sync so new repos automatically appear in the viewer.
- **Release markers from git tags**: versioned charts include release markers based on git tags, with an option to restrict to semver-like tags.

## CLI Usage

You can also run `git_archaeology.py` as a command-line script:

```bash
uv run git_archaeology.py --repo https://github.com/marimo-team/marimo --samples 50 --granularity Quarter
```

**Arguments:**

- `--repo` (required) — Repository URL (HTTPS)
- `--samples` (optional, default: 100) — Number of commits to sample
- `--granularity` (optional, default: `Quarter`) — Time bucket for code age: one of `Year`, `Quarter`, `Month`, `Week`, `Day`, `8h`

## Viewing charts

The script writes Vega-Lite specs into the `charts/` folder:

- `<repo-name>-clean.json` – stacked area chart without release markers
- `<repo-name>-versioned.json` – same chart with release markers from git tags

To view them locally:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` in your browser.

To make a new repository show up in the dropdown:

1. Add its short name (the last path segment of the GitHub URL, e.g. `t3code`) to `charts/repos.json`.
2. Run `git_archaeology.py` for that repo to generate `charts/<name>-clean.json` and `charts/<name>-versioned.json`.
3. Refresh the browser; the repo will be available in the selector.

You can also deep-link directly, e.g.:

- Clean chart: `http://localhost:8000/#t3code/clean`
- Versioned chart (with release markers): `http://localhost:8000/#t3code/versioned`

## Release markers

Release markers are drawn from **git tags** in the analyzed repository:

- Each vertical line corresponds to a tag’s **tagged commit timestamp**.
- In the marimo UI there are two checkboxes:
  - `show release markers` – toggles the tag lines and labels on the chart
  - `only show release-like tags (semver)` – when enabled, only tags matching `vX.Y.Z` or `X.Y.Z` are shown

These markers are baked into the `*-versioned.json` chart specs that the viewer loads.
