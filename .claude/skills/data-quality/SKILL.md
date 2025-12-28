---
name: data-quality
description: データ品質チェックスキル。欠損値・異常値検出、バリデーションルール適用。「データ品質」「バリデーション」「異常値」「欠損値」と言及された場合に使用。
allowed-tools: Read, Bash, Grep, Glob
---

# Data Quality スキル

データの品質チェックと異常値処理を行う。

## 異常値・欠損値の処理方針

| データ項目 | 欠損時の処理 | 異常値の判定 |
|-----------|-------------|-------------|
| オッズ | 中央値で補完 or 除外 | 0以下、極端に高い値 |
| タイム | 除外（必須データ） | コースレコード±30%以外 |
| 馬体重 | 前走の値で補完 | 300kg未満、700kg超 |
| 騎手 | 「不明」として処理 | - |

## バリデーションルール

### 主キーチェック
```python
assert df["race_id"].is_unique
assert df["horse_id"].notna().all()
```

### 参照整合性チェック
```python
# entries.race_id が races.race_id に存在するか
assert entries["race_id"].isin(races["race_id"]).all()
```

### 数値範囲チェック
```python
RANGE_RULES = {
    "finish_position": (1, 18),
    "post_position": (1, 8),
    "horse_number": (1, 18),
    "weight_carried": (45, 65),
    "horse_weight": (300, 700),
}
```

### 必須フィールドチェック
```python
REQUIRED_FIELDS = {
    "races": ["race_id", "race_date", "course_name", "distance"],
    "entries": ["race_id", "horse_id", "horse_number"],
    "results": ["entry_id", "finish_position"],
}
```

## 品質レポート

```
=== Data Quality Report ===
Table: entries
Total Rows: 156,789

--- Missing Values ---
horse_weight: 234 (0.15%)
jockey_id: 12 (0.01%)

--- Anomalies ---
horse_weight < 300: 3 rows
horse_weight > 700: 1 row

--- Validation Errors ---
race_id not in races: 0 rows
```

## Great Expectations連携（将来）

```python
import great_expectations as ge

df_ge = ge.from_pandas(df)
df_ge.expect_column_values_to_be_between("horse_weight", 300, 700)
df_ge.expect_column_values_to_not_be_null("race_id")
```

## 実装場所

```
src/data/
├── validators/
│   ├── __init__.py
│   ├── schema_validator.py   # スキーマ検証
│   ├── range_validator.py    # 範囲検証
│   └── integrity_validator.py # 整合性検証
└── cleaners/
    ├── imputer.py            # 欠損値補完
    └── outlier_handler.py    # 異常値処理
```

## 使用例

```python
from src.data.validators import validate_all

report = validate_all(db_path="data/keiba.db")
if report.has_errors:
    print(report.errors)
```
