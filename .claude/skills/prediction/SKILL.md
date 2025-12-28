---
name: prediction
description: 予測実行スキル。当日の馬体重反映、予測結果出力。「予測」「推論」「当日予測」「予想」と言及された場合に使用。
allowed-tools: Read, Bash, Grep, Glob
---

# Prediction スキル

当日のレース予測を実行する。

## 推論タイミング

- **実行時点**: 発走約60分前（夏季は40分前）
- **理由**: 馬体重が発表されるタイミング

## 使用可能情報

| データ | 取得タイミング |
|--------|---------------|
| 出走表（馬番、騎手、斤量） | 前日確定 |
| 前日オッズ | 前日夜 |
| 馬場状態・天候 | 当日朝 |
| 発走60分前オッズ | 発走60分前 |
| **当日馬体重** | 発走60分前 |
| **馬体重増減** | 計算可能 |

## 使用禁止情報（リーク）

- 最終オッズ（発走直前に確定）
- 同日の他レース結果
- レース結果・払戻（予測対象）

## 予測フロー

```
1. 対象レース情報取得
2. 当日データ取得（馬体重、オッズ）
3. 特徴量作成
4. モデル推論
5. 結果出力
```

## 出力形式

### CLI出力
```
=== 2024/12/28 東京11R 有馬記念 ===

予測上位馬:
  1. [03] ドウデュース      確率: 0.72  オッズ: 3.2
  2. [07] タイトルホルダー   確率: 0.65  オッズ: 5.8
  3. [12] スターズオンアース 確率: 0.58  オッズ: 8.4

推奨購入:
  複勝: 03, 07, 12
  期待値: 03 (1.15), 07 (1.08)
```

### JSON出力
```json
{
  "race_id": "202405050811",
  "race_name": "有馬記念",
  "predictions": [
    {"horse_number": 3, "probability": 0.72, "odds": 3.2},
    {"horse_number": 7, "probability": 0.65, "odds": 5.8}
  ],
  "recommendations": {
    "place": [3, 7, 12],
    "expected_value": {"3": 1.15, "7": 1.08}
  }
}
```

## 期待値計算

```python
expected_value = probability * odds * 0.8  # 払戻率80%
```

期待値 > 1.0 の馬を推奨。

## 過去データ / オッズ欠損時の扱い

- 「発走60分前オッズ」が保存されていない過去レースは、期待値推奨を無効化し **的中率（確率上位）** ベースに縮退する、または前日オッズで代替する
- 予測に用いたオッズは `odds_snapshots` の **snapshot_time（例: 発走60分前）** を明示してログ/出力する

## 実装場所

```
src/cli/
├── __init__.py
├── predict.py        # 予測コマンド
└── formatters/
    ├── cli.py       # CLI出力
    └── json.py      # JSON出力
```

## 使用例

```bash
# CLI実行
python -m src.cli.predict --race-id 202405050811

# 当日全レース予測
python -m src.cli.predict --date 2024-12-28

# JSON出力
python -m src.cli.predict --race-id 202405050811 --format json
```

```python
# Python API
from src.cli.predict import Predictor

predictor = Predictor(model_path="data/models/latest.pkl")
result = predictor.predict(race_id="202405050811")
```
