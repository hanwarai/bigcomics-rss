# CLAUDE.md

ビッグコミックス（bigcomics.jp）の無料エピソードを Atom フィードとして配信する GitHub Pages。

**このリポジトリは配信先の Pages だけを持つ。** フィードを生成するコード・`feed.csv`・テンプレート・テスト・依存はすべて [hanwarai/rss](https://github.com/hanwarai/rss) の `sites/bigcomics/` にある。

出力 URL: `https://hanwarai.github.io/bigcomics-rss/{seriesId}.xml`

## 他サイトと違う点

**`feeds/` を git で追跡する。** 他の配信先リポジトリは `feeds/` を無視して Actions 上で生成するが、ここはコミット済みの `feeds/` をそのまま Pages に出す。`.gitignore` から `feeds/*.xml` と `feeds/index.html` を外してあるので、戻さないこと。

**Actions は取得しない。** bigcomics.jp の CloudFront が GitHub Actions の IP（および他のデータセンター IP）を 403 で弾くため、Actions から取得しても空のフィードしか作れない。取得はユーザーの Mac 上の Claude ルーティンが `hanwarai/rss` の `tools/publish_bigcomics.py` で行い、生成物を本リポジトリの `feeds/` にコミットして push する。

プロキシや IP を変えて WAF をすり抜ける手は取らない。

## ワークフロー

**`gh-pages.yaml`** — 配信のみ。`feeds/**` を含む main への push、1 日 1 回の schedule（push イベントが起きなかったときの保険）、`workflow_dispatch` で起動する。checkout → `upload-pages-artifact`（path: `feeds`）→ `deploy-pages` だけ。uv も Python も取得も無い。

**`ci.yaml`** — PR ゲート。actionlint と、二重波括弧が一重に潰れた式を弾く guard だけを回す。**ジョブ名 `check` を変えると branch protection の必須チェックが報告されず、PR が永久に pending になる**。

**`dependabot-auto-merge.yaml`** — non-major の Dependabot PR に auto-merge を有効化する。`certifi` / `tzdata` は日付バージョニングで年をまたぐ更新が major に分類されるため例外。

## Gotchas

- **`dependabot-auto-merge.yaml` を `pull_request_target` に戻さない。** GitHub が public リポジトリでの `pull_request_target` を既定で禁止する event policy を入れ、2026-12-02 から強制している。戻すと `startup_failure` になり 1 ステップも走らない
- **`GITHUB_TOKEN` 名義の push ではこのワークフローは起動しない**。`github-actions[bot]` が起こしたイベントは新しい run を作らないという GitHub の仕様。ルーティンはユーザーの GitHub 認証で push するので起動する見込みだが、未確認なので schedule を保険に置いてある
- **`GITHUB_TOKEN` はワークフローファイルを変更する PR に auto-merge を有効化できない**（`workflows` permission が無いため）。`.github/workflows/` を触る Dependabot PR は手でマージする
- **`uses:` の行は各ワークフローファイルに重複させたまま**にする。dependabot の github-actions エコシステムは `.github/workflows/` とルートの `action.yml` しか走査しないため、composite action へ切り出すとバージョン追跡から外れる（dependabot-core#9788）
