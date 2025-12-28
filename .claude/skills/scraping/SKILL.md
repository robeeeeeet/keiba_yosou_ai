---
name: scraping
description: netkeibaからの競馬データ収集スキル。レース一覧、出馬表、レース結果、馬の過去成績、騎手成績をスクレイピング。「データ収集」「スクレイピング」「netkeiba」「レース情報取得」「出走表取得」と言及された場合に使用。
allowed-tools: Read, Bash, Grep, Glob
---

# Scraping スキル

netkeibaからの競馬データ収集を行う。

## 法的・倫理的対応

- robots.txt を確認し、許可範囲内で実施する
- 利用規約（商用利用禁止等）を確認する
- 過負荷を避ける（低頻度・低並列・適切なUA）

## 収集対象

| データ | URL例 | 取得内容 |
|--------|-------|---------|
| レース一覧 | race_list.html?kaisai_date=YYYYMMDD | レースID一覧 |
| 出馬表 | race/shutuba.html?race_id=XXX | 馬番、騎手、オッズ |
| レース結果 | race/result.html?race_id=XXX | 着順、タイム、払戻 |
| 馬詳細 | horse/XXX | 過去成績、血統 |
| **騎手詳細** | jockey/XXX | 成績、勝率、複勝率 |
| **騎手×条件別成績** | jockey/result/XXX | 競馬場別、距離別、馬場別成績 |

## 騎手データ収集

### 騎手基本成績
```
- 通算成績（勝利数、勝率、複勝率）
- 年度別成績
- 重賞成績
```

### 騎手条件別成績
```
- 競馬場別成績（騎手×コース適性）
- 距離別成績
- 芝/ダート別成績（騎手×馬場適性）
- クラス別成績
```

### 騎手×馬の相性
出馬表から同一コンビの過去成績を取得。

## 運用ルール

```python
REQUEST_INTERVAL = 3  # 秒（3-5秒）
MAX_RETRIES = 3
USER_AGENT = "Mozilla/5.0 (compatible; KeibaBot/1.0)"
MAX_CONCURRENCY = 1
```

### リトライ

HTTP 429/503 時は指数バックオフ:
```python
wait_time = base_wait * (2 ** retry_count)
```

### チェックポイント

処理済みIDを `data/checkpoints/` に保存し、中断後に再開可能にする。

## 生HTML保存

スクレイピング時は `data/raw/html/` に生HTMLを保存:
```
data/raw/html/
├── races/YYYYMMDD/race_id.html
├── horses/horse_id.html
└── jockeys/jockey_id.html
```

後から再パースできるよう、取得日時をメタデータとして記録。

## 実装場所

```
src/scraping/
├── __init__.py
├── client.py       # HTTPクライアント（リトライ、待機）
├── parsers/        # HTMLパーサー
│   ├── race.py
│   ├── horse.py
│   └── jockey.py   # 騎手ページパーサー
├── checkpoints.py  # チェックポイント管理
└── scheduler.py    # 取得スケジューラー
```

## 取得スケジュール

| タイミング | 取得内容 |
|-----------|---------|
| 週1回（月曜） | 前週のレース結果 |
| 月1回 | 騎手成績更新 |
| レース前日 | 出走表・前日オッズ |
| 当日朝 | 馬場状態・天候 |
| 発走60分前 | 馬体重・当日オッズ |
