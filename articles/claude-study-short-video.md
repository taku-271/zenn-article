---
title: "[Claude]どぱがきの私が、Claude 101をショート動画にして勉強してみた"
emoji: "🎬"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: [claude, remotion, 生成ai, aws, javascript]
published: false
---
この記事は「[ちょっと毎日書いてみようかしら たくみ アドベントカレンダー](https://qiita.com/advent-calendar/2026/takumi-everyday)」3日目の記事です。

# はじめに
こんにちは、たくみです。

突然ですが、私はどぱがきです。

【ここに一言：どぱがきエピソード（例：気づいたらショート動画を見てる、など）】

そこで思ったのが、「ショート動画と勉強を組み合わせたら最強じゃない？」ということです。

今回は、Claude Academyの「Claude 101」をClaudeにショート動画にしてもらって勉強した話を書きます。
ただ、そこにたどり着くまでに一回失敗しています笑

ざっくり、こんな流れです。

```text
失敗 → どうしよう → Remotion → どぱった
```

# 背景
## Claude 101とは
[Claude 101](https://academy.claude.com/courses/claude-101)は、Anthropicの学習サイト「Claude Academy」にあるClaudeの入門コースです。

【ここに一言：Claude 101を勉強しようと思った理由】

## なぜショート動画なのか
【ここに一言：コースを文字で読むのがしんどかった、スキマ時間にスマホで見たかった、など】

# 失敗：AIっぽすぎてどぱれなかった
実は最初にショート動画を作ったのは、Claude 101ではなくAWSのホワイトペーパー「AWS CAF for AI」でした。ちょうどAWS認定 AI Business Strategist（AIB-C01）の勉強をしていたので、その教材にしようと思ったんです。

## Claudeに一言でお願い
最初に送ったのはこれだけです。

```text
（CAF for AIのURL）
このページの内容をまとめて、学習動画を作成して
```

ClaudeがAWS MCPでページを直接読んでくれて、動画っぽいHTMLページができました。

:::message
ここで作ったのはMP4の動画ファイルではなく、ブラウザで再生する「動画っぽいHTMLページ」です。
:::

そこから「ショートみたいな感じにして欲しい」「ちょっと早すぎる」と何往復かして、縦型9:16・60〜90秒・ナレーションと字幕つきの形にしてもらいました。

## 仕組みはHTML1枚
仕組みはめちゃくちゃシンプルです。

- カットごとに `<section>` があり、CSSアニメーションで文字や図が動く
- ナレーションはブラウザ標準の Web Speech API（`speechSynthesis`）で読み上げ
- 字幕は画面下部に表示

地味に困ったのが、AIの説明動画なのに「AI」を「あい」と読まれることでした笑
これは、読み上げるときだけ英字をカタカナに置き換えて解決してくれました（実際のコードを簡略化しています）。

```js
// 読み上げ用の文字列だけカタカナに置き換える（字幕はそのまま）
const SAY = t => t
  .replace(/AWS/g, 'エーダブリューエス')
  .replace(/POC/g, 'ピーオーシー')
  .replace(/AI/g, 'エーアイ');

const u = new SpeechSynthesisUtterance(SAY(narration));
u.lang = 'ja-JP';
u.rate = 1.1; // 読み上げ速度
u.onend = () => setTimeout(next, 1000); // 読み終わって1秒後に次のカットへ
speechSynthesis.speak(u);
```

## スキル化して30本
調子に乗って「これskillsにして」とお願いしたら、`doc-to-short-video` というスキルができました。
テンプレートのHTMLと調整済みの値（読み上げ1.1倍、カット間1秒など）が入っているので、あとはURLを貼るだけで同じ仕様の動画ができます。
「省略しないで」とお願いしたら、最終的に全30本になりました。

ちなみに、AIBのベータ試験は無事合格できました！受験記は[こちら](https://zenn.dev/uniformnext/articles/aws-aib-beta-exam)です。

## でも、どぱれなかった
量産はできたんですが、肝心のところでつまずきました。
見た目が図形と文字だけで、AIっぽすぎて、どぱれなかったんです。

【ここに一言：どこがAIっぽかったか、見ていてどう感じたか（スクショがあると伝わりやすいです）】

# どうしよう
図形だけなのをどうにかできないか、Claudeに聞いてみました。

教えてもらったのが「Remotion」です。RemotionはReactのコードで動画を作るツールで、素材がなければ図形や文字だけになりがちだけど、イラストや写真を素材として渡せば、それを動かしたり並べたりしてちゃんとした見た目の動画にできる、とのことでした。

ただ、Claudeは絵や写真を一から描くことはできません。画像生成AIのAPIにつながるMCPをClaude Codeにつなげば、画像の生成から動画作りまで自動でつなげられる、という話でした。

【ここに一言：画像をどう用意したか（画像生成APIを使った、自分で用意した、Remotionだけでいけた、など）】

# Remotion
そこで、Remotionで作り直してみました。題材は今回のメインのClaude 101です。

## 環境
【ここを埋める：どこで作ったか（Claude Code、claude.aiなど）、Remotionの導入方法】

## Claudeへのお願い
【ここを埋める：実際に送った指示（そのまま貼ってもらえれば、そのまま載せます）】

## できたもの
【ここを埋める：何本・何秒くらいか、構成、HTML版から変わったところ。GIFや動画を貼るとわかりやすいです】

# どぱった
【ここに一言：実際に見てみてどぱれたか、HTML版と比べてどうだったか】

【ここに一言：Claude 101の内容が頭に入ったか、勉強にどう効いたか】

# 注意点
## 素材がないと図形だけになる
Remotionでも、素材がなければ図形や文字だけになりがちです。見た目を良くしたいなら、画像をどう用意するかがポイントになります。

## HTML版はMP4ではない
最初に作ったHTML版は、あくまでブラウザで再生するページです。YouTubeやSNSにそのまま上げることはできません。

【ここに一言：Remotion版でハマったところがあれば】

# 最後に
どぱがきの私にとって、ショート動画と勉強の組み合わせは【ここに一言：結局、最強だったか】

失敗 → どうしよう → Remotion → どぱった、という流れで、最初の「AIっぽすぎてどぱれない」はなんとかなりました。

【ここに一言：次に動画にしたいもの、今後やりたいこと】

# 参考
- [Claude 101（Claude Academy）](https://academy.claude.com/courses/claude-101)
- [Remotion](https://remotion.dev/)
- [人工知能、機械学習、および生成 AI の AWS クラウド導入フレームワーク（AWS CAF for AI）](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/aws-caf-for-ai/aws-caf-for-ai.html)
- [Web Speech API（MDN）](https://developer.mozilla.org/ja/docs/Web/API/Web_Speech_API)
