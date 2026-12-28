# Mathlib PR graph

A single static HTML page that draws your open
[Mathlib](https://github.com/leanprover-community/mathlib4) pull requests as a dependency graph.
Each PR is a node colored by status, and an edge points from a PR to the PR that depends on it.

There is no backend and no build step. The page calls the GitHub GraphQL API directly from your
browser every time you load it, so you can host `index.html` anywhere that serves static files.

## ⚠️ Status and disclaimer

- **This is a vibe-coded experiment.** It was written with an AI assistant (Claude Code) with light
  human review. Use it at your own risk; it comes with no warranty (see [LICENSE](LICENSE)).
- **I'm not ready to review pull requests.** I'm not a JavaScript expert, so I can't judge JS
  changes properly. Please don't be offended if PRs sit unreviewed or get closed. Forking and
  changing things for yourself is encouraged. Bug reports are fine, but I can't promise to fix them.

## Usage

1. Put `index.html` on any static host (or open it locally from a web server; `file://` may work too).
2. Open the page. It asks for a GitHub token (GitHub's GraphQL API requires one even for public data).
   Create a **fine-grained token** with *Public repositories (read-only)* and **no** extra permissions
   (a classic token with no scopes also works). The page links to the right GitHub page.
3. Optionally enter a GitHub username; by default it uses the owner of the token. `?user=name` in the URL
   also works.

The token is stored only in your browser's `localStorage` and sent only to `api.github.com`.
Anyone who can run JavaScript on the page's origin (for example through a browser extension)
could read it, so use a short-lived, read-only token. "Change token" in the header forgets it.

## What it shows

- **Nodes** are your PRs in `leanprover-community/mathlib4`, colored by status, taken from Mathlib's
  labels (`ready-to-merge`, `merge-conflict`, `WIP`, `blocked-by-other-PR`, `awaiting-author`,
  `awaiting-zulip`, `delegated`, `awaiting-review`, `maintainer-merge`), plus draft, merged and closed state.
  A thick red border marks failing CI. A dashed border marks someone else's PR that one of yours depends on.
  The status rules are the `STATUSES` table at the top of the script; edit it if your labels differ.
- **Edges** come from `depends on: #1234` (also `- [ ] depends on #1234` or a full PR URL) in the PR body.
  Dependencies that are already merged or closed are not drawn, and transitive edges are hidden
  (if A→B→C, a direct A→C is dropped).
- **Layout:** each connected group of PRs is laid out separately with [dagre](https://github.com/dagrejs/dagre)
  and the groups are packed into rows.
- **Find:** the search box (also Ctrl+F) matches a PR number, title or author, highlights matches and
  jumps between them with Enter. The browser's own Ctrl+F can't see text drawn on the canvas.
- **One component:** right-click a node, or type a PR number into "Component of", to show only the PRs
  connected to it by dependencies (in either direction). Right-click again or press "Show all" to go back.
  The choice is kept in the URL as `?pr=1234`, so you can bookmark a project.
- Click a node to open the PR, and hover for details.

## Limitations

- Only dependencies written as `depends on …` are understood. GitHub's native "blocked by" relationships
  are not read.
- It follows dependencies one level beyond your own PRs, and loads at most 300 of your PRs.
- GitHub Projects are not supported: fine-grained tokens can't read user-owned projects, and the page
  deliberately avoids classic tokens.
- The page was only tried by its author, in a recent desktop browser. Expect rough edges.

## Dependencies

Loaded from CDNs at pinned versions: [Cytoscape.js](https://js.cytoscape.org/) (MIT) and
[dagre](https://github.com/dagrejs/dagre) (MIT).

## License

[0BSD](LICENSE): do whatever you like with it.
