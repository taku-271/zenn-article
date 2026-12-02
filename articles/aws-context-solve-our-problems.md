---
title: "AWS Contextは私たちの悩みをどのくらい解消するのか"
emoji: "🧭"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [aws, awscontext, mcp, ai, agent]
published: false
publication_name: "uniformnext"
---
この記事は「[ちょっと毎日書いてみようかしら たくみ アドベントカレンダー](https://qiita.com/advent-calendar/2026/takumi-everyday)」と「[ユニフォームネクスト Advent Calendar 2026](https://qiita.com/advent-calendar/2026/uniformnext)」の3日目の記事です。

# はじめに
こんにちは、たくみです。

12月1日に、AWS Contextというサービスが一般提供（GA）になりました。

今、AIを業務で使うことに不安があります。AIは業務知識やコンテキストを全部渡さないと力を発揮できないので、それをどう渡していくか、です。渡すには「集める部分」と「使いやすくする部分」があります。私はllm wikiを運用していますが、セルフホストすぎて管理が大変です。

ざっくり言うと、AIエージェントに「うちの会社のこと」を教えてあげるためのサービスです。

今回は公式のドキュメントや料金ページを読んで、AIエージェントを使うときの悩みをどのくらい解消してくれそうかを整理してみました。

なお、まだ触っていないので、帰ってから触ります。

【触ってみたら、ここに感想を追記】

# 私たちの悩み
AIを業務で使うときの悩みを、もう少し具体的にするとこんな感じです。

- AIが社内用語や略語を知らないので、毎回説明しないといけない
- 「売上」のような数字の定義が部署ごとに違って、AIが正しく計算できない
- AIの答えが、どのデータやドキュメントから来たのか分からない
- データがS3やGoogle Drive、社内DB、チャット、人の頭の中などにバラバラにある
- 業務フローなどを理解しないと、改善の1ステップを踏めない

# AWS Contextとは
公式の説明をまとめると、こんな感じです。

- データやナレッジが置いてある場所にそのまま接続する（データを移動しない）
- 接続先から「コンテキストグラフ」を作る。用語の意味、数字の計算方法、どのルールが当てはまるかをつないだ地図のようなものです
- エージェントはMCPツールでこのグラフを検索したり、複数のソースから答えを取ってきたり、データに直接クエリしたりできる
- Amazon Bedrock AgentCore、AWS Quick、Strands Agents、Claude Code、Kiroなど、MCPに対応していれば使える

一般提供になっている接続先は、AWS Glue Data Catalog経由のAmazon S3、Amazon Redshift、Amazon Athena、Amazon Aurora PostgreSQL、Amazon RDS for Oracle、Amazon DynamoDBなどです。

ドキュメント系は、SharePoint、OneDrive、Google Drive、Amazon S3、Confluence、ServiceNow、Zendesk、Box、Salesforce、Webクローラーに対応しています。

Databricks、Snowflake、RDSのPostgreSQL・MySQLなどはまだプレビューです。

利用者のIDをたどって、その人が見てよい情報だけを返す仕組みもあります。

## MCPサーバー
MCPサーバーはAWSがホストしているので、自分でデプロイするものはありません。

エンドポイントはこんな形です。

```
https://context-mcp.<region>.api.aws/mcp
```

主なツールはこのあたりです。

- `context___SearchAgentContext`：グラフからエンティティを検索する
- `context___TraverseAgentContext`：エンティティのつながりをたどる
- `context___AgenticRetrieve`：質問を分解して、複数のソースから答えを返す
- `context___ExecuteSql`：Glue Data Catalogのテーブルに読み取り専用のSQLを投げる
- `context___RetrieveKnowledgeBase`：Amazon Bedrockのナレッジベースから取ってくる

ほかにも、変更セットやキュレーションの提案を承認・却下するツールもあります。

# 悩みはどのくらい解消されるのか
公式の情報から読める範囲で、さっきの悩みに当てはめてみます。

## 社内用語を知らない
これは解消されそうです。

データ辞書やクエリの例、「どのソースを信頼するか」「この用語はこう解釈する」といった検索時の指示を追加できます。

Glue Data Catalogにすでにあるビジネス用語集やメタデータも取り込んでくれるので、データチームが整えてきたものがそのまま使えます。

## 数字の定義がバラバラ
ここがいちばん効きそうなところです。

公式では「数字がどう計算されるか」をグラフに持たせる、と説明されていて、メトリクスの定義を1か所にまとめる仕組みもあります。

公式ページに載っているBBVAの声では、ローンのデフォルトリスクの平均のような質問で、正答率が54%から89%に上がり、専門家の修正を反映したあとは97%になったそうです（初期テストでの数字とのこと）。

## 答えの出どころが分からない
これも解消されそうです。

すべての答えに、どのデータやドキュメントから来たかが付きます。API呼び出しはCloudTrailに残るので、あとから追いかけることもできます。

## データがバラバラ
データを動かさずに接続する考え方なので、ここは相性がいいです。別アカウントのGlue Data Catalogやナレッジベースにもつなげられます。

私たちの環境だと、データはS3、Backlog、Google Drive、社内DBにあって、あとは人の知識とChatworkです。

- S3とGoogle Driveは対応しています
- BacklogとChatworkは、2026年12月2日時点の対応一覧には載っていません
- 社内DBは種類しだいです。Aurora PostgreSQLやRDS for Oracleは一般提供、RDSのPostgreSQL・MySQL・MariaDB・SQL Serverはプレビューです
- 人の知識は、書き出さないとグラフに入りません

## 業務フローを理解しないと改善できない
ここは一部だけです。

公式では、業務プロセスなどのオントロジー（あらかじめ用意された型）が紹介されていますが、まだプレビューです。

業務フローがドキュメントやデータになっていれば取り込めますが、人の頭の中にあるだけなら、まず書き出す必要があります。

# まだ解消されないこと
いいことばかりではなくて、気になるところもあります。

- 東京リージョンにはまだ来ていません。今はバージニア北部、オレゴン、アイルランドの3つです
- 中身を整えるのは結局人です。データ辞書やクエリ例を用意したり、変更をレビューしたりする人が必要になります
- オントロジー、エージェントのフィードバックから学ぶ機能、Databricks・Snowflake連携などはまだプレビューです
- カスタマーマネージドキー（CMK）と、予算の上限設定は「近日対応」となっています

私たちにとっていちばん引っかかるのは、東京リージョンがないことと、中身を整える人が必要なことです。あとは、人の頭の中にある知識をどう出すかも課題です。

# 料金
料金はざっくりこんな感じです。

- AWSの構造化データ（Aurora、RDS、DynamoDB、Redshift、Athena、S3など）から作るグラフの作成と保存は無料
- エージェントの操作（検索、取得、キュレーションなど）は1 agent-unitあたり0.04ドル
- それ以外のソースから作ったグラフの保存は1GBあたり月5ドル
- 最初の30日間は3,750 agent-unitが無料。全部を回答つきの検索に使うと、だいたい2,700回分だそうです

グラフを作るだけならお金がかからないので、まずは試しやすいと思います。

# 注意点
ドキュメントを読んでいて、ハマりそうだなと思ったところです。

MCPの `tools/list` はページングされていて、最初のページには4つのツールしか入っていません。

クライアントが次のページを取りにいかないと、検索やSQLのツールが見えないそうです。

また、各ツールに `Region` というパラメータがありますが、互換性のために残っているだけで無視されるとのことです。

# 最後に
うーん、と思うところもあります。でも、基盤は作れるので一歩は踏めます。

というお話でした。ちゃんちゃん。

# 参考
- [AWS Context is now generally available](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)
- [AWS Context](https://aws.amazon.com/data/context/)
- [AWS Context features](https://aws.amazon.com/data/context/features/)
- [AWS Context pricing](https://aws.amazon.com/data/context/pricing/)
- [The AWS Context MCP server](https://docs.aws.amazon.com/context/latest/userguide/mcp-server.html)
