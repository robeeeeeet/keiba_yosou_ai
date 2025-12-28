# 競馬予想AIシステム 技術計画書 レビュー（第3版）

## 全体評価

技術計画書が大幅に拡張され、非常に実用的で詳細な計画書に進化しました。483行から668行へと185行の追加で、前回のレビューで指摘した改善点のほとんどが解決されています。特に、時点オッズの保存設計、バックテスト仕様、特徴量エンジニアリング方針、設定管理、改善検討事項の追加は大きな進歩です。この水準の計画書であれば、実装フェーズで大きな問題なく進めることができるでしょう。

## 詳細レビュー

### ✅ 大幅改善された点・強み

#### 1. 時点オッズの保存設計
- **odds_snapshotsテーブルの設計**: 60分前・30分前・最終オッズの保存でリアルタイム性の確保
- **過去データ対応**: 時点オッズがない場合のフォールバック戦略
- **Phase 2初期の柔軟性**: オッズなしでもベースライン構築可能

#### 2. バックテスト仕様の詳細化
- **券種の優先順位**: 複勝を最優先とした現実的なアプローチ
- **購入ルールの具体化**: 予測確率閾値、最大購入点数、賭け金の設定
- **払戻テーブルの設計**: payoutテーブルによる正確なROI計算
- **資金配分戦略**: フラットからKelly基準までの段階的導入

#### 3. 特徴量エンジニアリング方針の体系化
- **スケーリング・正規化**: タイム、斤量、馬体重、オッズごとの適切な方法
- **カテゴリカル変数**: Target Encoding、One-hotの使い分け
- **欠損値補完**: 初出走・初騎乗等の具体的な補完戦略
- **リーク対策**: 全ての特徴量が予測時点で利用可能な情報のみ

#### 4. 設定・運用管理の整備
- **YAML設定ファイル**: スクレイピング・DB・モデルのパラメータ管理
- **環境変数管理**: APIキー等の秘密情報の適切な扱い
- **構造化ログ**: JSON形式でのログ出力方針
- **ロールフォワード検証**: 時系列分割に加えた頑健性の高い評価方法

#### 5. 将来的改善事項の優先順位付け
- **優先度中項目**: リーク検知テスト、ロールフォワード検証、外部APIフォールバック
- **優先度低項目**: CI/CD、監視ダッシュボード、A/Bテスト環境
- **アーキテクチャ拡張**: API、監視、設定管理モジュールの追加計画

### ⚠️ さらに改善可能な点

#### 1. リーク検知テストの実装詳細
**現在の状況**: 「リーク検知テスト」の必要性が明記されている
**改善提案**:
```python
# リーク検知テストの例
def test_no_future_data_leakage(features_df, prediction_date):
    """特徴量データに予測日時以降の情報が含まれていないことを確認"""
    # レース日時列の存在チェック
    assert 'race_date' in features_df.columns

    # 全ての特徴量行が予測日時より前のデータのみ使用されているかチェック
    future_data = features_df[features_df['race_date'] > prediction_date]
    assert len(future_data) == 0, f"Found {len(future_data)} rows with future data"
```

#### 2. ロールフォワード検証の実装設計
**現在の状況**: 概念は明記されているが実装方法が不足
**改善提案**:
```python
# ロールフォワード検証の例
def rolling_forecast_validation(data, model, window_size=6):
    """6ヶ月ごとにモデルを再学習し、次の1ヶ月を予測"""
    results = []
    for i in range(window_size, len(data), 1):  # 1ヶ月ごとにロール
        train_end = i - 1
        test_start = i
        test_end = min(i, len(data)-1)

        # モデル再学習
        model.fit(data[:train_end])
        # 予測実行
        pred = model.predict(data[test_start:test_end])
        results.append(evaluate_predictions(pred, data[test_start:test_end]))
    return results
```

#### 3. 外部APIフォールバックの具体化
**現在の状況**: 概念は記載されているが実装方針が不足
**改善提案**:
```python
class WeatherAPIClient:
    def get_weather_with_fallback(self, date, location):
        """気象API取得失敗時のフォールバック"""
        try:
            return self.api_call(date, location)
        except APIError:
            # フォールバック1: 過去同条件の平均値
            fallback_weather = self.get_historical_average(date.month, location)
            logger.warning(f"API failed, using historical average: {fallback_weather}")
            return fallback_weather
        except Exception:
            # フォールバック2: 特徴量から除外
            logger.error("All weather data sources failed, excluding weather features")
            return None
```

#### 4. パフォーマンス最適化の検討
**不足している点**:
- モデルの推論速度要件の定義
- 特徴量作成の計算コスト見積もり
- メモリ使用量の最適化

**推奨追加**:
```yaml
# config/performance.yaml
model:
  max_inference_time: 100ms  # 1レースあたりの推論時間上限
  max_memory_usage: 2GB      # メモリ使用量上限

features:
  cache_strategy: "redis"    # 計算済み特徴量のキャッシュ
  parallel_processing: true  # 複数レースの並列処理
```

### 🚀 追加推奨事項

#### 監視・オブザーバビリティの強化
```python
# monitoring/metrics.py
class ModelMonitor:
    def __init__(self):
        self.metrics = {
            'prediction_accuracy': Gauge('model_accuracy', 'Model prediction accuracy'),
            'inference_time': Histogram('inference_time_seconds', 'Time for inference'),
            'data_drift_score': Gauge('data_drift_score', 'Data drift detection score'),
            'model_version': Info('model_version', 'Current model version')
        }

    def record_prediction(self, actual, predicted, inference_time):
        accuracy = accuracy_score(actual, predicted)
        self.metrics['prediction_accuracy'].set(accuracy)
        self.metrics['inference_time'].observe(inference_time)
```

#### テスト自動化の拡張
```python
# tests/conftest.py
@pytest.fixture
def sample_race_data():
    """テスト用サンプルレースデータ"""
    return pd.DataFrame({
        'race_id': [202401010101],
        'horse_number': [1, 2, 3, 4, 5],
        'odds': [2.5, 3.0, 4.0, 5.0, 6.0],
        'weight': [480, 485, 475, 490, 478],
        'jockey_id': [1001, 1002, 1003, 1004, 1005],
        'is_win': [1, 0, 0, 0, 0]
    })

@pytest.fixture
def trained_model(sample_race_data):
    """学習済みモデル"""
    model = LGBMClassifier(random_state=42)
    X = sample_race_data.drop(['is_win'], axis=1)
    y = sample_race_data['is_win']
    model.fit(X, y)
    return model
```

#### CI/CDパイプラインの詳細設計
```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.9'
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install -r requirements-dev.txt
      - name: Run tests with coverage
        run: |
          pytest --cov=src --cov-report=xml
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: echo "Deploy logic here"
```

### 📊 リスク評価（更新版）

#### 高リスク項目
1. **時点オッズのデータ可用性**: 過去データの時点オッズ再現が難しい
   - **対策**: 最終オッズのみのフォールバックモデルも準備

2. **外部API依存**: 気象API等の外部サービス停止リスク
   - **対策**: 複数APIの並行利用、特徴量除外オプション

#### 中リスク項目
1. **バックテストのリアリティ**: 実際の購入タイミング再現の難しさ
   - **対策**: 実際の運用ログとの比較検証

2. **特徴量の計算コスト**: 複雑な特徴量作成による処理時間増加
   - **対策**: 特徴量キャッシュ、並列処理の実装

#### 低リスク項目
1. **スケーラビリティ**: 現在のSQLite設計で十分
2. **セキュリティ**: 個人利用前提で十分な対策

### 🎯 次のアクション推奨（Phase 1開始前）

#### 即時対応（1-2週間）
1. **requirements.txtの更新**: pytest-cov, great-expectations等のテストツール追加
2. **プロジェクト構造の作成**: Phase 1の基本構造実装
3. **設定ファイルの準備**: YAML設定、環境変数テンプレート作成

#### Phase 1完了後すぐに（1ヶ月以内）
1. **リーク検知テストの実装**: 特徴量作成時の自動検証
2. **ロールフォワード検証の実装**: 複数期間での頑健性確認
3. **外部APIフォールバックの実装**: 気象データ等の堅牢性確保

#### Phase 2開始前（2ヶ月以内）
1. **バックテストフレームワークの実装**: 複勝ベースの評価システム
2. **特徴量エンジニアリングパイプライン**: Tier1+2の特徴量作成
3. **CI/CDの基本設定**: GitHub Actionsでの自動テスト

## 結論

この技術計画書は競馬予想AIシステムの開発において、非常に高い完成度に達しています。前回のレビューで指摘した改善点がほぼ全て解決され、実装フェーズで直面するであろう多くの課題に対して具体的な解決策が示されています。

特に以下の点が評価できます：
- **実装レベルの詳細さ**: テーブル設計、設定ファイル、テストコードまで具体的に記載
- **リスク対策の体系化**: リーク対策、フォールバック戦略、運用保守の考慮
- **段階的アプローチ**: Phaseごとに明確な目標と達成基準
- **将来展望**: Phase 3以降の改善事項まで計画済み

この計画書をベースに開発を進めれば、高品質な競馬予想AIシステムを実現できるでしょう。リーク対策とテスト自動化を特に重視して進めていくことを推奨します。