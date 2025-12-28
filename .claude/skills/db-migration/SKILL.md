---
name: db-migration
description: データベース設計とマイグレーション管理スキル。テーブル作成、スキーマ変更、マイグレーション実行。「DB設計」「テーブル作成」「マイグレーション」「スキーマ」と言及された場合に使用。
allowed-tools: Read, Bash, Write, Grep, Glob
---

# DB Migration スキル

SQLiteデータベースの設計とマイグレーションを管理する。

## テーブル設計

### races（レース情報）
```sql
CREATE TABLE races (
    race_id TEXT PRIMARY KEY,
    race_date DATE NOT NULL,
    course_name TEXT NOT NULL,      -- 競馬場
    race_number INTEGER,            -- レース番号
    race_name TEXT,
    distance INTEGER,               -- 距離(m)
    surface TEXT,                   -- 芝/ダート
    direction TEXT,                 -- 右/左
    track_condition TEXT,           -- 良/稀重/重/不良
    weather TEXT,
    race_class TEXT,                -- 新馬〜G1
    head_count INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### horses（馬情報）
```sql
CREATE TABLE horses (
    horse_id TEXT PRIMARY KEY,
    horse_name TEXT NOT NULL,
    birth_year INTEGER,
    sex TEXT,                       -- 牡/牝/騸
    sire TEXT,                      -- 父
    dam TEXT,                       -- 母
    dam_sire TEXT,                  -- 母父
    trainer TEXT,
    owner TEXT,
    breeder TEXT
);
```

### jockeys（騎手情報）
```sql
CREATE TABLE jockeys (
    jockey_id TEXT PRIMARY KEY,
    jockey_name TEXT NOT NULL
);
```

### entries（出走情報）
```sql
CREATE TABLE entries (
    entry_id INTEGER PRIMARY KEY AUTOINCREMENT,
    race_id TEXT NOT NULL,
    horse_id TEXT NOT NULL,
    jockey_id TEXT,
    post_position INTEGER,          -- 枠番
    horse_number INTEGER,           -- 馬番
    weight_carried REAL,            -- 斤量
    horse_weight INTEGER,           -- 馬体重
    weight_diff INTEGER,            -- 馬体重増減
    canceled BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (race_id) REFERENCES races(race_id),
    FOREIGN KEY (horse_id) REFERENCES horses(horse_id),
    FOREIGN KEY (jockey_id) REFERENCES jockeys(jockey_id),
    UNIQUE (race_id, horse_id)
);
```

### results（レース結果）
```sql
CREATE TABLE results (
    result_id INTEGER PRIMARY KEY AUTOINCREMENT,
    entry_id INTEGER NOT NULL,
    finish_position INTEGER,        -- 着順
    finish_time TEXT,               -- タイム
    margin TEXT,                    -- 着差
    last_3f REAL,                   -- 上がり3F
    passing_positions TEXT,         -- 通過順(JSON)
    FOREIGN KEY (entry_id) REFERENCES entries(entry_id)
);
```

### payouts（払戻）
```sql
CREATE TABLE payouts (
    payout_id INTEGER PRIMARY KEY AUTOINCREMENT,
    race_id TEXT NOT NULL,
    bet_type TEXT NOT NULL,         -- 単勝/複勝/馬連等
    horse_numbers TEXT,             -- 対象馬番(JSON)
    payout_amount INTEGER,          -- 払戻金額(100円あたり)
    FOREIGN KEY (race_id) REFERENCES races(race_id)
);
```

### odds_snapshots（時点オッズ）
```sql
CREATE TABLE odds_snapshots (
    snapshot_id INTEGER PRIMARY KEY AUTOINCREMENT,
    race_id TEXT NOT NULL,
    horse_number INTEGER,
    snapshot_time TIMESTAMP,        -- 取得時点
    win_odds REAL,                  -- 単勝オッズ
    place_odds TEXT,                -- 複勝オッズ(JSON: min-max)
    popularity INTEGER,             -- 人気順
    FOREIGN KEY (race_id) REFERENCES races(race_id)
);
```

## 実装場所

```
src/data/
├── migrations/
│   ├── 001_initial.sql
│   ├── 002_add_payouts.sql
│   └── ...
└── db.py              # DB接続・マイグレーション実行
```

## マイグレーション実行

```python
from src.data.db import Database

db = Database("data/keiba.db")
db.migrate()  # 未適用のマイグレーションを実行
```
