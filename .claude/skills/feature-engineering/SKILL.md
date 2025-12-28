---
name: feature-engineering
description: 競馬予測のための特徴量作成スキル。リーク対策を徹底し、時系列を考慮した特徴量を生成。「特徴量」「フィーチャー」「リーク対策」「特徴量エンジニアリング」と言及された場合に使用。
allowed-tools: Read, Bash, Grep, Glob
---

# Feature Engineering スキル

競馬予測のための特徴量作成を行う。リーク対策を徹底する。

## 基本方針（参照時点の明記）

- 各特徴量に **「参照時点（前日/当日朝/発走60分前 等）」** を紐づけて管理する
- 過去成績は **予測対象レースより前** のみを参照する（同日他レース結果は参照不可）
- レース結果・払戻・最終オッズ等の「未来情報」は特徴量に混入させない

## リーク対策チェックリスト

### 使用禁止（リーク）
- 最終オッズ（発走直前に確定）
- パドック評価（主観的、発走直前）
- 返し馬情報（発走直前）
- レース結果（予測対象）
- 同日の他レース結果
- 出走取消（特徴量として利用しない）

※ **取消の扱い**: 取消が確定した出走は「予測対象から除外」してよいが、学習・推論の特徴量としては使わない。

### 使用可能
- 前日オッズ、発走60分前オッズ
- 過去成績（予測対象レースより前のみ）
- 馬体重（発走60分前、夏季40分前）
- 馬場状態（当日朝）

## 特徴量カテゴリ

### Tier 1: 最優先（Phase 2 初期）
```python
TIER1_FEATURES = [
    "odds_previous_day",    # 前日オッズ
    "popularity",           # 人気順
    "past_wins",           # 過去勝利数
    "past_places",         # 過去複勝数
    "jockey_win_rate",     # 騎手勝率
    "distance",            # 距離
    "surface",             # 芝/ダート
    "race_class",          # クラス
    "post_position",       # 枠番
    "horse_number",        # 馬番
    "weight_carried",      # 斤量
    "age",                 # 年齢
    "sex",                 # 性別
    "track_condition",     # 馬場状態
    "head_count",          # 頭数
]
```

### Tier 2: 次優先（Phase 2 中期）
```python
TIER2_FEATURES = [
    "horse_weight",        # 当日馬体重
    "weight_diff",         # 馬体重増減
    "odds_60min",          # 発走60分前オッズ
    "odds_change_rate",    # オッズ変化率
    "sire",               # 父
    "dam_sire",           # 母父
    "running_style",      # 脚質
    "last_3f_avg",        # 上がり3F平均
    "rotation_weeks",     # ローテーション（中何週）
    "distance_change",    # 距離延長/短縮
    "jockey_change",      # 騎手乗替
]
```

## スケーリング・正規化

| 特徴量 | 方法 |
|--------|------|
| タイム | コース×距離ごとに標準化 |
| 斤量 | レース内偏差 |
| 馬体重 | 前走比（kg、%） |
| オッズ | 対数変換 log(odds) |

## カテゴリカル変数

| 変数 | エンコーディング |
|------|----------------|
| 競馬場 | One-hot / Target Encoding |
| 騎手 | Target Encoding（勝率） |
| 血統（父） | Target Encoding |
| 脚質 | One-hot（逃げ/先行/差し/追込） |

## 欠損値補完

| 変数 | 補完方法 |
|------|---------|
| 過去成績（初出走） | 新馬/未勝利の平均値 |
| 騎手成績（初騎乗） | 全体平均 |
| 上がり3F（データなし） | 中央値 or 除外 |

## 実装場所

```
src/features/
├── __init__.py
├── builder.py         # 特徴量ビルダー
├── transformers/
│   ├── scaler.py     # スケーリング
│   ├── encoder.py    # エンコーディング
│   └── imputer.py    # 欠損値補完
├── validators/
│   └── leak_checker.py  # リークチェック
└── definitions.py     # 特徴量定義
```

## リークチェック実行

```python
from src.features.validators.leak_checker import check_leak

# 特徴量にリークがないか検証
check_leak(features_df, race_date_column="race_date")
```
