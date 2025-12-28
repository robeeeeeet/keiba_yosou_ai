---
name: model-evaluation
description: モデル評価スキル。AUC、logloss、的中率の計算とベースライン比較。「評価」「AUC」「精度」「ベースライン比較」と言及された場合に使用。
allowed-tools: Read, Bash, Grep, Glob
---

# Model Evaluation スキル

モデルの予測性能を評価する。

## 評価指標

### モデル指標（予測精度）

| 指標 | 説明 | 用途 |
|------|------|------|
| AUC | 順序の正しさ | ランキング性能 |
| logloss | 確率の正確さ | 確率予測 |
| Brier Score | 確率の校正 | 確率の信頼性 |
| Accuracy | 3着以内/圏外の正解率 | 二値分類 |

### 意思決定指標（回収率）

| 指標 | 説明 | 目標 |
|------|------|------|
| 的中率 | 予測した馬の入線率 | Phase 2 初期の主指標 |
| 回収率（ROI） | 投資額に対するリターン | Phase 2 後期の主指標 |
| 購入点数 | 1レースあたりの購入数 | 効率性の指標 |

## ベースライン

改善を評価するため、単純な予測と比較する。

| ベースライン | 説明 |
|-------------|------|
| 人気順予測 | オッズから計算した人気順 |
| 前走着順 | 前走の着順をそのまま使用 |
| ランダム | ランダムに選択 |

## レース単位評価

馬単位だけでなく、レース単位でも評価:

```python
def hit_rate_top_n(predictions, actuals, n=3):
    """
    予測上位n頭に実際の3着以内馬が何頭含まれるか
    """
    # predictions: race_id ごとに確率降順で並んだ DataFrame/配列を想定
    # actuals: 同じ race_id で 3着以内フラグ (y) を持つ DataFrame/配列を想定
    # 戻り値: レースごとの "top-n に含まれる y=1 の頭数" の平均
    per_race_hits = []
    for race_id in predictions["race_id"].unique():
        pred_r = predictions[predictions["race_id"] == race_id].sort_values("proba", ascending=False)
        act_r = actuals[actuals["race_id"] == race_id]
        topn = pred_r.head(n)[["horse_id"]]
        merged = topn.merge(act_r[["horse_id", "y"]], on="horse_id", how="left").fillna({"y": 0})
        per_race_hits.append(int(merged["y"].sum()))
    return sum(per_race_hits) / max(len(per_race_hits), 1)
```

## 評価レポート

```
=== Model Evaluation Report ===
Period: 2024-07-01 ~ 2024-12-31
Races: 1,234
Entries: 15,678

--- Model Metrics ---
AUC: 0.782
logloss: 0.521
Accuracy: 0.714

--- Baseline Comparison ---
Model AUC: 0.782 vs Popularity AUC: 0.751 (+0.031)

--- Hit Rate (Top 3) ---
Model: 68.5%
Popularity: 65.2%
```

## 実装場所

```
src/models/
├── evaluator.py       # 評価実行
├── metrics.py         # 評価指標計算
└── baselines.py       # ベースライン予測
```

## 使用例

```python
from src.models.evaluator import Evaluator

evaluator = Evaluator()
report = evaluator.evaluate(model, X_test, y_test, races_df)
evaluator.compare_baseline(report, baseline="popularity")
```
