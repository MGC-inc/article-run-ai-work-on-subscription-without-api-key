# AIに「APIキーが要ります」と言われて、使わないよと笑ってしまった

名刺を読むアプリを直していたときのことです。いつもの月額のサブスクでClaudeを呼ぶ形に替えたら、一枚を約3秒で正しく読めました。

この記事に合わせて用意したものです。記事:https://ai-sns-site.pages.dev/a/run-ai-work-on-subscription-without-api-key

## 試す

Claude Code か Codex に、こう頼んでください。

> https://github.com/MGC-inc/article-run-ai-work-on-subscription-without-api-key を読んで、何ができるか説明してから、例を動かして見せて。

## 入っているもの

| どこ | 何 |
|---|---|
| [`leash/`](leash/) | AIに仕事を少しずつ渡すCLI |
| [`data/cost-bars.csv`](data/cost-bars.csv) | APIで払った場合の試算です。見守り役は、いちばん安い割引単価で数えています。 |
| [`data/weekly-allowance.csv`](data/weekly-allowance.csv) | 月20ドルのProを1としたときの、週に使える量です。 |
| [`data/plus-limits.csv`](data/plus-limits.csv) | 月20ドルのPlusでCodexを使うときの、公式の目安です。週の上限は別にあります。 |
| [`sources.md`](sources.md) | 記事に出てきた事実の出典 |

ふだん使っているCLIの一式は [one-chat-kit](https://github.com/MGC-inc/one-chat-kit) にあります。MITライセンス。使ってみて分かったことがあれば、Issues に書いてもらえるとうれしいです。
