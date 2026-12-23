# md-review-server

[English](./README.md) | 简体中文

[![npm version](https://badgen.net/npm/v/md-review-server)](https://www.npmjs.com/package/md-review-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

在 Codex 内置浏览器里读 Markdown，选中原文写批注。告诉 Codex「评论完了」，它会逐条回复并生成新版。原稿保留，批注单独保存在本地 `.reviews/` 目录。

[![在 Codex 中评审 Code Agent 实现方案，标注重试和中断恢复逻辑](./assets/readme-showcase/zh/cover.png)](./assets/readme-showcase/zh/review.mp4?raw=true)

[观看 40 秒实录（MP4，中文字幕）](./assets/readme-showcase/zh/review.mp4) · [查看《Code Agent 实现方案》](./demo/code-agent.v1.md)

## 在 Codex 里评审一份技术方案

测试一直失败时，Agent 该重试几次？写入补丁后突然中断，恢复时怎样避免重复写入？下面用这份九章的方案试一次评审。

首次使用时，安装 [markdown-review-loop](./skills/markdown-review-loop/SKILL.md) 技能。

```sh
npx -y md-review-server@latest skill install
```

**打开原稿** · 在 Codex 里输入下面这句话，也可以把路径换成自己的 Markdown 文件。

```text
用 $markdown-review-loop 打开 demo/code-agent.v1.md
```

**圈选并批注** · 点击目录跳到对应章节，选中原文，点击 **Comment**，写下意见后点击 **Submit**。

| 章节          | 选中原文       | 写下批注                                    |
| ------------- | -------------- | ------------------------------------------- |
| 6. 测试与重试 | 继续尝试修复   | 同一错误最多重试 2 次，仍失败就停止并报告。 |
| 7. 中断恢复   | 重新执行上一步 | 先检查补丁是否已生效，避免重复写入。        |

**交给 Codex** · 右上角的批注数变为 **2** 后，回到左侧对话发送 `评论完了`。

![左侧已发送「评论完了」，右侧停在第 7 章，右上角显示两条批注](./assets/readme-showcase/comments.png)

**核对新版** · 打开 `code-agent.v2.md`，点击绿色标记查看原批注和回复。切换到 **Diff → Split**，对照修改前后的恢复逻辑。

![原稿要求重新执行上一步，新版先检查补丁是否已生效](./assets/readme-showcase/diff.png)

<details>
<summary>查看批注回复和历史版本</summary>

![点击绿色标记，查看 Codex 对重试次数的处理说明](./assets/readme-showcase/resolved.png)

展开文件栏，在 **Versions** 里切回原稿。要继续评审，可以在新版上批注，再告诉 Codex「评论完了」。

![Versions 中列出当前的 v2 和已处理两条批注的 v1](./assets/readme-showcase/versions.png)

</details>

## 只用浏览器

```sh
npx -y md-review-server@latest README.md
```

将 `README.md` 换成 `.` 可浏览当前目录和对比版本。服务默认监听 `127.0.0.1:3030`，并开启 Umami 匿名统计。加上 `--no-analytics` 可关闭统计。

## 参考

<details>
<summary>命令行参数与技能管理</summary>

```sh
npx -y md-review-server@latest demo --active-file demo/code-agent.v1.md
npx -y md-review-server@latest skill doctor
npx -y md-review-server@latest skill update
```

也可用 `npm install -g md-review-server` 全局安装。运行 `md-review-server [文件或目录]`，省略路径时打开当前目录。支持 `.md`、`.markdown` 和 `.mdx`，可预览本地图片、代码块和 Mermaid 图表。点击图表右上角的放大按钮后可缩放和平移。

使用 `--host 0.0.0.0` 会向网络开放未启用身份验证的服务。

```sh
-p, --port <port>           服务端口，默认 3030
    --host <host>           监听地址，默认 127.0.0.1
    --review-dir <dir>      review sidecar 目录，默认 .reviews
    --active-file <file>    目录模式下初始选中的文件
    --readonly              禁用评论写入 API
    --no-analytics          禁用匿名 Umami 访问统计
    --analytics-url <url>   覆盖 Umami script URL
    --analytics-id <id>     覆盖 Umami website ID
    --analytics-path <path> 覆盖脱敏后的统计路径，默认 /review
    --no-open               不自动打开浏览器
    skill <command>         安装、更新或检查内置 Codex skill
-h, --help                  显示帮助信息
-v, --version               显示版本号
```

</details>

<details>
<summary>评论存储与匿名统计</summary>

在 `demo` 目录启动服务后，`demo/.reviews/code-agent.v1.review.json` 保存该版本的选区、上下文、评论、回复和修订位置。状态包括 `open`、`resolved`、`partially_resolved`、`unresolved` 和 `ignored`。

可用 `--no-analytics` 或 `MD_REVIEW_ANALYTICS=0` 关闭统计。开启时，Umami 接收的页面路径默认为 `/review`，标题和主机名固定，来源页为空，包含屏幕尺寸和浏览器语言。文件名、本地路径、正文、选区、评论及内容摘要不会发送给 Umami。

开启统计后，首次评论会生成随机文档 ID，保存在 `demo/.reviews/code-agent.md.document.json` 中。同一文档的各版本共用这个 ID。仅预览不会创建此文件。以下事件只发送文档 ID 和相应的序号，发送失败时在本地排队重试。

- `document_initialized` 首次评审，仅发送文档 ID
- `document_opened` 有效访问，每 30 分钟至多一次，附 `open_seq`
- `document_revised` 发现新内容版本，附 `revision_seq` 和 `round_seq`
- `review_round_started` 当前内容版本首次收到评论，附 `revision_seq` 和 `round_seq`

</details>

<details>
<summary>HTTP API</summary>

| Method | Path                           | 用途                                   |
| ------ | ------------------------------ | -------------------------------------- |
| GET    | `/api/health`                  | 检查服务状态                           |
| GET    | `/api/session`                 | 获取模式、根目录、活动文件和只读状态   |
| GET    | `/api/files`                   | 获取目录模式中的 Markdown 文件列表     |
| GET    | `/api/markdown`                | 读取单文件模式中的 Markdown            |
| GET    | `/api/markdown/:path`          | 读取目录模式中的指定 Markdown          |
| GET    | `/api/watch`                   | 订阅文件变更事件                       |
| GET    | `/api/comments`                | 按文件、状态或目标文件读取评论         |
| POST   | `/api/comments`                | 创建评论                               |
| PATCH  | `/api/comments/:id`            | 更新评论、追加回复或回写处理结果       |
| PATCH  | `/api/comments`                | 批量回写评论状态、回复和新版本目标位置 |
| DELETE | `/api/comments/:id`            | 删除评论                               |
| POST   | `/api/document-analytics/sync` | 读取本地待发送的脱敏文档生命周期事件   |
| POST   | `/api/document-analytics/ack`  | 确认已成功发送的文档生命周期事件       |

</details>

<details>
<summary>本地开发与发版</summary>

```sh
pnpm install
pnpm dev
pnpm test
pnpm build
pnpm lint
```

### 发版

项目通过 GitHub Actions 中的 Release Please 管理发版。合入 `main` 的 Conventional Commit 会被收集到 release PR 中，该 PR 会更新 `package.json`、`.release-please-manifest.json` 和 `CHANGELOG.md`。合并 release PR 后，CI 会创建 GitHub Release 和版本 tag，并发布到 npm。

提交前缀决定版本号如何递增。

- `feat:` 在 `1.0.0` 之前进入 patch release，之后进入 minor release。
- `fix:` 进入 patch release。
- `feat!:`、`fix!:` 或带 `BREAKING CHANGE:` footer 的提交进入 major release。

如果需要发布 pre-1.0 阶段性版本，可在 commit body 中添加 `Release-As: 0.10.0` 显式指定版本。

手动推送 `v*.*.*` tag 仍会触发 npm 发布，但不会自动补写 CHANGELOG。常规发版使用 Release Please 生成的 release PR。

</details>

[技术方案](./docs/codex-review-workbench-tech-design.md) · [CHANGELOG](./CHANGELOG.md) · [MIT](./LICENSE)
