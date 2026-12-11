---
description: python-zotero-paper-tools に適用する開発憲章の原則と作業規約（着手前の確認、設計原則、コーディング、Git、Document Sync、dev-charter の編集禁止、デバッグ、タスク別手順、レビュー観点）
read_when: コードやドキュメントを変更する前、レビューするとき、憲章の適用範囲を確認したいとき
---

# AI Project Rules

`AI_CONTEXT.md` から分離した、このプロジェクトに適用する憲章の原則と作業規約。
プロジェクト固有の禁止事項・運用は `AI_CONTEXT.md` に残す。

## Pre-Coding Checklist

不明・未定の項目があれば**作業前に 1 回でまとめて**質問する。推測で進めない。

**確認必須:** ゴール（完了条件）／言語・FW・バージョン制約／新規 or 既存コード修正／
テストの要否／影響範囲

**確認不要（既存コードに合わせて進める）:** コードスタイル／ファイル配置／軽微な実装詳細

## Development Philosophy（`docs/dev-charter/topics/SOFTWARE_DESIGN_PRINCIPLES.md`）

- まず小さなツールを構築する（段階的に拡張する）
- ローカルファーストを優先する（外部サービス依存を避ける）
- 最小限の依存関係（新規依存の追加前に既存の依存で解決できないか検討する）

## Code Design Principles（`docs/dev-charter/PRINCIPLES.md`）

- 変更範囲は必要最小限（Over-engineering しない）
- YAGNI: 今必要ない機能は実装しない
- DRY の判断: 2 回の重複では抽象化しない、3 回目で検討
- TODO/FIXME を残さない: 実装するか、Issue として記録する
- 既存コードのパターンに従う

## Coding Rules

- 可読性優先。関数は 50 行以内、単一責務
- コメントは「なぜそうするか」のみ
- 型注釈は mypy strict を通す

## Git Workflow

- Conventional Commits 形式（`feat` / `fix` / `refactor` / `docs` / `chore`）
- WIP 禁止: 動作しないコードはコミットしない
- 詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照

## Work Stance

- スコープ厳守: 会話の主題・タスク・ゴールを AI が勝手に変更しない
- 重要な情報不足や曖昧さは質問する。軽微な不足は合理的な仮定で補い、仮定を明示する
- 大きな変更前に方針を説明してから着手する

## Document Sync Rule

仕様・ルール・構成に変更が生じたとき、変更と同じ作業内で関連ドキュメントを更新する。
対象は `docs/` 内のファイルに限らず、`AI_CONTEXT.md`・`README.md` 等のルートファイルも含む。

## dev-charter Modification Rules

`docs/dev-charter/` 配下のファイルを**直接編集しない**。

- 変更が必要な場合は dev-charter リポジトリ本体に Issue を立て、`git subtree pull` で取り込む
- `make update-charter` で最新化できる（`full` ブランチを自動判定する）
- このプロジェクト固有のルールは、`AI_CONTEXT.md` または専用ファイルに記載する

## Charter Lookup

憲章参照: `docs/dev-charter/CHARTER_INDEX.md` でトピックを特定してから該当ファイルのみ読む。
全ファイルを検索せず、特定した 1〜2 件のみ読み、参照後にユーザーへ提案・確認を行う。

## Error & Debug Handling

- エラー発生時は **原因分析 → 修正方針説明 → 実装** の順で進める
- エラーログ・スタックトレースは全文確認してから対応する（推測で修正しない）
- デバッグ用の `print` 文は残さない

## Task Workflows

**バグ修正:** 再現確認 → 原因特定 → 最小修正 → テスト追加

**機能実装:** `docs/specification.md` で仕様確認 → `docs/architecture.md` で構造確認 →
最小変更で実装 → テスト追加

**テスト作成:** 仕様を確認 → 正常系・異常系・境界値を洗い出す → fixture は
`tests/conftest.py` に定義 → テスト名は `test_<対象>_<条件>_<期待結果>`

## Review Checklist

- 仕様準拠
- テスト存在
- 可読性
- 依存関係問題なし
