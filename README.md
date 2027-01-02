<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-light.svg" alt="NiAka — Web開発と、VRChatのワールドづくり" width="100%">
</picture>

## はじめまして、NiAkaです。

TypeScriptを中心に、Webアプリケーションの設計・開発・運用をしています。個人では、VRChatのワールドやギミック、Unity向けのツールを作っています。AIエージェントにUdonSharpをちゃんと書かせるためのOSSも育てています。

*Full-stack web engineer. I also build VRChat worlds and tools, and maintain open-source skills that help coding agents write better UdonSharp.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/stats-light.svg">
  <img src="./assets/stats-light.svg" alt="300+ OSS GitHub Stars / 6+ years Web Development / 20K visits in 2 days — あまやどかり" width="100%">
</picture>

<p align="center">
  <a href="#latest--最近の仕事">最近の仕事</a> ·
  <a href="#open-source">Open Source</a> ·
  <a href="#vrchat-worlds">VRChat Worlds</a> ·
  <a href="#niakado--niaka堂">NiAka堂</a> ·
  <a href="#web-development">Web Development</a> ·
  <a href="#collaborations--制作協力技術協力">制作協力・技術協力</a>
</p>

<img src="./assets/divider-sparkle.svg" alt="" width="100%">

## Latest / 最近の仕事

<a href="https://manulabo.2aka.io/">
  <img src="./assets/latest/manulabo-web.webp" alt="マヌラボ 公式ウェブサイトのトップページ" width="100%">
</a>

- **[マヌラボ 公式ウェブサイト](https://manulabo.2aka.io/)**（2026.11 · Webサイト）— 主催するVRChatのイベントコミュニティ「マヌラボ」の公式サイト。企画・設計・開発・運用を担当しています。
- **[ほぼらじお 公式サイト](https://site.shijukairadio.com/)**（2026.11 · Webサイト）— VRChatの24時間ラジオ「ほぼらじお」の公式サイト。デザインと開発を担当しました。

<p align="center"><a href="https://niaka.booth.pm/items/9123231"><img src="./assets/tiles/ezraffle-latest.webp" alt="EzRaffle" width="50%"></a><a href="https://x.com/Riisya_Sweets/status/2116795253256757515"><img src="./assets/latest/komorebi-promo.svg" alt="初心者案内ワールド こもれび With Rinasciita プロモーション動画" width="50%"></a></p>

- **[ペンペンウォーズ](https://vrchat.com/home/launch?worldId=wrld_9b2c50dc-ed45-4642-8ae5-6ace55a108e5)**（2027.01 · VRChatゲーム · PC専用）— ペンギンの郵便隊で全100階の遠征に挑む、一人用の防衛ローグライト。鬼くらげさんと共同開発し、開発を担当しました。鬼くらげさんのワールド「ペンちる」で遊べます。[紹介動画](https://x.com/kgrfenrir/status/2139314896781402368)
- **[にあ凧](https://niaka.booth.pm/items/9594867)**（2027.01 · BOOTH · 無料）— 糸巻きを持って空へ揚げる、VRChatワールド用の凧揚げギミック。自分の絵を凧に貼れます。[紹介動画](https://youtu.be/vUX7C1bJA9E)
- **[枕までへこむふわふわダブルベッド](https://niaka.booth.pm/items/9458111)**（2026.12 · BOOTH · 500円）— 寝転ぶと枕まで体の形に合わせて沈む、VRChatワールド用のダブルベッド。[紹介動画](https://youtu.be/AQ2VIdz04Gs)
- **[EzRaffle](https://niaka.booth.pm/items/9123231)**（2026.11 · BOOTH · 無料）— 参加ボタンで集めて、朱印スタンプで当選を発表するワールド用の抽選ギミック。[紹介動画](https://youtu.be/PW7CprpCrsA)
- **[こもれび プロモーション動画](https://x.com/Riisya_Sweets/status/2116795253256757515)**（2026.11 · 制作協力）— リーシャさんのワールドの宣伝動画。構成・撮影・編集を担当しました。

<img src="./assets/divider-clover.svg" alt="" width="100%">

## Open Source

<a href="https://github.com/niaka3dayo/agent-skills-vrc-udon">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/oss-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/oss-light.svg">
    <img src="./assets/oss-light.svg" alt="agent-skills-vrc-udon — AIが書くUdonSharpを、もう少しまともにする。" width="100%">
  </picture>
</a>

### [agent-skills-vrc-udon](https://github.com/niaka3dayo/agent-skills-vrc-udon)

普通のC#では通るのに、UdonSharpでは使えない書き方が結構あります。このリポジトリには、その違いをAIエージェントへ教えるルール、実装例、チェック用のフックをまとめています。Claude Code、Codex、Cursorなどで使えるAgent Skillsで、日本語を含む5言語に対応しています。

```sh
npx skills add niaka3dayo/agent-skills-vrc-udon
```

*Rules, examples, and validation hooks for agents that write UdonSharp. I make agents dance.*

<img src="./assets/divider-moon.svg" alt="" width="100%">

## VRChat Worlds

自分で作ったワールドです。公開ワールドはワールドのページへ、イベント用の非公開ワールドは、そのイベントのVRChatグループへつながります。

<p align="center"><a href="https://vrchat.com/home/launch?worldId=wrld_83f0434e-b702-4e73-bfd2-913816ef5ed5"><img src="./assets/tiles/sugaria.webp" alt="しゅがりあ -Sugar Reactor-" width="50%"></a><a href="https://vrchat.com/home/launch?worldId=wrld_4a41c522-fc84-4cc0-aee4-ab2fddee73f1"><img src="./assets/tiles/amayadokari.webp" alt="あまやどかり" width="50%"></a><a href="https://vrchat.com/home/launch?worldId=wrld_12c89f0b-81c4-4d8f-9184-eb07143e961a"><img src="./assets/tiles/cyanaria.webp" alt="Cyanaria" width="50%"></a><a href="https://vrchat.com/home/group/grp_cf22616c-5903-4467-87e9-f1ebd5d592dd"><img src="./assets/tiles/manulabo.webp" alt="マヌラボ" width="50%"></a></p>

- **[しゅがりあ -Sugar Reactor-](https://vrchat.com/home/launch?worldId=wrld_83f0434e-b702-4e73-bfd2-913816ef5ed5)** — 公開 · 2026.10 · いちごミルク色のラウンジ。PC / Android / iOS
- **[あまやどかり](https://vrchat.com/home/launch?worldId=wrld_4a41c522-fc84-4cc0-aee4-ab2fddee73f1)** — 公開 · 雨宿りのためのワールド。公開2日で20,000 visits / 3,300 favorites
- **[Cyanaria](https://vrchat.com/home/launch?worldId=wrld_12c89f0b-81c4-4d8f-9184-eb07143e961a)** — 公開 · 青い光と水の気配を楽しむワールド
- **マヌカボチャ畑** — 公開終了 · 2026.10–11 · 最大4人で遊ぶ協力ミニゲーム。日本語・英語・韓国語・中国語に対応。マヌカ集会イベント #マヌラボ の主催で制作（最終記録：訪問 1,104 / お気に入り 70）
- **[マヌラボ](https://vrchat.com/home/group/grp_cf22616c-5903-4467-87e9-f1ebd5d592dd)** — イベント用（非公開）· Webから動かせる連動ギミックも担当
- **灯の館** — 過去に担当した、イベント用の非公開ワールドです。イベントの雰囲気に合わせて空間を設計しました。現在は担当していません。

<img src="./assets/divider-clover.svg" alt="" width="100%">

## NiAkaDo / NiAka堂

ワールド制作で面倒だったところを、小さな道具にして[BOOTH](https://niaka.booth.pm/)で配布しています。無料で使えるものもあります。

<p align="center"><a href="https://niaka.booth.pm/items/8936165"><img src="./assets/tiles/sugar-reactor.webp" alt="Sugar Reactor" width="33.12%"></a><a href="https://niaka.booth.pm/items/8752801"><img src="./assets/tiles/eztalkdeck.webp" alt="Ezトークデッキ / EzTalkDeck" width="33.73%"></a><a href="https://niaka.booth.pm/items/9123231"><img src="./assets/tiles/ezraffle.webp" alt="EzRaffle" width="33.12%"></a><a href="https://booth.pm/ja/items/8568688"><img src="./assets/tiles/ezmirror.webp" alt="EzMirror" width="33.12%"></a><a href="https://booth.pm/ja/items/8320267"><img src="./assets/tiles/oborozuki.webp" alt="朧月 - Oborozuki Shader" width="33.73%"></a><a href="https://booth.pm/ja/items/7719130"><img src="./assets/tiles/font-tool.webp" alt="フォントを一括置き換えするやつ" width="33.12%"></a><a href="https://niaka.booth.pm/items/9594867"><img src="./assets/tiles/nia-kite.webp" alt="にあ凧" width="33.12%"></a><a href="https://niaka.booth.pm/items/9458111"><img src="./assets/tiles/fuwafuwa-bed.webp" alt="枕までへこむふわふわダブルベッド" width="33.73%"></a></p>

<a href="https://vpm.2aka.io/"><img src="./assets/products/vpm.svg" alt="NiAkaDev VPM Repository" width="100%"></a>

- **[Sugar Reactor](https://niaka.booth.pm/items/8936165)** — Udonギミック · 4言語
- **[Ezトークデッキ](https://niaka.booth.pm/items/8752801)** — 会話カードのUdonギミック · 4言語
- **[EzRaffle](https://niaka.booth.pm/items/9123231)** — 抽選のUdonギミック · 4言語 · 無料
- **[EzMirror](https://booth.pm/ja/items/8568688)** — ワールド用ミラー · 無料
- **[朧月](https://booth.pm/ja/items/8320267)** — 月のシェーダー · 無料
- **[フォントを一括置き換えするやつ](https://booth.pm/ja/items/7719130)** — Unityエディタ拡張
- **[枕までへこむふわふわダブルベッド](https://niaka.booth.pm/items/9458111)** — ベッドギミック · ¥500
- **[にあ凧](https://niaka.booth.pm/items/9594867)** — 凧揚げのUdonギミック · 無料
- **[NiAkaDev VPM Repository](https://vpm.2aka.io/)** — VCC / ALCOMから導入 · [`index.json`](https://vpm.2aka.io/index.json)

*Small tools made while building VRChat worlds.*

<img src="./assets/divider-sparkle.svg" alt="" width="100%">

## Web Development

フロントからAPI、データベース、インフラまで担当します。一番得意な言語はTypeScriptです。要件の整理から実装、公開後の運用まで手がけていて、作って終わりではなく、公開してから直していく仕事が好きです。CTOや開発リードとして、技術選定、設計、レビューも見てきました。

<p align="center"><a href="https://site.shijukairadio.com/"><img src="./assets/tiles/hoboradio.webp" alt="ほぼらじお 公式サイト" width="50%"></a><a href="https://vrc-aquelia.com/"><img src="./assets/tiles/aquelia.webp" alt="深海プロジェクト Aquelia" width="50%"></a><img src="./assets/tiles/mokaboard.webp" alt="MokaBoard" width="50%"><a href="https://metacopi.2aka.io/"><img src="./assets/tiles/metacopi.webp" alt="めたこぴ for VRC" width="50%"></a></p>

- **[ほぼらじお 公式サイト](https://site.shijukairadio.com/)**（2026.11）— 始終会が運営する、VRChatの24時間コミュニティラジオ「ほぼらじお」の公式サイトです。デザインと開発を担当しました。`Astro` `React` `Cloudflare Workers`
- **[深海プロジェクト Aquelia](https://vrc-aquelia.com/)** — 公式サイトと登場人物管理システム「観測室」に加え、ワールド内のUdonギミック一式の開発と継続保守を担当しています。`Next.js` `React` `Cloudflare D1・R2` `UdonSharp`
- **[マヌラボ 公式ウェブサイト](https://manulabo.2aka.io/)**（2026.11）— VRChatのイベントコミュニティ「マヌラボ」の公式サイトです。公開ページだけでなく、スタッフ向けの管理画面や通報フォームといった運営の仕組みも開発・運用しています。
- **マヌラボ Discord サーバー管理ボット** — マヌラボのDiscordサーバー（公開・スタッフ用）の運営に使う自作ボットです。イベントの記録や巡回支援、スパム・レイド対策、モデレーション支援を行います。`TypeScript`
- **MokaBoard** — 「スナック狐日和」専用のギミックです。Webシステムとワールド内の表示をつないでいます。
- **[めたこぴ for VRC](https://metacopi.2aka.io/)** — VRChat写真のXMPメタデータを、ブラウザだけで閲覧・編集・コピーするツールです。画像はサーバーへ送りません。`Astro` `React` `TypeScript`
- **Brown Wave** — 過去の個人開発。サウンドミキサー · 公開終了

めたこぴ for VRCとBrown Waveは、仕事とは別に、趣味で作ったWebアプリです。勤務先や受託案件の制作物ではありません。

<details>
<summary><strong>よく使う技術 / Stack</strong></summary>

| | よく使うもの |
| --- | --- |
| Primary | `TypeScript` |
| Frontend | `React` `Next.js` `Astro` |
| Backend | `Node.js` `Hono` `Deno` `Laravel` `Python` `REST API` |
| Platform | `Cloudflare` `AWS` `Docker` |
| Quality | `CI/CD` `E2E` `Visual Regression Testing` |

</details>

*I work across the stack, from product requirements and UI to APIs, infrastructure, and operations. The two personal web apps above are independent hobby projects.*

<img src="./assets/divider-moon.svg" alt="" width="100%">

## Collaborations / 制作協力・技術協力

ほかの人の作品に動画やコードで関わった仕事と、ほかの人と共同で開発した作品です。共同開発を除き、作品の作者はそれぞれの制作者やチームです。

<p align="center"><a href="https://vrchat.com/home/launch?worldId=wrld_9b2c50dc-ed45-4642-8ae5-6ace55a108e5"><img src="./assets/tiles/penpen-wars.webp" alt="ペンペンウォーズ" width="50%"></a></p>

- **[ペンペンウォーズ](https://vrchat.com/home/launch?worldId=wrld_9b2c50dc-ed45-4642-8ae5-6ace55a108e5)**（2027.01 · Produced by 鬼くらげ / Created by NiAka）— 鬼くらげさんと共同開発した、VRChat向けのペンギン防衛ゲームです。開発を担当し、ペンギン49種とアップグレード73種を実装しました。開発はGitHubのIssue駆動で進め、IssueとPull Requestは合計924件です（2027年1月2日時点）。Unity / UdonSharp製で、PC専用です。[紹介動画](https://x.com/kgrfenrir/status/2139314896781402368)
- **[こもれび With Rinasciita プロモーション動画](https://x.com/Riisya_Sweets/status/2116795253256757515)**（2026.11）— リーシャさんのワールド「初心者案内ワールド こもれび With Rinasciita」の宣伝動画です。構成・撮影・編集を担当し、リーシャさんのXで公開されました。
- **[HoboRadio / ほぼらじお（ラジオギミック）](https://booth.pm/ja/items/8041466)** — 始終会が開発・運営するVRChat向けラジオギミックです。開発アドバイザーとして、コードレビューと設計・実装の助言を担当しています。公式頒布ページでは「外部協力・技術サポート」としてクレジットされています。[GitHub](https://github.com/Shijukai/HoboRadio)

*Game co-development with 鬼くらげ, plus promotion video production and technical advisory work for other creators' projects.*

## About

仕事ではフルスタックのWeb開発、個人ではVRChatのワールドやUnity向けツールを作っています。コードを書くこと自体より、実際に使えるところまで持っていくほうが好きです。最近はAIエージェントを使った開発のやり方を試しつつ、良かったものをOSSに戻しています。

*I like shipping things, watching how people use them, and improving them after release.*

<p align="center">
  <a href="https://github.com/niaka3dayo">GitHub</a> ·
  <a href="https://zenn.dev/nayushi">Zenn</a> ·
  <a href="https://note.com/2aka">note</a> ·
  <a href="https://x.com/niaka3vrc">X</a> ·
  <a href="https://niaka.booth.pm/">BOOTH</a> ·
  <a href="https://vpm.2aka.io/">VPM</a>
</p>

<a href="https://niaka.booth.pm/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
    <img src="./assets/footer-light.svg" alt="NiAka堂 — あとひとつ、未来にプラスを。" width="100%">
  </picture>
</a>

<sub>
このREADMEでは、個人名義で公開できる活動と成果物の一部だけを紹介しています。勤務先で担当した案件、受託で開発したアプリケーション・Webサイト、詳細な職務経歴は、守秘義務や契約、関係者のプライバシーを尊重するため掲載していません。公開できる範囲の経験については、必要に応じて個別に説明します。<br>
<i>This profile intentionally focuses on work that can be shared publicly. Professional and client projects are omitted where confidentiality, contractual obligations, or privacy apply.</i>
</sub>
