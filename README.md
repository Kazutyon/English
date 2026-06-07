# 瞬間英作文トレーナー

## 概要

「英語の型を反射で出せるようにする」ための Recall 型学習アプリ。
パズルではなく、日本語を見てゼロから英語をタイピング・発話することで脳に定着させる。

## 技術構成

- フロントエンド：HTML5, CSS3, JavaScript (ES6+) — 単一 `index.html`
- 音声読み上げ：Web Speech API (SpeechSynthesis)
- 音声認識：Web Speech API (SpeechRecognition)
- データ保存：localStorage（サーバー不要）

## 機能

| 機能 | 詳細 |
|------|------|
| 今日の5問固定 | 日付が変わるまで同じ5問。localStorageで管理 |
| スマート選出 | wrongCountが多い苦手問題を優先して混ぜる（5問中2問） |
| 3モード | 入力・ディクテーション・発話 |
| △判定 | Levenshtein距離で類似度65〜89%を△とし修正を促す |
| ストリーク | 毎日クリアで継続日数カウント |
| 苦手リスト | wrongCountが多い問題TOP3を表示 |

## 使い方

`index.html` をブラウザで開くだけで動く。インターネット不要。

## 問題データの追加

`index.html` 内の `allPhrases` 配列に追記するだけ（現在5問、最大500問以上対応可能）。

```javascript
{ id: "p006", jp: "日本語", en: "English", genre: "ジャンル" }
```

## ファイル構成

```
eikaiwa-trainer/
├── index.html   アプリ本体
├── README.md    このファイル
├── CURRENT.md   現在地・残件
└── LOG.md       作業履歴
```
