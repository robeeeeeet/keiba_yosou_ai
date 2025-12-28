# 競馬予想AIシステム

中央競馬（JRA）の複勝圏内（3着以内）を予測するLightGBMベースの機械学習システム。

## コマンド

```bash
pip install -r requirements.txt   # 依存関係
pytest tests/                     # テスト
black src/ tests/                 # フォーマット
ruff check src/ tests/            # リント
```

## コーディング規約

- フォーマッタ: black
- リンタ: ruff
- 型ヒント推奨
- DBアクセス: SQLAlchemy

## 最重要ルール

**リーク禁止**: 最終オッズ・レース結果を特徴量に入れない
→ 詳細は `.claude/skills/feature-engineering/SKILL.md`

## ドキュメント

| 内容 | ファイル |
|------|----------|
| 要件定義 | `docs/requirements.md` |
| 技術計画 | `docs/technical_plan.md` |
| 開発計画 | `docs/development_plan.md` |

## サブエージェント

専門タスクは `.claude/agents/` を使用:
- `data-collector` / `feature-engineer` / `model-developer`
- `predictor` / `backtester` / `code-reviewer`
