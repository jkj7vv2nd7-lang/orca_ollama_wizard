# Orca Bots × Ollama かんたん導入ウィザード

自律型AIエージェントIDE **Orca（Orca Bots）** を、完全無料・利用上限なしのローカルAI（**Ollama**）で動かすためのブラウザ完結型セットアップウィザードです。

## 特徴
- **OS・PCスペック診断**：Windows / macOS / Linux に合わせた専用スクリプト（`.bat` / `.command` / `.sh`）を自動生成
- **AIエージェント設定を自動化**：Claude Code CLI の自動導入、`ANTHROPIC_BASE_URL` および Sonnet / Haiku / Opus 全エイリアスの Ollama 直結を一括設定
- **32Kコンテキスト拡張モデル作成**：`Modelfile` を使って Orca Bots 向けの拡張モデルを自動ビルド
- **日本語Botテンプレート同梱**：`~/.orca/bots/` へ `SOUL.md` / `MEMORY.md` を自動配置

## 使い方
1. 本リポジトリを **Code → Download ZIP** でダウンロードして解凍します（または GitHub Pages で `index.html` を直接開きます）。
2. `index.html`（または `orca_ollama_wizard.html`）をブラウザで開きます。
3. 画面の4ステップに沿ってOS・スペック・設定を選び、生成されたスクリプトをダウンロードして実行します。
4. 完了後、Orca を再起動して「設定 → Agent」から **Claude** をデフォルトに設定し、新しいチャットからご利用ください。

## ライセンス
MIT License
