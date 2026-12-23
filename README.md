# pstack-antigravity

> 本家 [pstack](https://github.com/cursor/plugins/tree/main/pstack) (`0.15.51`, MIT, [Lauren Tan / poteto](https://x.com/poteto)) の非公式 Google Antigravity 移植版 [paul-0320/pstack-antigravity](https://github.com/paul-0320/pstack-antigravity) をフォークし、**Paseo ユーザー・Codex ユーザー向けの実運用カスタム**を追加したリポジトリです。

## 大元・フォーク元との関係

このリポジトリは 3 層の関係で成り立っています。

| 役割 | リポジトリ | 内容・同期の関係 |
| --- | --- | --- |
| **大元（オリジナル `pstack`）** | [cursor/plugins (`pstack/`)](https://github.com/cursor/plugins/tree/main/pstack) | Lauren Tan (poteto) 氏による本家 `pstack`（Cursor / Claude Code 向け、Antigravity 非対応）。このリポジトリの自動 Sync・手動 Sync はここを直接追跡します。 |
| **フォーク元（Antigravity 移植版）** | [paul-0320/pstack-antigravity](https://github.com/paul-0320/pstack-antigravity) | 本家 `pstack` を Google Antigravity (`agy`) 向けプラグインとして自動変換・検証できるようにした非公式ポート。自動 Sync の対象外のため、移植基盤側の改善が必要な場合は Git の `upstream` リモートから手動で取り込みます。 |
| **このリポジトリ（派生フォーク）** | [hiro-mi/pstack-antigravity](https://github.com/hiro-mi/pstack-antigravity) | `paul-0320/pstack-antigravity` をフォークし、`upstream/pstack/` は無改変のまま `overlay/` とビルド時のパッチで Paseo / Codex / 実運用向けカスタムを上乗せしています。 |

## このフォーク独自のカスタム（Paseo / Codex / 実運用向け）

フォーク元の Antigravity 移植機能に加えて、以下のカスタムを取り込んでいます。

- **Paseo ユーザー向け（Paseo MCP 子エージェントの優先起動・マルチプロバイダモデル配置）**
  - Paseo 管理下のセッションで Paseo MCP（`create_workspace` / `create_agent` など）が利用できる場合、Antigravity 内蔵の `swarm` / `invoke_subagent` より **Paseo MCP での子エージェント起動を優先**します。Paseo の画面から各ワーカーの進捗確認・介入・停止ができます。
  - `/setup-pstack` と `rules/pstack-models.md` は Paseo MCP のプロファイル・プロバイダ（`list_profiles` / `list_providers` / `list_models`：`codex`・`claude`・`antigravity` 等）を自動検出し、`<provider>/<model>[@<effort>]` 形式でロール別に配置できます。起動時は一致する Paseo プロファイルの `modeId` / `systemPrompt` / 検証済み `features` を引き継ぎます。
  - 任意の `disabled:` 行（例: `disabled: claude`）を書くと、各ロール行を書き換えずに、そのプロバイダや `<provider>/<model>` を全ロール・パネル・`auto`・フォールバックから一時的に外せます。`/setup-pstack` は敵対的レビュー（`interrogate reviewers`）と `arena` 系を別々に設定し、各ベンダーの標準の旗艦モデルを提案します（超高コストの例外モデルは明示選択時のみ）。`list_profiles` が使用量を返す環境では、残量の少ないプロバイダを知らせ、使い切ったプロバイダは明示指定がない限り起動しません。
  - 非 Paseo 環境や、`browser` / `image-generator` など Paseo 側に相当機能がない Antigravity 専用ヘルパーは、内蔵ツール・`swarm` slug へ自動でフォールバックします。
  - リモートホスト（`serverId`）指定時の権限承認制約（`list_pending_permissions` / `respond_to_permission` は呼び出し元デーモン限定）も明記し、事前のスコープ確認と適切な `modeId` 選択を促します。
- **Codex ユーザー向け（全自動レビューボット対応）**
  - 本家の PR 監視・トリアージ（`babysit` / `watch-pr`）は Cursor Bugbot 前提ですが、このフォークでは **Codex（`chatgpt-codex-connector` や `Codex Review` チェック）を含むすべての自動レビューボット**（Copilot、CodeRabbit、Gemini Code Assist、その他 `[bot]` / GraphQL `Bot` アカウント）を検出・対応対象に拡張しています。
  - PR を引き渡し可・マージ可と判断する前に、全自動レビューボットの未解決インラインコメント（`pulls/<pr>/comments` および GraphQL `reviewThreads`）を根拠付きで判定・返信し、未対応スレッド 0 件を確認します。
- **その他の実運用向けカスタム**
  - **モデル設定ファイルの安全な配置先**: Antigravity のファイル保護境界で読めない旧パスを避け、`/setup-pstack` の出力先を `~/.gemini/config/rules/pstack-models.md`（`trigger: always_on`）に修正しています。
  - **`/reflect` の反映先を 3 層に整理**: インストール済みプラグイン（`~/.gemini/config/plugins/pstack/`）の直接編集やスキル丸ごとコピーによる更新遮断を禁止し、①対象リポジトリのテスト・lint または `AGENTS.md` / `.agents/rules/`、②プラグインリポ/フォーク宛て PR 提案、③マシン・ユーザー固有の最小設定、の 3 層へ振り分けます。

## ベースとなる Antigravity 移植の特徴

- **Antigravity (`agy`) 単体で動作**: 外部 CLI ラッパーや端末固有パスに依存せず、並列ワーカーやマルチモデルレビューを Antigravity 標準機能（Paseo 環境では Paseo MCP 優先）で実行します。
- **`/swarm` コマンド衝突の回避**: 本家の `/swarm` を `/pstack-swarm` にリネームし、Antigravity 内蔵の `/swarm` と衝突しないようにしています。
- **更新しても消えないモデル設定**: `/setup-pstack` は利用可能な Paseo MCP プロバイダ／プロファイル（`list_profiles` / `list_providers` / `list_models`）や Antigravity アカウントのモデル（`swarm{action:"models", all:true}` / `agy models`）を検出し、プラグインフォルダ外の `~/.gemini/config/rules/pstack-models.md` へ書き出します。プラグインを再インストール・更新しても個人設定は保持されます。
- **再現可能なビルドと検証**: `upstream/pstack/` は本家のまま無改変で保持し、`overlay/`（8 ファイル）と `scripts/build-antigravity-pstack.mjs` から `pstack/` を決定論的に生成します。本家更新で未対応の Cursor ツール名やリンク切れが発生すると検証が失敗して検知できます。

## インストールとアップデート

初回インストールも最新版への更新も同じコマンドで実行できます（`~/.gemini/config/rules/pstack-models.md` のモデル設定は保持されます）。

```bash
agy plugin install https://github.com/hiro-mi/pstack-antigravity/tree/main/pstack
agy plugin list
```

インストール前にプラグイン構成を厳格検証する場合:

```bash
agy plugin validate https://github.com/hiro-mi/pstack-antigravity/tree/main/pstack --strict
```

### Git 管理で運用する場合（任意）

ローカルクローンへシンボリックリンクを張っておくと、`git pull` だけでインストール済みプラグインを更新できます。

```bash
git clone https://github.com/hiro-mi/pstack-antigravity.git ~/pstack-antigravity
mkdir -p ~/.gemini/config/plugins
rm -rf ~/.gemini/config/plugins/pstack
ln -s ~/pstack-antigravity/pstack ~/.gemini/config/plugins/pstack

# 更新するとき:
git -C ~/pstack-antigravity pull --ff-only
```

## クイックスタート

1. Antigravity 上で `/setup-pstack` を実行し、利用可能なモデルを検出して `~/.gemini/config/rules/pstack-models.md` を作成します。
2. 本格的な開発・調査・修正タスクを始めるときは `/poteto-mode` から開始します。
3. Cursor → Antigravity の詳細な対応表は [`pstack/docs/harness/antigravity.md`](./pstack/docs/harness/antigravity.md)、使い方のガイドは [`pstack/docs/guide/README.md`](./pstack/docs/guide/README.md) を参照してください。

## リポジトリ構成

```text
.
├── upstream/
│   ├── UPSTREAM.json                   # 本家 pstack のコミット・バージョン記録
│   └── pstack/                         # 無改変の本家 pstack（upstream ブランチで追跡）
├── overlay/                            # Antigravity・Paseo 向け最小オーバーレイ（8 ファイル）
├── scripts/
│   ├── build-antigravity-pstack.mjs    # pstack/ の決定論的ジェネレータ兼カスタムパッチ適用（CI で --check）
│   ├── lint-port.mjs                   # パッケージ lint（パス・漏洩・マニフェスト・カスタム回帰検査）
│   └── sync-upstream.sh                # 本家 cursor/plugins/pstack を upstream ブランチへ取り込むスクリプト
├── pstack/                             # 生成済みの Antigravity プラグイン本体
└── .github/workflows/
    ├── ci.yml                          # 生成差分チェック・lint・シェルスクリプト構文検査
    └── sync-upstream.yml               # 6 時間ごとに本家 pstack を確認 → 再ビルド → PR 作成（失敗時は Issue 作成）
```

## 本家 `pstack` の同期手順

### 自動同期（GitHub Actions）

[`.github/workflows/sync-upstream.yml`](./.github/workflows/sync-upstream.yml) は 6 時間ごと（UTC `03:23` / `09:23` / `15:23` / `21:23`）および手動の **Run workflow** で **本家 `cursor/plugins/pstack`** を確認します。

- 本家に更新があり、`build-antigravity-pstack.mjs` と `lint-port.mjs` が通れば、`upstream/pstack/`・`overlay/plugin.json`・`overlay/README.md`・`README.md`・`pstack/` を更新する PR を自動で作成します。
- 本家の変更で未対応の Cursor ツール名やパッチ不整合・リンク切れが起きた場合は、失敗ログ付きの Issue を自動で作成します。
- フォーク直後は GitHub の仕様により Actions の定期実行が無効になっている場合があるため、自動同期を使う場合はリポジトリの Actions タブから有効化してください。

### 手動同期（ローカルの `upstream` ベンダーブランチ）

```bash
./scripts/sync-upstream.sh
# 差分を確認して upstream ブランチにコミットし、main へマージ:
git add upstream && git commit -m "chore(upstream): sync cursor/plugins pstack <version>"
git checkout main && git merge upstream
# 必要に応じて overlay/plugin.json の version を <upstream>+agy.1 に更新して再ビルド・検証:
node scripts/build-antigravity-pstack.mjs
node scripts/lint-port.mjs --with-agy
```

## ローカル独自オーバーレイの追加ビルド

このフォークの上にさらに個人用オーバーレイを重ねたい場合は、`--extra-overlay` と `--out` を指定して直接 Antigravity のプラグインフォルダへビルドできます。

```bash
node scripts/build-antigravity-pstack.mjs \
  --extra-overlay ~/.gemini/config/my-pstack-overlay \
  --out ~/.gemini/config/plugins/pstack
agy plugin validate ~/.gemini/config/plugins/pstack --strict
```

## 謝辞とライセンス

- 大元の `pstack` は [MIT License](./LICENSE)（Copyright (c) 2026 Lauren Tan）で公開されています。
- フォーク元 [paul-0320/pstack-antigravity](https://github.com/paul-0320/pstack-antigravity) および本リポジトリの移植スクリプト・オーバーレイファイルも同じく [MIT License](./LICENSE) です。
- 本プロジェクトは独立した非公式フォークであり、Cursor・Lauren Tan・Google・Paseo とは公式な提携関係にありません。
