---
name: model-training
description: LightGBMモデルの学習スキル。時系列分割、ハイパーパラメータ調整を実施。「モデル学習」「トレーニング」「LightGBM」「学習」と言及された場合に使用。
allowed-tools: Read, Bash, Write, Grep, Glob
---

# Model Training スキル

LightGBMを使用したモデル学習を行う。

## ラベル定義と除外（計画書準拠）

- **ラベル**: 複勝圏内予測（3着以内/圏外）
  - `y = 1`: `finish_position <= 3`
  - `y = 0`: `finish_position > 3`
- **除外**:
  - 出走取消（`canceled=true`）
  - 競走中止（入線なし）
  - 失格（入線していないため `y=0` 扱いでも良いが、基本は除外推奨）
  - 同着（3着同着等）は両方 `y=1`（複勝払戻対象）

## モデル設定

### LightGBM基本パラメータ
```python
PARAMS = {
    "objective": "binary",        # 二値分類（3着以内/圏外）
    "metric": ["auc", "binary_logloss"],
    "boosting_type": "gbdt",
    "num_leaves": 31,
    "learning_rate": 0.05,
    "feature_fraction": 0.8,
    "bagging_fraction": 0.8,
    "bagging_freq": 5,
    "verbose": -1,
    "random_state": 42,
}
```

## 時系列分割

競馬は過去→未来を予測するため、ランダム分割ではなく時系列分割を使用。

```python
# 例: 2020-2023年で学習、2024年前半で検証、2024年後半でテスト
TRAIN_PERIOD = ("2020-01-01", "2023-12-31")
VALID_PERIOD = ("2024-01-01", "2024-06-30")
TEST_PERIOD  = ("2024-07-01", "2024-12-31")
```

### 分割単位（レース単位の整合性）

- 分割は **race_date / race_id 単位** で行い、同一レースの全出走馬が train/valid/test を跨がないようにする

### ロールフォワード検証（Phase 2 中期）

単発の分割ではなく、複数期間で検証して分散を確認:
```python
folds = [
    (train_2020_2022, valid_2023_h1),
    (train_2020_2023h1, valid_2023_h2),
    (train_2020_2023, valid_2024_h1),
]
```

## ハイパーパラメータ調整

### Optuna使用例
```python
import optuna

def objective(trial):
    params = {
        "num_leaves": trial.suggest_int("num_leaves", 15, 63),
        "learning_rate": trial.suggest_float("learning_rate", 0.01, 0.1),
        "feature_fraction": trial.suggest_float("feature_fraction", 0.5, 1.0),
        # ...
    }
    return cv_score(params)

study = optuna.create_study(direction="maximize")
study.optimize(objective, n_trials=100)
```

## 学習フロー

```
1. 特徴量読み込み
2. 時系列分割
3. LightGBM学習
4. 検証データで評価
5. モデル保存
```

## 実装場所

```
src/models/
├── __init__.py
├── trainer.py         # 学習実行
├── splitter.py        # 時系列分割
├── tuner.py          # ハイパーパラメータ調整
└── saved/            # 学習済みモデル保存
    └── model_YYYYMMDD.pkl
```

## 使用例

```python
from src.models.trainer import Trainer

trainer = Trainer(params=PARAMS)
trainer.fit(X_train, y_train, X_valid, y_valid)
trainer.save("data/models/model_20241228.pkl")
```
