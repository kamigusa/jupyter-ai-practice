# Jupyter AI 実践演習ノートブック

「Jupyter AIで始める超実践的分析」書籍の演習用ノートブック集です。

## 概要

このリポジトリには、Jupyter AIを活用したデータ分析の実践演習ノートブックが含まれています。各ノートブックでは、LLM（大規模言語モデル）を使ってビジネスデータを分析し、実務で役立つスキルを習得できます。

## 演習一覧

| ファイル名 | 演習内容 | 学習テーマ |
|-----------|---------|-----------|
| `exercise_sentiment_analysis.ipynb` | SNSセンチメント分析 | テキスト感情分析、キーワード抽出、競合比較 |
| `exercise_inventory_abc.ipynb` | 在庫最適化・ABC分析 | パレート分析、安全在庫計算、EOQ算出 |
| `exercise_employee_attrition.ipynb` | 従業員離職予測 | HR分析、機械学習モデル構築、リテンション施策 |
| `exercise_web_analytics.ipynb` | Webアクセス解析 | トラフィック分析、ファネル分析、コンバージョン改善 |
| `exercise_financial_analysis.ipynb` | 財務分析ダッシュボード | 財務諸表分析、収益性・安全性指標、経営レポート |

## 必要環境

- Python 3.8以上
- JupyterLab または Jupyter Notebook
- Jupyter AI拡張機能
- OpenAI APIキー（または他のLLMプロバイダー）

## セットアップ

1. リポジトリをクローン
```bash
git clone https://github.com/your-username/jupyter-ai-exercises.git
cd jupyter-ai-exercises
```

2. 必要なパッケージをインストール
```bash
pip install jupyterlab jupyter-ai pandas numpy matplotlib seaborn scikit-learn
```

3. Jupyter AIの設定
```bash
# OpenAI APIキーを環境変数に設定
export OPENAI_API_KEY="your-api-key"
```

4. JupyterLabを起動
```bash
jupyter lab
```

## 使い方

1. 各ノートブックを順番に開いて実行します
2. `%%ai` マジックコマンドでLLMにプロンプトを送信します
3. 生成されたコードを確認・検証してから実行してください

### 注意事項

- AIが生成するコードは必ず検証してから使用してください
- プロンプトは指示例です。必要に応じて改善してください
- 最新のLLMモデルを使用することを推奨します

## ライセンス

このプロジェクトは Apache License 2.0 の下で公開されています。詳細は [LICENSE](LICENSE) ファイルを参照してください。

## 貢献

Issue や Pull Request を歓迎します。

## 関連リンク

- [Jupyter AI ドキュメント](https://jupyter-ai.readthedocs.io/)
- [JupyterLab](https://jupyterlab.readthedocs.io/)
