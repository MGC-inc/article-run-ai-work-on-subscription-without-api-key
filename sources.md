# 出典

- 例として計算すると、1億1300万トークンすべてを公式料金表でいちばん安い「読み直し」の単価（gpt-6-astra、100万あたり1ドル）で数えても約113ドル。通常の入力単価10ドルなら約1,130ドル。内訳は不明なので試算であり、実際の請求額ではない。
  https://developers.openai.com/api/docs/pricing
- スクリプトから同じ会話を続けるには、claude -p では --continue（直前の会話の続き）か --resume と会話の番号を使う。一束ごとに新しいAIを立ち上げずに済む。
  https://code.claude.com/docs/en/headless
- 見本は架空のパン屋に届いた21件の問い合わせを8件ずつ渡す。契約でログインしていればAPIキーは不要。
  https://raw.githubusercontent.com/MGC-inc/one-chat-kit/main/leash/README.md
- 見本は、営業の決まり文句（SEO、集客支援など）と空欄をAIに渡さず、同じ文は一度だけ読ませる。抜けや二重の答えがある束は受け取らない。進み具合を保存するので、同じ名前でもう一度受け取れば、途中の束から続けられる。上限を検知して自動で再開する機能はない。
  https://raw.githubusercontent.com/MGC-inc/one-chat-kit/main/leash/leash.py
- Claudeの契約でログインしていれば、画面を開かない claude -p の利用も契約の枠から引かれる。公式ヘルプの2026年10月7日の更新による。以前予告された別枠への変更は、6月15日に一時停止と告知された。
  https://support.claude.com/en/articles/15036540
- Anthropicの利用規約は、APIキーで使う場合か、会社が明示的に認めた場合を除き、ボットやスクリプトによる自動の利用を禁じている。claude -p は公式ページが使い方と契約枠での扱いを説明している機能。ただし「何千件までよい」と書いた文はない。
  https://www.anthropic.com/legal/consumer-terms
- 契約の利用上限は、通常の個人利用を前提にしている。サービスを作る開発者はAPIキーを使うべきで、他人の依頼を契約のログインで中継することは認められず、予告なく制限されることもある。
  https://code.claude.com/docs/en/legal-and-compliance
- Codexの codex exec は保存済みのログインをそのまま使う。ただし公式は、自動化の標準にはAPIキーをすすめ、ChatGPTの契約で動かす方法は、自分のアカウントで動かす必要がある場合に限るよう書いている。
  https://learn.chatgpt.com/docs/non-interactive-mode.md
- OpenAIの個人向け規約は、アカウントを他人に使わせること、出力を自動で抜き出すこと、使用量の制限をよけることを禁じている。
  https://openai.com/policies/terms-of-use/
- ANTHROPIC_API_KEY が設定されていると、claude -p は必ずそのキーを使う。会話の画面では一度だけ使うか聞かれる。Macなら unset ANTHROPIC_API_KEY で外し、/status でどちらが使われているか確かめられる。
  https://code.claude.com/docs/en/authentication
- claude auth status を打つと、今のログイン方法が分かる。authMethod の欄が claude.ai なら契約のログイン、api_key ならAPIキー。MacでもWindowsでも同じ命令で確かめられる（2026-12-24確認）。
  https://code.claude.com/docs/en/cli-reference
- WindowsのPowerShellでは、設定の中身を echo $env:名前 の形で見る。公式ページの例は API_TIMEOUT_MS で、同じ形なら echo $env:ANTHROPIC_API_KEY となる。設定ファイル側に書かれたキーが効く場合もある（2026-12-24確認）。
  https://code.claude.com/docs/en/env-vars
- Codexの codex exec は保存済みのログインを使うが、CODEX_API_KEY という設定があると、画面を開かない実行にそのAPIキーが渡る。契約で動かすなら、この設定も残っていないか見る（2026-12-24確認）。
  https://learn.chatgpt.com/docs/config-file/environment-variables.md
- Claude CodeはmacOS 13以降とWindows 10（1809）以降、メモリ4GB以上で動く。公式のインストール命令ならNode.jsは不要で、要るのはnpmで入れる場合だけ（18以降）。無料プランでは使えない（2026-12-24確認）。
  https://code.claude.com/docs/en/setup
- Claude Codeの入れ方は、Macが curl -fsSL https://claude.ai/install.sh | bash、WindowsのPowerShellが irm https://claude.ai/install.ps1 | iex。管理者として開く必要はない。WindowsでWSLは不要で、Git for Windowsは推奨だが任意。入れたら claude と打ち、ブラウザでログインする（2026-12-24確認）。
  https://code.claude.com/docs/en/setup
- Codexの公式の入れ方は、Macが curl -fsSL https://chatgpt.com/codex/install.sh | sh、WindowsのPowerShellが powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"。npm install -g @openai/codex でも入る（2026-12-24確認）。
  https://learn.chatgpt.com/docs/cli.md
- CodexはWindowsでそのまま動く。公式の推奨はWindows 11で、Windows 10は1809以降が必要。WSLは、Linux用の道具が要るときの選択肢（2026-12-24確認）。
  https://learn.chatgpt.com/docs/windows/windows-sandbox.md
- Codexは codex login でChatGPTの契約にログインし、codex login status でどちらの方法かを確認する。APIキーでログインすると、契約とは別にAPIの標準料金で請求される。
  https://learn.chatgpt.com/docs/auth.md
- Claude Codeで一回だけ頼む命令は claude -p "頼みごと"。ファイルの中身を渡し、答えを別のファイルに保存できる。--bare を付けると契約のログインが使われないので、契約で動かすなら付けない。--bare は将来 -p の標準になる予定。
  https://code.claude.com/docs/en/headless
- Codexで一回だけ頼む命令は codex exec "頼みごと"。標準ではファイルを読むだけで書き換えない。Gitで管理していないフォルダでは --skip-git-repo-check が要る。codex exec resume --last で前の続きから頼める。
  https://learn.chatgpt.com/docs/non-interactive-mode.md
- Claudeの月額はPro 20ドル（月払い）、Max 100ドル、Ultra 200ドル。Proを1とすると、Maxは5時間・週とも5倍、Ultraは週10倍で、確認済みのアカウントなら5時間の上限がない。以前のMax 20xがUltraに改名された（2026-12-24確認）。
  https://support.claude.com/en/articles/17728952
- ClaudeのProとMaxには5時間ごとと週ごとの上限があり、ふだんの会話とClaude Codeで同じ枠を分け合う。Claude Codeでは /usage で見られる。Codexは /status か使用量のページで見る。
  https://support.claude.com/en/articles/11145838
- 月20ドルのChatGPT Plusの目安は5時間で、軽いGPT-6 Lunaが350〜3,000回、GPT-6.2 Solが17〜180回。週の上限もあり得る。例として1,000件を8件ずつ頼むと125回なので、軽いモデルなら目安に収まり、上のモデルでは途中で止まり得る（2026-12-24確認）。
  https://learn.chatgpt.com/docs/pricing.md
- ChatGPT Proは月100、200、500ドルの三段階。5時間の上限はなく、週の枠をChatGPTとCodexで分け合う。Plusの何倍かは公式ページに書かれていない。残りと戻る日時は Settings > Usage で見る（2026-12-24確認）。
  https://help.openai.com/en/articles/9793128-about-chatgpt-pro-plans
- Claudeで上限の先も使い続ける「usage credits」をオンにすると、超えた分は契約とは別にAPIの標準料金で請求される。月の上限額を決めたり、オフにしたりできる。
  https://support.claude.com/en/articles/12429409
- 個人契約に渡したデータは学習に使われることがある。Claude（Claude Codeを含む）は許可した場合で、設定の Privacy にある「Help Improve our AI models」で切る。ChatGPTは初めからオンで、Codexにも同じ設定が効き、Settings > Data controls の「Improve the model for everyone」で切る（2026-12-24確認）。
  https://help.openai.com/en/articles/5722486
- 会社のデータを個人契約に入れられないなら、初めから学習に使わない法人向けかAPIを選ぶ。月払いでClaude Teamは1席25ドル（2人から）、上位席125ドル。ChatGPT Businessは25ドルと125ドル。Claude Enterpriseは席代に加え、使った分がAPI料金でかかる（2026-12-24確認）。
  https://claude.com/pricing
- 例として、1件につき入力2,500・出力200トークンで1,000件を一件ずつAPIに頼むと、Claude Opus 5.6（入力4ドル、出力20ドル）で約14ドル、Haiku 5.5（入力0.10ドル、出力0.50ドル）で約0.35ドル。短い仕分けだけなら、安いモデルのAPIは高くない。
  https://platform.claude.com/docs/en/about-claude/pricing
