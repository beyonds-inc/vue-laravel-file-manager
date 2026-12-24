# Repository Guidelines

**日本語の用語（資料 / ファイル、フォルダ / ディレクトリ 等）を書く前に [`docs/glossary.md`](docs/glossary.md)（ユビキタス言語辞書）を読むこと。** 正式表記・使ってはいけない別名・対応するコード上の識別子を定義している。辞書と実装が食い違っていたら実装が正で、辞書側を直す（§8）。

## ブランチと成果物の配置

- 作業の基点と PR の base は **`dev`**（文書だけの変更も同じ）。GitHub の既定ブランチは `master` なので、PR を作るときは `gh pr create --base dev` のように明示する。
- 変更は、`npm run build` の成果物を eportal-saas に配置して初めて画面に反映される。Vue の `<style>` の変更は CSS 側に出るため、**`index.xxx.js`（配置先の名前は `file-manager.js`）と `style.xxx.css`（同 `file-manager.css`）の両方**を配置する。手順（pdf.js の版を変えたときの追加ファイルを含む）は eportal-saas の `README.md`「資料一覧画面のフロントエンド更新手順」を参照。

## ADR（Architecture Decision Records）
- アーキテクチャ上の重要な意思決定を行った場合は `docs/adr/` 配下にADRとして記録すること。テンプレートは `docs/adr/templates/adr-template.md` を使用。
- 既存のADRに影響する変更を行う場合は、該当ADRのステータスを更新すること（deprecated / superseded）。
- コード変更時は `docs/adr/` 内のADRを参照し、関連する決定事項に準拠した実装を行うこと。

## マイルストーン（Issue / PR で必須）

- Issue と PR は**作成時に必ずマイルストーンを設定する**（未設定のまま作成しない）。beyondS 全リポジトリ共通ルール（2026-09）。
- 紐づけ先が未確定なら `マイルストーン未定` を設定し、確定後に付け替える。`マイルストーン未定` が無いリポジトリでは先に作成する（`gh api repos/{owner}/{repo}/milestones -f title='マイルストーン未定'`）。
- PR は関連 Issue と同じマイルストーンにする。
- `gh` の例: 作成時 `gh issue create -m "<マイルストーン名>"` / `gh pr create -m "<マイルストーン名>"`、後付け `gh issue edit <番号> -m "<マイルストーン名>"` / `gh pr edit <番号> -m "<マイルストーン名>"`。

<!-- ▼▼▼ beyonds-claude-guardrails: ここから AGENTS.md / CLAUDE.md に貼り付け ▼▼▼ -->

## ガードレール（全 AI エージェント共通の禁止事項）

以下は Claude Code / Devin / Codex / Copilot / Cursor すべてに適用する。`.claude/settings.json` の
`permissions.deny` と PreToolUse hook（`block-dangerous-bash.sh`）が一部を機械的に強制するが、
機械判定できない操作は本セクションで明文化する。

### 禁止（機械強制 + 明文）

- 機密値（環境変数 / トークン / API 鍵 / パスワード）を標準出力・ログ・コメント・PR・コミットメッセージに出力しない。
- `.env*`（テンプレ `.env.example(.*)` / `.env.sample(.*)` / `.env.dist` / `*.public.env` を除く）/ 証明書（`*.pem` `*.key` `*.p12` `*.pfx`）/ `auth.json` / `credentials.json` の変更・コミットをしない。
- `master` `dev` への直接 push、force push（`--force-with-lease` を除く）、`--no-verify` をしない。
- 破壊的 DB 操作（`DROP` / `TRUNCATE` / `WHERE` 無し `DELETE` / `ALTER ... DROP`）を人間の承認なしに実行しない。
- 本番環境への操作（`migrate --force` / デプロイ / `supervisorctl` / 本番 DB 接続での書込）を人間の承認なしに実行しない。

### 高リスク操作チェックリスト（本番・DB・破壊操作の前に必ず通す）

1. **宣言**: 何をするかを 1 文で明示する。
2. **影響範囲**: 対象（環境 / テーブル / ファイル）と巻き戻し可否を特定する。
3. **バックアップ**: DB ダンプ / git コミット等の復旧手段があるか確認する。
4. **検証**: staging / dev で先に試す。
5. **承認**: 人間の明示的な GO を得る。
6. **実行**: 上記が揃ってから実行し、結果を報告する。

<!-- ▲▲▲ beyonds-claude-guardrails: ここまで ▲▲▲ -->
