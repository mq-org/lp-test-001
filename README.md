# lp-test-001

mq-org における **PUBLIC リポジトリ + GitHub Pages** 運用の PoC（動作確認用）。

## このリポジトリは PUBLIC 運用です

- **L1 ルール準拠**: `.claude/rules/github-visibility.md`「公開LPカテゴリ例外」
- 機密情報（APIキー・個人情報・社内連絡先・売上データ等）は**絶対に入れない**
- 開発履歴・コミットメッセージ・PR本文も同様

## 用途

- mq-org 配下で PUBLIC + GitHub Pages 運用の検証
- チームメンバー全員が編集→push→自動公開 のフロー確認

## 公開URL

GitHub Pages 有効化後: `https://mq-org.github.io/lp-test-001/`

## 編集方法

mq-org のメンバーは GitHub Web UI から直接編集 → commit → 自動デプロイ。

```bash
# ローカル編集の場合
gh repo clone mq-org/lp-test-001
cd lp-test-001
# 編集
git push  # → 数秒〜1分でGitHub Pagesに反映
```
