# AGENTS.md — tokdiet

Claude Code のトークン使用量ログを分析し、改善計画を提案するスキル（Public リポジトリ）。

## Git / PR 運用ルール（Tier 1・ワークベンチ共通）

- `main` / `master` への直接 push・force push は禁止（`/opt/wb/githooks/pre-push` でブロックされる）。
- 変更は必ず作業ブランチを切り、コミット → push → Pull Request → CI・差分確認 → **Squash Merge** で取り込む（他者 Approve 不要、マージ後ブランチ自動削除）。
- `git push --no-verify` は禁止。明示的な指示なしに PR を `main` へマージしない。

## Public リポジトリ固有の注意

- リモート側でも GitHub Ruleset（`tier1-main-pr-only`）で `main` の直接 push・force push・削除を禁止している。
- Public リポジトリのため、個人情報・ローカル固有パス・実ログの生データ・認証情報をコミットしない。
