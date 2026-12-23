# md-review-server

English | [简体中文](./README-zh.md)

[![npm version](https://badgen.net/npm/v/md-review-server)](https://www.npmjs.com/package/md-review-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Review Markdown beside your Codex chat. Select passages, leave comments, then ask Codex to reply to each one and write a new draft. The original stays intact. Comments live in a local `.reviews/` directory.

[![Review a Code Agent design in Codex and comment on retries and recovery](./assets/readme-showcase/en/cover.png)](./assets/readme-showcase/en/review.mp4?raw=true)

[Watch the 40-second recording (MP4, English captions)](./assets/readme-showcase/en/review.mp4) · [Read the Code Agent design in Chinese](./demo/code-agent.v1.md)

## Review a technical design in Codex

How many times should an agent retry a failing test? If it stops after writing a patch, how can it avoid applying the same change twice? Try reviewing these two decisions in the nine-section sample design.

Install the [markdown-review-loop](./skills/markdown-review-loop/SKILL.md) skill once.

```sh
npx -y md-review-server@latest skill install
```

**Open the draft.** Enter this in Codex, substituting your own Markdown file if you prefer.

```text
Use $markdown-review-loop to open demo/code-agent.v1.md
```

**Leave comments.** Use the outline to jump to each section. Select the passage, click **Comment**, add your feedback and click **Submit**.

| Section                | Select in the sample | Suggested comment                                                 |
| ---------------------- | -------------------- | ----------------------------------------------------------------- |
| 6. Testing and retries | 继续尝试修复         | Retry the same error at most twice, then stop and report it.      |
| 7. Recovery            | 重新执行上一步       | Check whether the patch was already applied before writing again. |

**Hand off to Codex.** When the comment badge shows **2**, return to the chat and send `I’m done commenting.` The demo uses `评论完了`.

![The handoff message in Codex beside section 7 and the count of two comments](./assets/readme-showcase/comments.png)

**Check the revision.** Open `code-agent.v2.md` and click a green marker to read the comment and reply. Choose **Diff → Split** to compare the recovery logic side by side.

![The new draft checks for an existing patch before repeating a write](./assets/readme-showcase/diff.png)

<details>
<summary>See the reply and version history</summary>

![The green marker reveals how Codex addressed the retry limit](./assets/readme-showcase/resolved.png)

Open the file sidebar and use **Versions** to revisit the original. For another round, comment on the new draft and tell Codex when you’re done.

![Versions shows the current draft and the two completed comments on v1](./assets/readme-showcase/versions.png)

</details>

## Browser only

```sh
npx -y md-review-server@latest README.md
```

Replace `README.md` with `.` to browse the current directory and compare versions. The server listens on `127.0.0.1:3030` by default. Add `--no-analytics` to disable anonymous Umami analytics.

## Reference

<details>
<summary>CLI options and skill management</summary>

```sh
npx -y md-review-server@latest demo --active-file demo/code-agent.v1.md
npx -y md-review-server@latest skill doctor
npx -y md-review-server@latest skill update
```

For a global install, run `npm install -g md-review-server`, then `md-review-server [file or directory]`. Omit the path to open the current directory. Preview `.md`, `.markdown`, and `.mdx` files with local images, highlighted code, and Mermaid diagrams. Expand a diagram to zoom and pan.

Binding to `--host 0.0.0.0` exposes the server to the network without authentication.

```sh
-p, --port <port>           Server port (default: 3030)
    --host <host>           Bind host (default: 127.0.0.1)
    --review-dir <dir>      Review sidecar directory (default: .reviews)
    --active-file <file>    Initially selected file in directory mode
    --readonly              Disable comment write APIs
    --no-analytics          Disable anonymous Umami analytics
    --analytics-url <url>   Override the Umami script URL
    --analytics-id <id>     Override the Umami website ID
    --analytics-path <path> Override the sanitized analytics path (default: /review)
    --no-open               Do not open the browser automatically
    skill <command>         Install, update, or inspect the bundled Codex skill
-h, --help                  Show help
-v, --version               Show the version
```

</details>

<details>
<summary>Comment storage and anonymous analytics</summary>

When serving `demo`, the file `demo/.reviews/code-agent.v1.review.json` stores selections, surrounding text, comments, replies, and revision locations for that version. Statuses are `open`, `resolved`, `partially_resolved`, `unresolved`, and `ignored`.

Disable analytics with `--no-analytics` or `MD_REVIEW_ANALYTICS=0`. Umami page events use `/review` by default, a fixed title and hostname, and an empty referrer. They include screen size and browser language. Filenames, local paths, document text, selections, comments, and content digests never go to Umami.

With analytics enabled, the first comment creates `demo/.reviews/code-agent.md.document.json` with a random ID shared across versions. Preview alone creates no lifecycle file. These events send only the ID and the sequence numbers listed below. Failed events stay queued locally for retry.

- `document_initialized` — first review, ID only
- `document_opened` — at most once per 30 minutes, with `open_seq`
- `document_revised` — new content version, with `revision_seq` and `round_seq`
- `review_round_started` — first comment on a content version, with `revision_seq` and `round_seq`

</details>

<details>
<summary>HTTP API</summary>

| Method | Path                           | Purpose                                                 |
| ------ | ------------------------------ | ------------------------------------------------------- |
| GET    | `/api/health`                  | Check server health                                     |
| GET    | `/api/session`                 | Get mode, root, active file, and read-only state        |
| GET    | `/api/files`                   | List Markdown files in directory mode                   |
| GET    | `/api/markdown`                | Read Markdown in single-file mode                       |
| GET    | `/api/markdown/:path`          | Read a selected Markdown file in directory mode         |
| GET    | `/api/watch`                   | Subscribe to file-change events                         |
| GET    | `/api/comments`                | Read comments by file, status, or target file           |
| POST   | `/api/comments`                | Create a comment                                        |
| PATCH  | `/api/comments/:id`            | Update a comment, append a reply, or write back results |
| PATCH  | `/api/comments`                | Write back statuses, replies, and locations in bulk     |
| DELETE | `/api/comments/:id`            | Delete a comment                                        |
| POST   | `/api/document-analytics/sync` | Read pending sanitized lifecycle events                 |
| POST   | `/api/document-analytics/ack`  | Acknowledge successfully delivered lifecycle events     |

</details>

<details>
<summary>Development and releases</summary>

```sh
pnpm install
pnpm dev
pnpm test
pnpm build
pnpm lint
```

### Releases

The project uses Release Please through GitHub Actions. Conventional commits merged into `main` are collected into a release PR that updates `package.json`, `.release-please-manifest.json`, and `CHANGELOG.md`. Merging that PR creates the GitHub Release and version tag, then publishes the package to npm.

Commit prefixes determine the version bump.

- `feat:` creates a patch release before `1.0.0`, then a minor release
- `fix:` creates a patch release
- `feat!:` and `fix!:` or a `BREAKING CHANGE:` footer create a major release

For a planned pre-1.0 milestone, add `Release-As: 0.10.0` to the commit body to request that version explicitly.

Pushing a `v*.*.*` tag manually still triggers npm publishing, but it does not update the changelog. Use the Release Please PR for normal releases.

</details>

[Technical design (Chinese)](./docs/codex-review-workbench-tech-design.md) · [CHANGELOG](./CHANGELOG.md) · [MIT](./LICENSE)
