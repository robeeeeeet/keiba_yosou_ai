---
name: data-import
description: Kaggleデータセットや外部データの取り込みスキル。CSVファイルをDBスキーマに変換して格納。「Kaggle」「データ取り込み」「インポート」「CSV読み込み」と言及された場合に使用。
allowed-tools: Read, Bash, Grep, Glob
---

# Data Import スキル

Kaggleや外部ソースからのデータ取り込みを行う。

## 対象データセット

- Kaggle競馬データセット（CSV形式）
- 過去レース結果データ
- 馬情報マスタ

## 取り込みフロー

```
1. CSVダウンロード
2. カラムマッピング（スキーマ変換）
3. データ型変換
4. バリデーション
5. DB格納（upsert）
```

## カラムマッピング例

```python
COLUMN_MAPPING = {
    "race_id": "race_id",
    "race_date": "race_date",
    "course": "course_name",
    "distance": "distance",
    # ...
}
```

## 実装場所

```
src/data/
├── importers/
│   ├── kaggle.py      # Kaggleデータ取り込み
│   └── csv_loader.py  # 汎用CSVローダー
├── transformers/
│   └── schema.py      # スキーマ変換
└── validators/
    └── import_validator.py
```

## 使用例

```python
from src.data.importers.kaggle import KaggleImporter

importer = KaggleImporter(db_path="data/keiba.db")
importer.import_races("path/to/races.csv")
importer.import_horses("path/to/horses.csv")
```
