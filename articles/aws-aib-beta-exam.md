---
title: "AWS Certified AI Business Strategist（AIB）のベータ試験を受けてきました！"
emoji: "📝"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: [aws, awscertification, ai, claude]
published: false
publication_name: "uniformnext"
---
この記事は「[ちょっと毎日書いてみようかしら たくみ アドベントカレンダー](https://qiita.com/advent-calendar/2026/takumi-everyday)」2日目の記事です。

# はじめに
こんにちは、たくみです。

先日、AWS認定の新しい試験「AWS Certified AI Business Strategist（AIB-C01）」のベータ版を受けてきました。
ぶっちゃけ自信はまったくなかったのですが、結果は合格でした！

今回は、どんな試験なのか、どうやって勉強したのか、受けてみてどうだったのかを書いていこうと思います。

:::message
試験の具体的な問題はNDAがあるので書けません。あくまで全体の印象だけです。
:::

# AIBとは
AWS Certified AI Business Strategist は、AIをビジネスの成果につなげる人向けの認定です。
公式の試験ガイドには、こう書かれています。

> The exam prioritizes strategic decision-making over technical implementation.

つまり、コードを書く問題やAWSの設定手順を問う問題は出ません。
想定されている受験者は、プロダクトマネージャーや営業、コンサル、事業部門のマネージャーなど。エンジニア向けの試験ではないんですね。

## 出題分野
出題分野と配点はこんな感じです。

- AIの基礎とリテラシー：24%
- AI戦略とビジネス価値の創出：28%
- AIガバナンスと責任あるAI：24%
- ビジネスの準備度、リーダーシップ、AIトランスフォーメーション：24%

ほぼ均等ですが、ユースケースの評価やROI、KPIを扱う「AI戦略とビジネス価値の創出」が少しだけ重めです。

AWSのサービスでは、Amazon Bedrock、Amazon SageMaker AI、Amazon Quick あたりを「何ができるか」のレベルで知っておくことが推奨されています。
フレームワークでは、AWS CAF for AI や Well-Architected の Responsible AI Lens も挙がっていました。

## 試験の形式
- 問題は択一と複数選択
- 合格ラインは1,000点中700点
- 分野ごとの足切りはなく、全体で700点を超えれば合格
- 試験時間は正式版で130分（ベータ版は予約枠が180分でした）

# 勉強したこと
勉強期間は1週間で、毎日1時間くらいです。
やったことは大きく3つです。

## 公式の試験ガイドを読む
まずはここから。
分野ごとに問われるスキルが細かく書かれているので、何を勉強すればいいかの地図になります。

## Claudeに学習動画を作ってもらう
試験の2日前、Claudeに「AIBに合格するための学習動画をショートっぽく作って」と頼んでみました。

できあがったのは、スマホで縦に見られるショート動画風の学習プレーヤーでした。
分野ごとに色が変わって、タップで前後に送れて、章の終わりにはクイズまで付いています。

同じ日に、AWS CAF for AI のホワイトペーパーを題材にしたナレーション付きの動画も作ってもらいました。

動画の作り方については、また別の記事で書こうと思います！

## 公式の練習問題集を解く
AWS Skill Builder の公式練習問題集（Official Practice Question Set）の日本語版を、試験の前夜に解き終えました。
前夜です。ギリギリです笑

# 当日
11月14日の13時から、テストセンターで受けてきました。

正直、全体的に難しかったです。
選択肢のニュアンスが少しわかりづらいものがあったり、AIの責任範囲まわりで悩んだりして、受けている間は自信がまったくありませんでした。

# 結果
その日の21時過ぎ、合格メールが届きました！

Credlyのバッジも、通常の認定バッジに加えて、早期取得者向けの「Early Adopter」バッジがもらえました。

# これから受ける人へ
- コードを書く問題は出ません。問われるのは「どう作るか」ではなく「やるべきか、どう進めるか」の判断です
- 「AIを使わない」が正解になるケースもあります。AIが合わない課題を見抜くことも出題範囲に入っています
- 公式ガイドでは、AWS CAF for AI と Responsible AI Lens も推奨される知識に挙がっています

# 最後に
明日以降のどこかで、Claudeで学習動画を作った話も書く予定です。

自信ゼロでも合格できた、というお話でした。ちゃんちゃん。

# 参考
- AWS Certified AI Business Strategist（AIB-C01）試験ガイド（AWSドキュメント）
- Introducing AWS Certified AI Business Strategist（AWS Training and Certification Blog）
- AWS クラウド導入フレームワーク：人工知能、機械学習、および生成 AI（AWS ホワイトペーパー）
