<img src="images/starlight-tree.jpg" alt="天の川の下の丘に立つ一本の木" width="100%">

# Starlight-Tree

[English](README.md) | 日本語

Go・FastAPI・Next.js・Postgres を使い、Claude Code による AI 駆動開発で Web アプリを作っています。RAG チャットボットや画像解析などの AI 機能も取り入れています。

## プロジェクト

DocuNavi・JobNavi・ShopOrder は、舞台が架空の世界（惑星ザーハード）のデモです。TownScan は実在の空中写真を使います。

| プロジェクト | 内容 | 主な技術 |
|---|---|---|
| [DocuNavi](https://github.com/Starlight-Tree/DocuNavi) | PDF の文書から、出典つきで答える RAG チャットボット | FastAPI・LangGraph・Gemini・pgvector・Next.js |
| [JobNavi](https://github.com/Starlight-Tree/JobNavi) | 植物園の求人サイト | Go・Next.js・Postgres |
| [ShopOrder](https://github.com/Starlight-Tree/ShopOrder) | 店頭受け取り・宅配の注文と、売上・在庫の分析のアプリ（チャットでの手配は、今のところバックエンドだけ） | Go・Next.js・TypeScript・Postgres・Docker Compose |
| [TownScan](https://github.com/Starlight-Tree/TownScan) | 2014 年と 2024 年の空中写真からパリ近郊の新築の候補を見つけ、会話で調べるアプリ（ローカルで動くたたき台。精度は未測定） | Go・Next.js・Postgres・Gemini・Python（建物の抽出） |
| [TrendScan](https://github.com/Starlight-Tree/TrendScan) | IT エンジニア向けの技術トレンドを集めてまとめる、1 ページのサイト（ランキングの点数は仮の値） | HTML・CSS・JavaScript |
| [MixSim](https://github.com/Starlight-Tree/MixSim) | 材料の配合と物性を、一覧・比較・グラフで調べるアプリ。ガイドで配合の候補を出し、チャットで質問できる（値は架空） | Next.js・Go・Postgres・Claude API |
| [BookStore](https://github.com/Starlight-Tree/BookStore) | IT 人材育成プログラム「everiGo」の課題で作った、架空のオンライン書店。本・お知らせ・ブログの閲覧、問い合わせ、会員登録ができる（データはダミー） | PHP・Laravel・Postgres・React・Docker Compose |
| [NotebookGallery](https://github.com/Starlight-Tree/NotebookGallery) | コンペ（Kaggle・Nishika）と学習課題のノートブックを、出力つきで見せる静的サイト（Colab に似た見た目） | Python・Jinja2・nbformat・GitHub Pages |

## 資格

- JDLA Deep Learning for ENGINEER 2024 #2
- JDLA Deep Learning for GENERAL 2024 #1
- JDLA Generative AI Test 2024 #2

## 学習

- コンペの記録: [Kaggle](https://github.com/Starlight-Tree/kaggle)・[Nishika](https://github.com/Starlight-Tree/nishika)
