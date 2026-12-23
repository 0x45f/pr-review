# PR Review

A static Pingboard dashboard for tracking pull requests, checking CI, and running FlagOS AI reviews. Pin PRs from any GitHub repository, group them by priority, and use the detail pane to review checks, update branches, approve, label, or merge as your GitHub permissions allow.

[Open the dashboard](https://0x45f.github.io/pr-review/)

## Quick start

1. Open the dashboard or serve it locally using the instructions below.
2. Connect a GitHub personal access token.
3. In **Settings → Default repository**, enter the repository you use most often, for example `flagos-ai/FlagGems-vllm`. The initial default is `vllm-project/vllm`.
4. Use **+ Add PRs** to pin a PR by URL or `owner/repo#number`.

## What this fork adds

This repository builds on [Pingboard](https://github.com/mgoin/pingboard) and the [vLLM maintainer dashboard](https://github.com/shen-shanshan/vllm-maintainer-shepherd-dashboard). It adds a FlagOS review workflow that the static dashboard can dispatch through the GitHub API.

### Theme picker

Upstream only follows the operating system's light/dark setting. This fork puts a theme picker in the top-right corner (next to **Refresh**) with the themes of [GitHub's appearance settings](https://github.com/settings/appearance):

| Group | Themes |
| --- | --- |
| — | **Sync with system** (default, same as upstream) |
| Light | Light default · Light high contrast · Light Protanopia & Deuteranopia · Light Tritanopia |
| Dark | Dark default · **Dark dimmed (soft dark)** · Dark high contrast · Dark Protanopia & Deuteranopia · Dark Tritanopia |

- *Light default* and *Dark default* keep upstream's palette; the other themes take their colors from GitHub's matching themes. The colorblind themes move success to blue and failure to orange (or keep red for tritanopia), so CI states stay distinguishable.
- The choice is stored per browser under `pingboard.theme` in `localStorage` — not per GitHub login, so the sign-in page uses it too — and is synced across open tabs.
- A small inline script in `index.html` applies the theme before the first paint, so a reload never flashes the light theme.
- The saved board format is unchanged; boards from upstream load as they are.

### FlagOS AI review generation

#### 1. Configure GitHub Actions

In the repository running the workflow, open **Settings → Secrets and variables → Actions**.

| Name | Store as | Value |
| --- | --- | --- |
| `REVIEW_API_KEY` | Secret | Key for your model provider |
| `REVIEW_API_URL` | Variable | Full HTTPS Chat Completions endpoint ending in `/chat/completions` |
| `REVIEW_MODEL` | Variable | Model ID available to that key |
| `FLAGOS_READ_TOKEN` | Secret | Optional for public PRs. Required to read private source repositories |

The workflow sends the PR diff, description, selected comments and check results to the configured model provider. Reports are visible to readers of the report repository.

#### 2. Configure the dashboard

In **Settings → AI review workflow repository**, enter `0x45f/pr-review` or your own fork. The dashboard token needs permission to dispatch Actions and read repository contents. For a fine-grained token, those repository permissions are **Actions: write** and **Contents: read**.

Add one line per source repository under **Settings → AI review reports**. For example:

```text
FlagGems-vllm AI Review | 0x45f/pr-review | reports/flaggems-vllm/pr-{number}-review.md | flagos-ai/FlagGems-vllm
```

The directory uses the lowercase source repository name. If you use a fork to run the workflow, use the fork's repository name in the second column.

#### 3. Run and read a review

1. Open a FlagOS PR and click **Run AI Review** in the **AI Review** panel below **Latest comments**. The button is enabled for open PRs with a loaded head commit. You can also use **Actions → FlagOS AI Review → Run workflow** with the source `repo`, PR number (`pr`), and full `head_sha`.
2. Open **Workflow runs** to check progress. The [workflow](.github/workflows/ai-review.yml) runs [the review script](scripts/review.py) and commits the Markdown report to the default branch.
3. After the workflow succeeds, click **Refresh** to load the report. The first successful run creates the source repository's report directory.

A later successful run replaces the same file for that PR. Previous versions are available in Git history. A failed run leaves the existing report in place.

### AI review reports

The dashboard reads GitHub-hosted Markdown reports, including reports produced by external review skills. It checks report directories every 10 minutes while polling. **Refresh** checks immediately.

The panel shows the verdict (🔴 Block / ⚠️ Needs work / ✅ LGTM), when the review was written, the summary section, and whether **the PR has new commits since the review**. That comes from front matter at the top of the report (`pr`, `repo`, `head_sha`, `verdict`, `reviewed_at`). Reports without front matter still show, with the verdict read from their 结论 (Verdict) section and the reviewed commit marked unknown. PRs without a report say *No AI review yet*.

**View full report** (or `i`) opens the whole report in a large dialog. GitHub's `/markdown` API renders it, so tables, code and `#123` links look as they do on github.com. Mermaid diagrams are drawn by [mermaid](https://mermaid.js.org/), loaded from a CDN only when a report contains one; if it cannot load, the diagrams stay as source.

Sources are configurable in **Settings → AI review reports**, one per line:

```
Label | owner/repo | path/with/{number}/in/the/file-name.md | repo of the PRs it reviews
ViT CUDA graph review | shen-shanshan/vllm-dev-skills | skills/vllm-vit-cg-pr-review/outputs/pr-{number}-review.md | vllm-project/vllm
ROCm review | shen-shanshan/vllm-dev-skills | skills/vllm-rocm-pr-review/outputs/pr-{number}-review.md | vllm-project/vllm
```

**Order is priority.** When more than one source has a report for the same PR, the panel shows the first one (with its label) and `i` opens that one; by default a ViT CUDA graph review wins over a ROCm review. While a higher-priority source is still being listed the panel waits instead of briefly showing a lower-priority report. Boards whose saved sources are still the old ROCm-only default are upgraded to the new default list on load; customised lists are left alone.

The report repository must be readable by your token. A private repository works too, but then only people whose token can read it see the reports.

### Chinese documentation

- [`docs/guide_zh.md`](docs/guide_zh.md) — a guide in Chinese: what Pingboard is, how to use it, how it works (PR fetching, CI classification, related/unrelated failure detection, refresh and rate limits), deploying a fork to GitHub Pages, and where the board data lives.
- [`docs/blogs/ai-native-maintainer-workflow/`](docs/blogs/ai-native-maintainer-workflow/ai-native-maintainer-workflow.md) — a Chinese blog post on the AI-native maintainer workflow this fork supports: managing PRs on the board, generating reviews with the `vllm-rocm-pr-review` skill, and how the board reads those reports.
- [`docs/CHANGELOG_zh.md`](docs/CHANGELOG_zh.md) — every change made in this fork since upstream commit `8d08666`, with dates.

## The board

Each row is one pull request with a status and, where there is an obvious next step, a button for it.

| Status | Meaning | Button |
| --- | --- | --- |
| **CI not started** | no build on the latest commit | Run CI, or Update branch & run CI when the branch is behind |
| **CI running** | jobs in progress, with any failures so far | — |
| **N failures to look at** | failing jobs not seen failing anywhere else | — |
| **N failures, likely unrelated** | every failing job also fails on the base branch or on other pinned PRs | Retry failed jobs |
| **CI passed · needs review** | green, waiting on a review | — |
| **Ready to merge** | green and approved | Merge… |
| **Merge conflicts** | the author has to resolve them | — |

A blue dot marks a PR that changed since you last selected it. Drag rows to reorder them or move them between groups, and drag the divider to resize the list.

Selecting a row opens the detail pane: the status with a one-line explanation, the failing and running jobs (each links to its Buildkite job), branch freshness, reviews, labels, and the latest comments — which is where the CI bot answers `/ci` commands.

**+ Add PRs** lists open pull requests in your default repository (yours, review requested, reviewed, involved, `ready`, all recent) and narrows as you type. Click to pin; pasting PR numbers or URLs works too. Type `@name` to see one author's PRs. To keep an eye on particular people, **Follow** them from a PR (or list them in Settings): their names are highlighted everywhere and Add PRs gets a **Following** list.

## Related or unrelated failures

Pingboard does not read logs — Buildkite logs are not reachable from a static page. It sorts failing jobs using what GitHub already knows:

- **N/M on base** — the same job failed on N of the last M base-branch commits that ran CI.
- **also #123 #456** — the same job is failing on other PRs on your board.

A job with either kind of evidence is listed as "likely unrelated". Everything else is "to look at".

## Actions

Everything is done as you, with your token.

- **Comments** (`/ci run`, `/ci retry`, `/ci cancel`) and **branch updates** wait three seconds behind an Undo bar before they are sent.
- **Update branch & run CI** merges the base branch in, waits for the new commit, then posts `/ci run`.
- **Approve** and **Merge** ask for confirmation. **Labels** apply immediately.

Keyboard shortcuts exist for all of it; press `?` for the list.

## Token

Pingboard takes a **classic** personal access token with the `repo` scope (`public_repo` is enough for public repositories). It is sent only from your browser to `api.github.com`, and is kept in `sessionStorage` — or `localStorage` if you tick "Keep token after closing this tab". The board itself (pins, groups, preferences) lives in `localStorage` per GitHub login, so it belongs to one browser and one address. Settings has **Export to file** and **Import from file** to back it up or move it.

## Refresh and rate limits

Open PRs refresh every 60 seconds by default (configurable), background tabs five times slower, at one GraphQL request per PR. The base-branch baseline covers the last 30 commits and is re-read every 10 minutes. Remaining API quota is shown in the top bar, and polling pauses if it runs low.

## Other repositories

`owner/repo#123` or a URL pins a PR from anywhere. Repository-specific workflow — which checks count as CI, the comment commands, the quick labels — lives in `REPO_PROFILES` at the top of `app.js`. Repositories without a profile treat every check as CI and have no CI commands.

## Run locally

From the repository root, serve the dashboard:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy to GitHub Pages

1. Open **Settings → Pages** and choose **GitHub Actions** as the source.
2. Push to `master` or run **Actions → Deploy GitHub Pages → Run workflow**. If your fork uses a different default branch, change the push trigger in [the Pages workflow](.github/workflows/pages.yml) to match.
3. Open the URL shown in the deployment job. Pages packages `index.html`, `styles.css`, `app.js` and `.nojekyll`. The dashboard reads reports through the GitHub API.

A new site address starts with its own browser storage. To move pinned PRs and preferences, use **Export to file** on the old site and **Import from file** on the new site, then connect your token.

## Tests

```bash
./tests/run
```

Runs the checks every pull request has to pass. It needs [Bun](https://bun.sh) and installs everything else itself.
