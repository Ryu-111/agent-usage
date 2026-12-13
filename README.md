# agent-usage

Claude Code と Codex の使用量を常駐 HUD とダッシュボードで可視化する macOS 向け Tauri v2 アプリです。

## What It Shows

- Claude Code / Codex それぞれの 5 時間ローリング窓と週次窓
- ローカル JSONL から推定した token 使用量と burn rate
- Claude Code OAuth usage API が使える環境では公式 utilization を優先表示
- 小型の常時最前面 HUD と、詳細確認用の dashboard window

## Data Sources

- Claude Code hook: Stop hook cacheが利用可能な場合に最優先で取得
- Claude Code OAuth: credentials file / macOS Keychain の OAuth tokenで `https://api.anthropic.com/api/oauth/usage` を取得
- Claude Code CLI: Claude CLIのPTY経由 `/usage` を公式使用率ソースとして取得
- Claude Code Web: sessionKey Cookieで `claude.ai` usage APIを取得（任意、Keychain保存）
- Claude Code local: `~/.claude/projects/**/*.jsonl` とClaude Desktop埋め込み `.claude/projects/**/*.jsonl`
- Codex local: `~/.codex/sessions/**/*.jsonl`

Claudeの公式ソースは `hook → OAuth → CLI → Web` の順でフォールバックし、ローカル推定は常にtoken数補完として併走します。

## Development

```sh
npm install
npm run tauri:dev
```

Rust 側の単体テスト:

```sh
cd src-tauri
cargo test
```

## macOS Build

```sh
npm run tauri:build
```

個人利用の ad-hoc 署名では、初回起動時に Finder で右クリックして「開く」が必要になる場合があります。HUD は通常のデスクトップアプリと同じように Dock / タスクバーへ最小化できる構成です。

## CI / Release

- `CI`（`.github/workflows/ci.yml`）: PR と `main` への push で、フロントエンドの型チェックとビルド、Rust の fmt / clippy / test（Linux・macOS）、gitleaks による機密スキャンを実行します。
- `macOS Package`（`.github/workflows/release.yml`）: PR と `main` への push のたびに、Apple Silicon / Intel 両対応（universal）の `.dmg` をビルドし、Actions の実行結果ページの Artifacts からダウンロードできるようにします。`v0.2.0` のようなタグを push するか、Actions 画面からこのワークフローを `tag` 入力付きで手動実行すると、同じ `.dmg` を添付した GitHub Release を公開します（タグが無ければ作成します）。Developer ID 署名はしていない ad-hoc 署名です。
  - ダウンロードした `.app` は初回起動時に macOS に止められます。Finder で右クリック →「開く」を選ぶか、`xattr -dr com.apple.quarantine /Applications/agent-usage.app` を実行してください。
- Dependabot が GitHub Actions・npm・Cargo の依存を毎週まとめて更新します。ただし Tauri 関連（Cargo の `tauri*`、npm の `@tauri-apps/*`）の minor / major 更新は対象外です（下記）。

### Upgrading Tauri

`tauri build` は Rust の `tauri` クレートと npm の `@tauri-apps/*` の major.minor が一致しないとビルドを拒否します（`Found version mismatched Tauri packages`）。Dependabot は npm と Cargo を別々の PR で更新するため両者を同時に揃えられず、`.github/dependabot.yml` でこれらの minor / major 更新を無視しています。Tauri の minor / major を上げるときは、1 つの PR で次をまとめて行ってください。

1. `package.json` の `@tauri-apps/api` と `@tauri-apps/cli`（あれば `@tauri-apps/plugin-*`）を同じ minor に上げて `npm install`。
2. `src-tauri/Cargo.toml` の `tauri`・`tauri-build`・`tauri-codegen`・`tauri-macros`・`tauri-runtime`・`tauri-runtime-wry`・`tauri-utils`（あれば `tauri-plugin-*`）を、選んだ `tauri` リリースが要求するバージョンに揃えて `cargo update -p tauri -p tauri-build ...`。各クレートの要求バージョンは `tauri` の依存定義（crates.io）で確認します。
3. `cargo fmt` / `cargo clippy` / `cargo test` と `npm run build` を通し、macOS Package ワークフローの `tauri build` が通ることを確認します。

## Current Scope

このリポジトリではコードとフィクスチャ駆動のテストまでを扱います。最終的な `.app` / `.dmg` 生成と透明 HUD の目視確認は macOS 実機で行ってください。
