<div align="center">

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-claude-opus-5.5-video-prompts"><img src="assets/banner.jpg" alt="Awesome Claude Opus 5.5 動画プロンプト集" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-159_cases-111111)](README_ja.md#menu)
[![Try Claude Opus 5.5 on APIKO](https://img.shields.io/badge/Try_Claude_Opus_5.5-on_APIKO-4F46E5)](https://apiko.app/ja/models/claude-opus-5-5?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=model_try)
[![Claude Opus 5.5 API docs](https://img.shields.io/badge/Claude_Opus_5.5-API_docs-111111)](https://apiko.app/ja/docs/api-manual/text-series/claude?utm_source=github&utm_medium=badge&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)
[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5_%E6%97%A5%E6%9C%AC%E8%AA%9E-Current-111111)](README_ja.md)

</div>

# Awesome Claude Opus 5.5 動画プロンプト集

<a id="introduction"></a>
## 🌟 はじめに

**Claude Opus 5.5 の動画プロンプト集。コードを書かせて動画にするプロンプトと作り方を159件掲載。HTML ファイル1つから Remotion、Three.js、Blender までの手順を紹介します。**

Claude Opus 5.5 の動画プロンプトは、モデルにコードを書かせ、そのコードが手元のマシンで動画をレンダリングする仕組みです。プロンプトをコピーするか、各制作者の作り方を読んでください。 すべての生成動画は GitHub ページ上でそのまま再生できます。

オンラインでの検索・絞り込み： [apiko.app/claude-opus-5-5-video-prompts](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=intro).

> [!NOTE]
> プロンプトは作成者が投稿した原文のまま掲載しているため、多くは英語です。タイトルと解説は私たちが執筆しました。すべての事例に作成者と元の投稿へのリンクを記載しています。

<a id="quick-start"></a>
## 🚀 クイックスタート

**ブラウザで使う：** 各事例の **APIKO で実行** リンクから [apiko.app](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=browser) の該当ページを開き、**使う** を押すと Claude Opus 5.5 プレイグラウンドにプロンプトが入力されます。

**API で使う：** [APIKO API キー](https://apiko.app/ja/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=api_key) を作成し、プロンプトを Messages API に送ります。Claude が返したコードを手元で実行して動画をレンダリングします。

```bash
export APIKO_API_KEY="your_key_here"

curl -s https://api.apiko.app/v1/messages \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "claude-opus-5-5",
  "max_tokens": 16000,
  "messages": [{
    "role": "user",
    "content": "Write one self-contained index.html that animates a paper boat crossing a lake at sunrise for 10 seconds at 1920x1080, plus the Playwright and FFmpeg commands that render it to boat.mp4."
  }]
}' | python3 -c 'import json,sys; print("".join(b.get("text","") for b in json.load(sys.stdin)["content"]))'
```

エンドポイント: `POST https://api.apiko.app/v1/messages` (プロンプトを送信)

<a id="how-to-write"></a>
## ✍️ Claude Opus 5.5 動画プロンプトの書き方

Claude が出力するのは動画ではなくコードです。そのコードを実行し、レンダラーがフレームを書き出し、FFmpeg がつなぎます。まず手段を決め、プロンプトで名指ししてください。

- **HTML ファイル1つ、ヘッドレスブラウザ、FFmpeg** · `HTML ファイル1つ + seek(t) + ヘッドレスブラウザ + FFmpeg + サイズ、fps、長さ` — これらのカードの標準的な手段です。すべてのスタイルを時間から計算する index.html を1つ作り、Playwright などのヘッドレスブラウザで1フレームずつ描画し、FFmpeg でつなぎます。Canvas、CSS、SVG のアニメーションに向いています。
- **Remotion または HyperFrames** · `フレームワーク名 + 長さ + 台本 + ブランドカラー + プロジェクトフォルダまたは URL` — React ベースの動画プロジェクトにしたい場合は Remotion か HyperFrames と書いてください。書かないとモデルは依存関係なしの HTML を選びます。サイトやプロジェクトフォルダを示し、素材をモデル自身に集めさせるカードもあります。
- **Three.js とシェーダー** · `シーン + カメラ + 配色 + 音源 + フレームの書き出し方法` — 3D アプリを使わずに 3D のルックを出すため、カードでは Three.js や WebGL シェーダーを指定し、全ピクセルをコードで計算させています。リアルタイム録画かオフラインのフレームレンダリングかも書いてください。
- **Blender Python** · `題材 + まず出典 + 再利用できるジェネレーター + レンダリングの長さ` — Blender のカードでは、モデルに先にデータやジェネレーターを作らせ、Blender Python でシーンを組み立てて短いショットをレンダリングします。ローカルに Blender のインストールが必要です。
- **毎回書くこと** · `長さ + 解像度 + フレームレート + フレームワーク + 自分で用意する素材` — 長さとサイズを書いたカードはその長さで仕上がり、書かなかったカードは7.6分の授業になりました。写真、音楽、クリップなど自分で用意する素材を伝え、プロンプトの中でそれを求めさせてください。

**Claude Opus 5.5 の作例からわかること**

- **1行プロンプトは環境の確認用** 15秒のショーリールの1文は何千回も実行され、結果はどれも似ています。レンダラーが動くかの確認に使い、そのあと自分のアイデアを書いてください。
- **形容詞より禁止リストと落とし穴** 長いプロンプトほど、弾むイージング、グロー、CSS トランジション、平面的な 3D フリップなど、やってはいけないことを列挙しています。どの禁止事項も失敗したレンダリングから生まれたものです。
- **本番前に1フレームを確認** ビート同期のテンプレートは、長いレンダリングの前にビートごとのフレームや数枚のフレームを確認し、問題があったときの数時間を節約しています。
- **長編は層に分ける** 5分以上のカードは、ナレーションのビート、ショットのタイミング、音の順に計画し、エージェントやレビューのラウンドを使っています。キャラクターアニメーションは見られる出来になるまで追加のラウンドが必要でした。
- **音楽と肖像の権利に注意** ライセンス曲やロイヤリティフリーの曲を使ったカードはその旨を書いています。他人の曲やファンオマージュを使ったカードもあるので、再利用する前に出典を読んでください。
- **作り方カードはプロンプトではなくメモ** 制作者がプロンプトを公開していない場合、カードではツールの組み合わせを私たちの言葉で説明し、応用できる一文で締めています。

<a id="menu"></a>
## 📑 目次

- [✨ モーショングラフィックス](#motion-graphics) (31)
  - [1行で作る15秒のモーションデザイナーのショーリール](#motion-graphics-01)
  - [使う技法をすべて挙げたショーリールの指示](#motion-graphics-02)
  - [1つの図形が12種類ほどの UI 状態に変形](#motion-graphics-03)
  - [リキッドグラスを使った基調講演風のローンチ映像](#motion-graphics-04)
  - [ビートに合わせたミニマルな製品ローンチ映像](#motion-graphics-05)
  - [本物の 3D で見せるモバイルゲームの報酬演出](#motion-graphics-06)
  - [純粋な Canvas で描くドット絵の魔法使いの詠唱](#motion-graphics-07)
  - [UI 変形テンプレートのカラフルなリミックス](#motion-graphics-08)
  - [ローファイ配信ループ向けのドット絵パリ夜景](#motion-graphics-09)
  - [直前の作業をマウスの動きごと動画で再現](#motion-graphics-10)
  - [穴埋め式の 24 秒ブランドショーリールテンプレート](#motion-graphics-11)
  - [サイケデリックで催眠的な 20 秒ショーリール](#motion-graphics-12)
  - [制作会社への応募設定で作らせる 15 秒ショーリール](#motion-graphics-13)
  - [フィナーレを何度でも再生できる光粒花火ショー](#motion-graphics-14)
  - [「AI っぽい四隅の枠と文字」を禁じた 10 秒自己紹介](#motion-graphics-15)
  - [尺指定なしの「代表作級」履歴書ショーリール](#motion-graphics-17)
  - [「憧れの職場向け」と指定した 15 秒ポートフォリオ動画](#motion-graphics-18)
  - [「Adobe が作ったような」未来感と細部を求める追撃指示](#motion-graphics-19)
  - [縦型モード指定の 15 秒履歴書ショーリール](#motion-graphics-20)
  - [追加制約なしの標準版 15 秒履歴書ショーリール](#motion-graphics-21)
  - [Blender MCPで童話ヒーローをパーツ構築](#motion-graphics-22)
  - [Apple 1984オマージュのOpus 5.5広告](#motion-graphics-23)
  - [RedSeed AI 1:1履歴書級ショーリール](#motion-graphics-24)
  - [事前知識だけで作るFlexprice 15秒映像](#motion-graphics-25)
  - [AIsa向け15秒ワンショットブランド映像](#motion-graphics-26)
  - [自己ダメ出しループ付きプロ仕様ショーリール](#motion-graphics-27)
  - [仕様書なしで生成したドット絵1v1カードゲーム](#motion-graphics-28)
  - [Nohands Labsの15秒全力モーション動画](#motion-graphics-29)
  - [実データ厳守のAllInvestView紹介動画](#motion-graphics-30)
  - [完全お任せ・45秒フリースタイル映像](#motion-graphics-31)
  - [エモーショナルな4:5アプリ紹介ムービー](#motion-graphics-32)
- [🚀 製品ローンチ](#product-launch) (33)
  - [推論スタートアップ向けのキレのあるローンチ動画](#product-launch-01)
  - [HyperFrames のレシピ：スキル、ショーリールの1行、自分のプロジェクト](#product-launch-02)
  - [使い回せる30秒のビジネス解説動画](#product-launch-03)
  - [プログラミング学習アプリのアラビア語縦型プロモ](#product-launch-04)
  - [公式サイトから生成した Kotlin のプロモ](#product-launch-05)
  - [3D プリント製 DIN レール用ケースのプロモアニメ](#product-launch-06)
  - [Remotion で作った Notion の列権限機能の予告編](#product-launch-07)
  - [20分足らずで HyperFrames で作った Shotbase のローンチ動画](#product-launch-08)
  - [プロンプト2つで作ったムードボードアプリ Cosmos のプロモ](#product-launch-09)
  - [デザイン判断を説明する UX ケーススタディのアニメーション](#product-launch-10)
  - [ショーリール風 40 秒の Distilbook 紹介動画](#product-launch-11)
  - [Web 素材を拾って作る SaaS ローンチ動画](#product-launch-12)
  - [パーツが集まって現れる TypingMind ロゴリビール](#product-launch-13)
  - [コードベース全体を読んで作る Wrapscribe 紹介動画](#product-launch-14)
  - [Kody 30 秒プロモ：調査・制作・Dropbox 納品まで](#product-launch-15)
  - [サウンド付きの縦型 Lightspark ソーシャル紹介動画](#product-launch-16)
  - [製品 URL を渡して作る Presentify の 27 秒ローンチ動画](#product-launch-17)
  - [XML 構造化 120 BPM 単一シェイプ UI モーフテンプレート](#product-launch-18)
  - [Git ブランチの素材で作る Lovelee 子豚の 9:16 ティーザー](#product-launch-19)
  - [マスコットから地球の出へ連続変形する 28 秒の意識の流れ](#product-launch-20)
  - [ロゴと X ヘッダー画像で作る 15 秒アカウント紹介](#product-launch-21)
  - [月間 100 万訪問達成を伝える MotionSites AI ローンチ動画](#product-launch-22)
  - [シームレス2D UIモーフィング製品映像](#product-launch-23)
  - [ワンショット4K製品プロモ Stuff](#product-launch-24)
  - [アーカイブ映像×3Dボタンのブランド映画](#product-launch-25)
  - [20秒ハイテンポSaaS製品ローンチ映像](#product-launch-26)
  - [OSSブラウザスキルのGitHub看板動画](#product-launch-27)
  - [30秒・何度でも見たくなる製品解説動画](#product-launch-28)
  - [ブランド文脈を注入したQuetzal 15秒動画](#product-launch-29)
  - [Web挙動を解析して作る76秒Remotion映像](#product-launch-30)
  - [音も画も完全コード生成の2分『AIの歴史』](#product-launch-31)
  - [/bragスキルで1時間以内に作った81秒デモ](#product-launch-32)
  - [120 BPM GLSLオーブ駆動のUIコンセプト映像](#product-launch-33)
- [🧑‍🏫 解説](#explainer) (25)
  - [ナレーション付きの Manim による微分の授業](#explainer-01)
  - [12分の解説動画「Transformer とは何か」](#explainer-02)
  - [フレーム単位で描画する中国文明の壮大な年代記](#explainer-03)
  - [再帰を9種類の映像スタイルで解説](#explainer-04)
  - [写真1枚から作るネグローニのレシピ動画](#explainer-05)
  - [分解できるインタラクティブな Raptor 3 エンジン](#explainer-06)
  - [切り絵風の双子のパラドックス、Canvas で1,395フレーム](#explainer-07)
  - [オートエンコーダーを解説する 3Blue1Brown 風の動画](#explainer-08)
  - [すべて Remotion のコードで作った3分の AI の歴史](#explainer-09)
  - [エージェントが一晩で仕上げたブラックホールのレンズ効果ラボ](#explainer-10)
  - [トーク動画を右下丸型 PiP＋線画 B-roll の縦型に再構成](#explainer-13)
  - [LLM の入力・出力コンテキストウィンドウ図解アニメ](#explainer-14)
  - [端末操作からアクション撮影現場へ展開する機能解説](#explainer-15)
  - [Magnific＋Seedance による 30 秒の警官と泥棒コント](#explainer-16)
  - [色相環の中心を潜り抜けて学ぶ 8 つの配色調和](#explainer-17)
  - [ホワイト・ルシアンのレシピを 30 秒で描く HTML モーション](#explainer-18)
  - [スペイン語 3 つの質問で作る SEO vs GEO 解説アニメ](#explainer-19)
  - [Lemo-Opuscar 動画スキルの使い方を語るホワイトボード解説](#explainer-20)
  - [本物のランダムウォークを動かす 60 秒・光子の旅解説](#explainer-21)
  - [トーク番組の隙間を埋める HyperFrames 全画面インサート 35〜50 連発](#explainer-22)
  - [Figma連携の3D物理バッジ解放UIモーション](#explainer-23)
  - [仕様書なし・一言で作る15秒ショーリール](#explainer-24)
  - [プロシージャル物理宇宙コロニーゲーム](#explainer-25)
  - [時間関数で組むフレーム精度ループ動画](#explainer-26)
  - [初訪問者向け54秒ワンショット企業解説動画](#explainer-27)
- [🗂️ 絵コンテから動画へ](#storyboard-to-video) (4)
  - [ヴィンテージコラージュの世界を進む無限ズーム](#storyboard-to-video-01)
  - [Krea MCP 経由で10分で作った短編映画](#storyboard-to-video-02)
  - [縦型のレビューショート：図解、TTS 音声、Seedance のオープニング](#storyboard-to-video-03)
  - [8ステージの攻城ゲームと60秒の予告編](#storyboard-to-video-04)
- [🎵 ミュージックビデオ](#music-video) (18)
  - [12時間の自律実行で作った MV「Claude Pop」](#music-video-01)
  - [C/C++ と OpenGL で作る1990年代のデモシーン作品](#music-video-02)
  - [p5.brush と並列エージェントで描いた MV](#music-video-03)
  - [同じ指示を Midjourney とムードボードで再実行](#music-video-04)
  - [エージェント群が作った縦型 MV「Stroke of a Pen」](#music-video-05)
  - [p5.brush で作る中秋の切り絵コラージュ短編](#music-video-06)
  - [履歴書用ショーリールの 1 行指示（実尺 32 秒）](#music-video-07)
  - [120 BPM ストリートポスター風キネティックバンパー](#music-video-08)
  - [15 秒の日本語キネティック・タイポグラフィ MV](#music-video-09)
  - [20 ページの 3D スケッチブックとコード合成フェルトピアノ](#music-video-10)
  - [シンセ禁止・自作ピアノ曲付きの 90 秒ショーリール](#music-video-12)
  - [NumPy ビート検出＆承認ゲート付きモノクロ UI モーフ](#music-video-15)
  - [『ノクターン』：石造りの高架橋を渡るハイランド夜行列車](#music-video-16)
  - [かわいいキャラで学ぶ Remotion 製 40 秒 LLM 仕組み解説](#music-video-17)
  - [K-pop のテンポで AI ミームと Seedance 2.5 を混ぜた 20 秒 MV](#music-video-18)
  - [オッペンハイマー風自作楽曲 Distilbook紹介](#music-video-19)
  - [自作楽曲シンクのmyfolio.soイントロ映像](#music-video-20)
  - [102秒Remotion製DevRelポートフォリオ](#music-video-21)
- [🎞️ 短編映画](#short-film) (17)
  - [アメリカ史250年を描く2分のサンドアニメーション](#short-film-01)
  - [自作 GPU レイマーチャーで描く自転車に乗るペリカン](#short-film-02)
  - [WebGL2 シェーダー1つで描く中秋の滕王閣](#short-film-03)
  - [Three.js で描く『紅の豚』風の夕暮れの空中戦](#short-film-04)
  - [1805年12月2日のアウステルリッツ：コードで作る5分の映画](#short-film-05)
  - [『労山道士』をローポリ 3D で再話](#short-film-06)
  - [純粋な Canvas で描く 160x90 ドット絵スペースランナー](#short-film-07)
  - [最大 15 エージェントで挑む音声付き 2D 物語アニメ](#short-film-08)
  - [「自分についての映画」のオープニングクレジット](#short-film-09)
  - [1 人で作る反転ショートドラマ企画＆編集コーチング](#short-film-10)
  - [グランド・ブダペスト・ホテル風の車窓を流れる四季](#short-film-11)
  - [インドネシアの 81 年を 59 秒で辿る線画アニメ](#short-film-12)
  - [純粋な HTML・CSS・JS だけで作る 60 秒の詳細シーンアニメ](#short-film-13)
  - [純粋な Canvas で作る 28 秒のちぎり絵コラージュ短編](#short-film-15)
  - [縦型切り絵影絵アニメ：「家らしく感じさせるものは何か」](#short-film-16)
  - [セリフなしの JS 短編：少女だけが AI に「何が好き？」と尋ねる](#short-film-17)
  - [セリフなしで音響が物語の半分を語る 45 秒短編](#short-film-18)
- [🧊 3D・Blender](#3d-blender) (17)
  - [1906年の前日、サンフランシスコの Market Street](#3d-blender-01)
  - [同じ手続き型 Blender ショット：Opus 5.5 と GPT-6 Astra の比較](#3d-blender-02)
  - [40回の自己批評を重ねた GPU 流体シミュレーションの焚き火](#3d-blender-04)
  - [15分で風車をモデリング、リギング、アニメーション](#3d-blender-06)
  - [『雨の駅』：Python + FFmpeg 自作 2.5D コンポジット短編](#3d-blender-08)
  - [カンフー・パンダ風マスコット修行モンタージュ](#3d-blender-10)
  - [光の粒と流線で描くサンタモニカ海岸の 1 日](#3d-blender-11)
  - [Three.js 単一 HTML で再現するゲームの 3D メニュー背景](#3d-blender-13)
  - [Three.js 単一 HTML で築くインタラクティブな中世の城](#3d-blender-14)
  - [Three.js 単一 HTML で描くボクセルサッカーのゴールシーン](#3d-blender-15)
  - [Blender で組むヒンデンブルク号と 90 秒の事故再現](#3d-blender-16)
  - [外部アセットゼロのBlender嵐の灯台](#3d-blender-17)
  - [Three.jsで『紅の豚』夕暮れ海上空戦を再現](#3d-blender-18)
  - [ゴッホ『星月夜』を歩く猫探し3Dゲーム](#3d-blender-19)
  - [詩を映像化した逆さ世界のThree.js雪球](#3d-blender-20)
  - [Three.js黄昏のボクセル崖都市・重慶](#3d-blender-21)
  - [200KBコード生成の月夜運河ゲーム『CatWalk』](#3d-blender-22)
- [✂️ 動画編集](#video-editing) (14)
  - [撮って出しのトーキングヘッド映像をテンポよく編集](#video-editing-01)
  - [生成クリップで After Effects を操作する Opus 5.5](#video-editing-02)
  - [DaVinci Resolve で編集した YouTube 動画1本](#video-editing-03)
  - [Grok で生成したダンス動画を Opus 5.5 が再編集](#video-editing-04)
  - [Opus が自分で作ったゲームをプレイしてハイライトを編集](#video-editing-05)
  - [11万個の物体を扱う WebGPU 物理ソルバーのデモリール](#video-editing-06)
  - [構成要素を指定した 15 秒の履歴書ショーリール](#video-editing-08)
  - [Open Edit で無音とフィラーを削った高速 SNS 編集](#video-editing-09)
  - [コードだけで描くマスコットのコロンビア旅モンタージュ](#video-editing-10)
  - [中秋の縦型ショートを編集するマスコットの一鏡到底](#video-editing-11)
  - [Playwright＋FFmpeg による時間駆動 HTML 動画パイプライン](#video-editing-12)
  - [コード生成で振り返る 90 秒の LLM 研究史モンタージュ](#video-editing-14)
  - [スローフェード禁止、Playwright＋FFmpeg 直行のショーリール](#video-editing-15)
  - [コード描画のレトロカートゥーン物語生成](#video-editing-16)
- [❓ よくある質問](#faq)
- [🔗 関連リンク](#related)

<a id="motion-graphics"></a>
## ✨ モーショングラフィックス

> HTML、Canvas、シェーダーで1フレームずつ描いたショーリール、UI の変形、ローンチ映像です。 · 31 件

<a id="motion-graphics-01"></a>
### 1. 1行で作る15秒のモーションデザイナーのショーリール

作成者 [@stephanlivera](https://x.com/stephanlivera) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-01#motion-graphics-01)** · [元の投稿](https://x.com/stephanlivera/status/2103315922098470926)

effort を max にした1文だけのプロンプトです。試すのはアイデアではなく、レンダリング環境が動くかどうかです。

https://github.com/user-attachments/assets/4fa680de-c11d-444d-adba-ba7b3d083de2

**プロンプト:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-02"></a>
### 2. 使う技法をすべて挙げたショーリールの指示

作成者 [@lukasersil](https://x.com/lukasersil) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-02#motion-graphics-02)** · [元の投稿](https://x.com/lukasersil/status/2103742861971726495)

タイポグラフィ、パーティクル、マスク、流体といった技法を列挙し、15秒の1本で 2D、3D、シェーダーを横断させます。

https://github.com/user-attachments/assets/6350570e-d7cf-4ce7-86f4-aa27c9d40cbb

**プロンプト:**

```text
Create a bold, dynamic 15-second motion graphics showreel that feels like the ultimate portfolio piece of an exceptionally talented motion designer. Showcase a wide range of advanced techniques: kinetic typography, smooth transitions, 2D and 3D animation, abstract geometry, fluid simulations, particles, distortion, creative masking, compositing, lighting, depth, and seamless camera movement. Keep the pacing fast, confident, and visually surprising, with every shot transitioning naturally into the next. Make it feel meticulously art-directed rather than like a random collection of effects. Push the creativity, polish, timing, and visual impact as far as possible. This should feel like the opening reel that gets a motion designer hired.
```

<a id="motion-graphics-03"></a>
### 3. 1つの図形が12種類ほどの UI 状態に変形

作成者 [@twoclipping](https://x.com/twoclipping) · 14 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-03#motion-graphics-03)** · [元の投稿](https://x.com/twoclipping/status/2103273003555402193)

ビートのグリッドを固定し、ありがちな破綻を禁止したうえで、時間駆動の seek(t)、スプリング、ループする最終フレームという作り方を示します。

https://github.com/user-attachments/assets/b411c3df-917a-4fbe-8531-eb0ae334998e

**プロンプト:**

```text
<inputs>
Ask me for: 8 to 12 UI states I want the shape to become (e.g. button, loader, player, slider, toggle, tabs, chart, command palette, toast), pure black and white or one accent color, and a royalty-free song around 120 BPM (e.g. Mixkit, free for commercial use).
</inputs>
<direction>
Dribbble-level UI motion. One shape, never cut: every state is the same element morphing its size, radius and color while its content swaps with a short blur. A cursor drives every change with real clicks and drags. Light warm-gray canvas, black and white components, one clean UI font (Geist). Springs everywhere, a tiny overshoot at most. The camera zooms so each state fills the frame. The last frame is the first frame, so it loops.
Banned: bouncy easing, particle bursts, glows, gradients on UI chrome, mismatched icon strokes, dead time, anything that looks like a template.
</direction>
<structure>
120 BPM, 7 bars, something happens on every beat.
Button → loader → check → dynamic island → music player with a play/pause morph → scrub the progress bar → it becomes a volume slider that stretches when dragged past max → a toggle flips on the beat → the knob becomes a liquid tab indicator → the tabs open into a chart that draws itself, with a tooltip on hover → it collapses into ⌘K → type to filter → enter → toast → back to the button.
</structure>
<build>
1. One HTML file, square 1440x1440. Every style is computed from time inside seek(t): no CSS transitions, no timers, no state carried between frames.
2. Springs are closed-form step responses. A value that changes target many times is the sum of one spring per change, so it stays a pure function of time.
3. The tab indicator's two edges ride different springs, so the leading edge stretches ahead of the trailing one. Same trick for the toggle knob.
4. Drags are direct manipulation: while the cursor is held, the value is computed from its position. On release it springs back from wherever it was.
5. Analyze the song with numpy for the beat grid and start on a downbeat. Place every UI sound by its measured peak.
6. Render with Playwright: 4 subframes per frame, blended with ffmpeg tmix for motion blur at 60fps.
7. Render one frame per beat before the full render. Fix anything off the grid, cramped or hard to read.
</build>
<gotchas>
Never put will-change on anything the camera scales or the text renders blurry. Text that swaps inside a morphing container needs its own enter and exit timing or it overlaps. Make the last frame identical to the first, cursor position and speed included, or the loop stutters.
</gotchas>
<start>
Ask me for the inputs, then show me the state list on the beat grid before you write any code.
</start>
```

<a id="motion-graphics-04"></a>
### 4. リキッドグラスを使った基調講演風のローンチ映像

作成者 [@twoclipping](https://x.com/twoclipping) · 29 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-04#motion-graphics-04)** · [元の投稿](https://x.com/twoclipping/status/2103835273813496100)

5,000字の演出指示で、まず写真と音源を求め、計測した音同期で一続きの1テイクに固定します。

https://github.com/user-attachments/assets/e7bde3a8-cfea-4093-9763-8269b63eb47a

**プロンプト:**

```text
<inputs>
Ask me for: a one-word brand name for the wordmark (a verb works best), 9 to 12 high-res photos, a royalty-free song around 120 BPM with a drop and a quiet breakdown (Mixkit, free for commercial use), and a free stock clip of a plain wall with moving plant shadows (Pexels).
</inputs>
<direction>
An Apple-keynote launch film, 2D only, one continuous take. Every scene is made out of the previous one: nothing fades, blurs or cuts. Objects change shape instead: text rises out of a mask line, icons pop from zero on a spring, bars draw across, pages push, and a black shape floods the whole frame and contracts into the next scene. Warm off-white canvas, black UI, iOS 26 liquid glass over the photos. Archivo (wdth 125, weight 800) for the wordmark, Geist for UI. A cursor drives every change with real clicks, drags and long-presses. The camera zooms screen-studio style so each moment fills the square, and the cursor scales with it.
Banned: crossfades, blur-ins, brightness "developing", 3D flips, particles, glows, holds longer than 1s, anything that looks like a template.
</direction>
<structure>
120 BPM, 54 beats, something happens on every beat.
Open: the wordmark squeezes into its own period like an accordion, the dot grows into a black pill, a label rises inside it. Click: six iris blades close over the label and snap open onto a photo. The circle becomes a square, shrinks, the grid unfolds from behind it like a paper map (center, plus, corners), reflows into a bento, and a click zooms into one tile, landing exactly on the drop.
Glass: a glass word pops in letter by letter, melts into a droplet that stretches into a glass toolbar. The adjust icon turns it into a slider. Dragging relights the photo from day to golden hour (two aligned shots), and the knob turns into a glass lens while held. It lifts into a glass orb, the next photo opens inside it as a circle, and the orb expands into a lock screen: glass clock digits, date, and a home bar that stretches into a glass music player.
Stage: the lock screen pulls back into a phone (the bezel grows out of the screen edge). The Dynamic Island stretches like liquid, pinches off, flies over and grows into a Mac window that rolls up like a blind. Long-press the wallpaper, drag it onto a Safari tab, the page pushes in, drop it and it becomes the hero of a landing page. Scroll: the hero morphs into a framed print on a product card, with the mat and molding growing out of the photo's edge. Pick a frame color (it paints across) and a size, then the nav button flies down into "Order print".
Order: one black shape keeps morphing: Ordered ✓ → Printing % → On its way (a van on a route) → Delivered ✓.
Wall: the delivered circle floods the frame edge to edge, holds black for a beat, and contracts into the framed print hanging on the real wall footage. The same iris opens onto the print, closes again, the frame floods the screen and contracts into the pill → the dot → the letters spring back out, landing on the beat return. Last frame = first frame.
</structure>
<build>
1. One HTML file, square 1440x1440. Every style is computed from time inside an async seek(t): no CSS transitions, no timers, no state between frames.
2. Springs are closed-form step responses. A value with many targets is the sum of one spring per change, so it stays a pure function of time.
3. Liquid glass: each glass element holds its own clone of the scene behind it, filtered with an SVG feImage displacement map (a rounded-rect distance field) through three feDisplacementMaps at slightly different scales for chromatic edges, plus a rim light. Glass letters: a canvas distance field per glyph gives the map, mask and highlights.
4. Goo: blur + alpha threshold, then composite the source atop it so the glass stays sharp inside.
5. Iris: 6 blades around a hexagonal aperture. Each blade is its two vertices, both edge extensions and the SHORT arc between them.
6. Wordmark squeeze: every letter moves toward the dot by the same factor and its drawn width follows (narrow the wdth axis, scale the rest), so the letters stay touching.
7. Footage: re-encode all-intra (ffmpeg -g 1), load it as a blob URL, await 'seeked' before drawing each frame.
8. Sound: a downloaded SFX for every event (Mixkit), never synthesized, each placed by its measured peak. The song starts on a downbeat: the zoom lands on the drop, the wall sits in the breakdown, the wordmark returns with the beat. Loudnorm to -14 LUFS.
9. Render with Playwright: 4 subframes per frame blended with ffmpeg tmix, 60fps. Check one frame per beat, then scan for single-frame pops (frame-difference spikes 3x their neighbours).
</build>
<gotchas>
backdrop-filter: url() misreads displacement maps in Chromium, so clone the scene instead. A flood must overscale past the corners and take about 0.3s, or half the screen changes in one frame. A child with visibility: visible shows through a hidden parent, so use inherit. Text that swaps inside a morphing shape needs its own mask. python http.server can't range-seek video, so use the blob URL.
</gotchas>
<start>
Ask me for the inputs, then show me the beat map and 4 stills (open, glass, stage, wall) before you write the full film.
</start>
```

<a id="motion-graphics-05"></a>
### 5. ビートに合わせたミニマルな製品ローンチ映像

作成者 [@twoclipping](https://x.com/twoclipping) · 20 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-05#motion-graphics-05)** · [元の投稿](https://x.com/twoclipping/status/2102554209166000267)

1ショットに1アイデア、アクセントカラー1色、フォント1種。手持ちの縦型クリップを壁面に流して見せます。

https://github.com/user-attachments/assets/0676b75d-adf7-4702-b3af-b72e6517a359

**プロンプト:**

```text
<inputs>
Ask me for: the product name and a one-line promise, 3 to 5 UI moments to show, one accent color, 10 to 20 real vertical clips I own, and a royalty-free song with a clear drop (e.g. Mixkit, free for commercial use).
</inputs>
<direction>
High-end minimal. One idea per shot, lots of empty space, one accent color, one clean sans (Geist or Inter) with tight tracking. Masked type reveals, match cuts, one smooth camera language. Real footage only, never placeholder cards. No full stops in on-screen text.
Banned: shockwave rings, particle bursts, RGB split, camera shake, lens flares, neon glows, grid floors, flashing backgrounds, bouncy easing.
</direction>
<structure>
10 bars at 120 BPM, 2 seconds each.
Bar 1: the hook lands word by word on the beats.
Bar 2: one hook word morphs into the product UI. A cursor types and clicks.
The drop: a circle opens out of the button into a dark scene.
Then one move per bar: a wall of real clips with a scan line and 3 winners, the key output as big type, a 3D carousel of real videos with floor reflections and a motion-blurred whip onto one hero clip, the hero in a phone next to a panel that flips into results, big stats on push cuts, a 3-word ticker, a logo reveal, a fade to black.
</structure>
<build>
1. One HTML file at 1920x1080. Every style is computed from time inside window.seek(t): no CSS animations, no timers, no state between frames.
2. Real video: extract clips to 30fps JPEG sequences with ffmpeg and swap img sources per frame. seek awaits the image decodes.
3. Analyze the song with numpy: tempo, beat grid, energy per bar, the drop. Calibrate the grid to the real kick hits. Every cut sits on a downbeat, every UI hit on a beat.
4. Render with Playwright: 3 subframes per frame at t minus, at, and plus 1/240s, then blend with ffmpeg tmix for real motion blur at 60fps.
5. Place each sound effect so its measured peak, not its file start, lands on the event. Keep the effects quiet under the music. Loudnorm to -14 LUFS.
6. Probe 20 or more frames before the full render. Fix anything cluttered, overlapping or hard to read.
</build>
<gotchas>
Never set opacity or filter on a preserve-3d element, because it flattens and both faces show. Fade its wrapper instead. Measure element positions at runtime for match cuts. Only use music and sound effects whose license allows commercial use.
</gotchas>
<start>
Ask me for the inputs, then show me a storyboard with every timing on the beat grid before you write any code.
</start>
```

<a id="motion-graphics-06"></a>
### 6. 本物の 3D で見せるモバイルゲームの報酬演出

作成者 [@op7418](https://x.com/op7418) · 18 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-06#motion-graphics-06)** · [元の投稿](https://x.com/op7418/status/2104085484347818226)

ランク別の色、トゥーンシェードの 3D、長い禁止事項リストを備えた穴埋めテンプレートです。

https://github.com/user-attachments/assets/dcfa9d92-a889-4c60-9a6c-8391d0438307

**プロンプト:**

```text
帮我做一个原创的手游「高光时刻」动效：[主体，例如：开宝箱 / 段位晋升 / 成就解锁 / Boss 掉落 / 角色升级]。
做成一个可以直接打开的单文件网页（HTML + CSS + JS），点一下就能完整播放，效果对标商业手游的结算 / 奖励演出。
【世界观与风格】
- 原创美术，不要模仿任何现有游戏的 IP、角色或 Logo。
- 卡通手游风：高饱和配色，统一的深色描边（例如 #1A1033），圆润厚重的造型。
- 配色随等级升级：[等级阶梯，例如：普通绿 → 稀有蓝 → 史诗紫 → 传说金]。每升一级都要切换主色、光效颜色和背景色调。
- 标题用圆胖的游戏字体（如 Titan One / Lilita One），描黑边，加投影；文字逐字「砸」进画面，带回弹。
【主体物：做成真 3D】
- 用 Three.js 建模，不要用平面 SVG 贴图。要有厚度、倒角，以及符合主体的结构细节（木板缝、铆钉、包边、宝石切面、锁扣等）；木板缝这类细节用真实几何体拼出来，不要贴黑线条。
- 着色用卡通分阶（MeshToonMaterial 加 3～4 阶的渐变贴图），配三种灯光：主光、天光、等级色的轮廓光。
- 描边用后期边缘检测：渲染法线图 + 深度图，再用着色器画线。外轮廓粗、零件交界细，粗细全程一致；另外做 1.5 倍超采样和多重采样抗锯齿。
不要用「放大一圈的黑色背面」那种描边，那样粗细不均、转角会断。
深度判断的阈值要放宽，接缝主要靠法线判断，否则斜着看的表面会冒出细碎斜纹。
- 活动部件要真实运动，比如箱盖绕铰链翻开、奖章绕竖轴旋转。
- 待机时主体缓慢左右转动，让人看到侧面和厚度，同时轻微上下浮动；脚下要有随高度变化的柔和投影。
【如果画面里有 2D 插画（卡面、奖励图标、角色）】
- 三层卡通着色：底色、成块的阴影色、高光色，不要只用一层渐变。
- 线条分粗细：外轮廓粗，内部结构线细。
- 每个角色或物件要有自己的表情和姿态，不要所有东西共用同一张脸。
- 脚下画投影，让主体「站」在画面里；背景按属性区分图案，不要全用同一套放射线。
【演出节奏：五个阶段，缺一不可】
1. 预备：主体待机浮动，每隔几秒抖一下提示可以点击，底部显示「点击」提示。
2. 升级：每点一次，主体跳起、在空中转一圈、落地时压扁再回弹；同时切换到下一等级的颜色，闪一下光，冒一圈粒子，标题更新。
3. 蓄力（约 1 秒）：主体越抖越剧烈，缝隙透出光，四周粒子往中心吸，音效音调持续上升；最后一刻猛地压扁。
4. 爆发：从爆点向外扩散的泛光闪白、屏幕震动、镜头往前一推、多层冲击波、细长流光迸射、闪光星点、金币和宝石（带旋转）。高等级的爆发要明显更强。彩带只在最高潮用一次，不要满屏彩带。
5. 揭晓与结算：
- 奖励卡片从主体里沿弧线飞出，落位时带超调和晃动收尾，数字滚动计数。
- 稀有物品带彩虹流光边框和「NEW!」角标。
- 点击领取后，金币和宝石沿贝塞尔曲线飞进右上角的余额，每到一个余额就跳一下。
【揭晓舞台：让主角独占画面】
- 最高稀有度揭晓时，其他元素收起或淡出，背后换成一层干净的渐变幕布加缓慢旋转的柔光，不要让主角压在杂乱的背景上。
- 幕布出现时，把场景里的其他 3D 物件隐藏掉，否则后期描边会把它们的轮廓线画在幕布上。
- 主角的外发光要放在主体背后，只从边缘溢出，不能盖在主体前面把它糊成一片白。
- 可以加一圈围绕主角盘旋的星尘拖尾，但轨道必须完整在主角轮廓外侧，不能从主体正面扫过。
【光效：必须柔和，不能有硬边】
- 背景光芒：用带渐变过渡的 conic-gradient，不要一刀切的色块边缘；叠 2～3 层不同密度、不同转速的光。
- 光柱：由 5～7 道带模糊的光束呈扇形散开，亮度各自轻微闪动；根部加一团柔光核心，光里有光尘缓慢上飘。
- 闪白：从爆点向外的径向泛光（mix-blend-mode: screen），强度不超过 0.8，不要整屏纯白过曝。
- 粒子：每个火花都带一圈低透明度的外晕；冲击波用三层描边（宽而淡、中等、细而亮）。
【材质与界面】
- 边框、名牌、按钮要有材质感：金属拉丝渐变、左上亮右下暗的倒角光、内阴影；按稀有度换镶嵌件（钢铆钉 → 银框宝石 → 金框钻石加小王冠）。
- 小卡片上不要塞小字数值；详细数值放到揭晓时的信息面板里，面板里的数字滚动上涨，并弹出「▲+数值」。
- 画在 Canvas 上的贴图，分辨率至少是屏幕上最大显示尺寸的 1.5 倍，否则放大时会发虚。
【动画原则】
- 用 GSAP 时间线编排。所有动作都要有挤压拉伸、超调和弹性回弹，不要匀速。
- 粒子系统用 Canvas 2D 自己写：重力、阻力、生命周期、叠加混合，以及「吸入」「曲线飞行」「环绕」三种运动。
- 不要用 CSS 3D 透视去翻转大尺寸元素，放大加侧翻时会被投影成铺满屏幕的平面，3D 翻转一律放在 WebGL 里做。
- 所有「抖动」「呼吸」类的循环补间，在状态切换时要先取消再归零，避免它比停止指令晚一帧结束，又把值设回去。
【音效】
- 全部用 Web Audio 实时合成，不用音频文件：跳起、落地、升级和弦、蓄力上升音、爆炸低频加噪声、弹出音、计数滴答、金币叮当、胜利号角。
- 第一次点击时才初始化音频；右上角放静音开关。
【界面与工程】
- 顶部 HUD：模式切换、金币和宝石余额、静音按钮。
- 手机宽度也要能用；遵守「减少动态效果」设置（关闭震屏，减少粒子）。
- 动画状态机要严谨：动画播放中忽略点击，不能出现点击被吞或状态错乱。
- 目标 60fps。第一次打开时就是完整的待机画面，不能是空白。
【交付前自检】
在蓄力、爆发、揭晓、结算这几个时刻各截一张图，逐张检查：
- 主角有没有被光晕、粒子或文字挡住？
- 有没有过曝成一片白？
- 背景是否杂乱，有没有穿帮的描边线？
- 小字是否能看清？
- 结算后是否还有东西在不该动的时候继续抖动？
最后告诉我：每个阶段的时长，以及哪些参数可以调整演出强度。
```

<a id="motion-graphics-07"></a>
### 7. 純粋な Canvas で描くドット絵の魔法使いの詠唱

作成者 [@majidmanzarpour](https://x.com/majidmanzarpour) · 11 秒 · 5:4 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-07#motion-graphics-07)** · [元の投稿](https://x.com/majidmanzarpour/status/2102476258948927543)

論理解像度、パレット、ステートマシン、パーティクルプールを固定し、スプライトのコードを整理された状態に保ちます。

https://github.com/user-attachments/assets/1d707e18-89ad-4c80-ac4a-4aa6c3538f39

**プロンプト:**

```text
Create a single self-contained HTML file that renders an animated pixel art wizard casting a spell, using vanilla JavaScript and Canvas 2D. No external assets, libraries, or network requests.
RENDERING
- Draw everything to an offscreen canvas at a fixed logical resolution of 128x96, then blit to a fullscreen display canvas scaled by the largest integer factor that fits the window, centered, with imageSmoothingEnabled = false and CSS image-rendering: pixelated.
- All drawing snaps to integer coordinates on the logical canvas. No sub-pixel positions, anti-aliasing, gradients, or shadowBlur.
- Fixed palette of ~24 hex colors: deep blues/purples for night sky, warm robe tones, 3-4 bright magic colors. Every pixel comes from this palette.
CHARACTER
- Build the wizard procedurally from filled rects and pixel runs, ~24x32 logical pixels: pointed hat with a bend, long beard, two-shade robe with darker outline, staff with a gem at the tip.
- Parameterize the pose (staff angle, arm raise, head tilt, robe sway). Animate parameters smoothly, then quantize to the pixel grid each frame so motion reads at an 8-12 fps pixel animation feel even though the loop runs at 60fps.
ANIMATION
- Looping state machine: IDLE (2-frame bob, beard sway) -> CHARGE (staff raises, gem flickers, sparks spiral inward) -> CAST (bright burst, projectile fires across the scene, 1-2 pixel screen shake) -> RECOVER (settle back). Ease pose parameters between keyframes.
- Pooled allocation-free particle system: preallocate and reuse. Sparks orbit the gem during CHARGE, explode outward on CAST, each particle stepping its palette index from white to magic color to dark before despawn. Snap particle positions to the grid when drawing.
- Fixed 60hz timestep update with rAF rendering. Zero object allocation inside the loop.
SCENE
- Minimal background: dark sky, a few twinkling 1px stars, moon, stone floor line. Character silhouette must read clearly.
- Subtle 1px rim light on the wizard from the gem, brightening during CHARGE and CAST.
QUALITY BAR
- Crisp pixels at any window size, seamless loop, stable 60fps, readable silhouette. Should look like a polished 16-bit sprite animation, not vector shapes scaled down.
```

<a id="motion-graphics-08"></a>
### 8. UI 変形テンプレートのカラフルなリミックス

作成者 [@__morse](https://x.com/__morse) · 15 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-08#motion-graphics-08)** · [元の投稿](https://x.com/__morse/status/2103485566570369333)

同じテンプレートに色の要望を加えただけで、モデルがレンダリング手順を自分で選ぶ様子を作者が観察しています。

https://github.com/user-attachments/assets/73cf26b5-bb0b-4713-9aee-e90a580a2bc0

**作り方（プロンプト非公開）:**

作者は UI 変形のプロンプトを流用し、色をもっと豊かにするよう頼んだだけです。Claude はすべてを1つの index.html にまとめ、seek 関数を通じてヘッドレスの Playwright ウィンドウで1フレームずつ描画し、FFmpeg で MP4 に組み立てました。フレームワークを指定しないと、依存関係なしでコードを書きます。応用できる書き出し：「同じ指示で、もっとカラフルに。HTML ファイル1つのまま、FFmpeg で1フレームずつレンダリングして。」

<a id="motion-graphics-09"></a>
### 9. ローファイ配信ループ向けのドット絵パリ夜景

作成者 [@minosdevs](https://x.com/minosdevs) · 6 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-09#motion-graphics-09)** · [元の投稿](https://x.com/minosdevs/status/2103112945341251920)

単一 HTML と純粋な Canvas で 480x270 の雨のパリを描き、エッフェル塔や舞うユーロ紙幣、R キーでの 60fps 書き出しまで実装します。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-09#motion-graphics-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-09.webp" width="560" alt="ローファイ配信ループ向けのドット絵パリ夜景 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Fais-moi un diorama pixel-art animé de Paris la nuit, pour servir de fond en boucle à une vidéo lofi de 10 heures sur YouTube. Tout dans un seul fichier HTML (canvas + JavaScript, sans librairie).

AMBIANCE ET COULEURS
Joue à fond sur le contraste chaud / froid : une nuit pluvieuse bleu nuit et violette, avec des coins de lumière chaude. La tour Eiffel dorée, les fenêtres éclairées, les réverbères, un café.

LA SCÈNE (de l'arrière vers l'avant)
- Un ciel en dégradé tramé (dithering façon pixel art), une lune avec un halo, et plusieurs couches de nuages qui défilent lentement, éclairées par la lune au-dessus et par la ville en dessous.
- La tour Eiffel au centre, dorée, avec sa structure en treillis, ses 3 plateformes et son antenne. Son phare tourne et balaie le ciel. Elle scintille régulièrement (des points blancs qui clignotent partout), et une lumière rouge clignote tout en haut.
- Au fond, une ligne de toits parisiens avec des fenêtres qui s'allument et s'éteignent, le dôme doré des Invalides et le Sacré-Cœur blanc sur sa colline.
- Un quai avec des platanes et des réverbères.
- La Seine, avec les reflets de la tour et des lampadaires qui ondulent, de longues traînées de lumière dorée, des ronds de pluie sur l'eau, et un bateau-mouche éclairé qui traverse de temps en temps.
- À gauche, au premier plan, un immeuble haussmannien : toit en zinc mouillé, cheminée qui fume et crache des étincelles, un chat dans une lucarne qui bouge la queue, une fenêtre à la bougie qui vacille, une télé qui clignote en bleu, un balcon en fer forgé, un café avec un store rayé rouge et un néon « CAFÉ » qui grésille de temps en temps.
- À droite, un réverbère parisien avec un halo chaud, qui vacille parfois.
- Tout en bas, une balustrade en fer forgé avec des jardinières.

EFFETS
- De la pluie sur 3 profondeurs. Les gouttes deviennent orange quand elles passent dans une lumière, et elles éclaboussent sur les rebords, le store et la balustrade.
- DES BILLETS QUI TOMBENT DU CIEL : des billets de 100 €, 50 € et 20 €, sur plusieurs profondeurs. Ils virevoltent comme des feuilles (ils se balancent, pivotent, se retournent et brillent quand ils font face).
- De la fumée qui dérive avec le vent, des étincelles, des lumières qui vacillent, et 2 éclairs discrets dans les nuages par boucle.

TECHNIQUE (important)
- Le rendu interne est en 480×270, agrandi ×4 sans lissage (plus proche voisin), pour obtenir un 1920×1080 parfaitement net en plein écran.
- La boucle est PARFAITE et dure 4 minutes : chaque animation est une fonction du temps modulo 240 s (fréquences entières, particules déterministes), donc aucun saut au moment où ça reboucle.
- Touche R : enregistre exactement une boucle en 1920×1080, 60 fps, et télécharge le fichier vidéo (mp4 si possible, sinon webm).
- Touche S : capture PNG en 1080p. Touche F ou double-clic : plein écran. Le curseur se cache quand on ne bouge pas la souris.
- Optimise pour tenir 60 fps : sprites pré-rendus, halos en cache, et un canvas avec l'option willReadFrequently.
```

<a id="motion-graphics-10"></a>
### 10. 直前の作業をマウスの動きごと動画で再現

作成者 [@ehsanik](https://x.com/ehsanik) · 31 秒 · 2:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-10#motion-graphics-10)** · [元の投稿](https://x.com/ehsanik/status/2102885216692162993)

モデルが直前に行った操作と変更点を、マウスカーソルの動きまで含めて動画化させる追撃プロンプトです。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-10#motion-graphics-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-10.webp" width="560" alt="直前の作業をマウスの動きごと動画で再現 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Ok now can you make a video of exactly what you just did? Showing every mouse movement and changes?
```

<a id="motion-graphics-11"></a>
### 11. 穴埋め式の 24 秒ブランドショーリールテンプレート

作成者 [@Mr_Buzzoni](https://x.com/Mr_Buzzoni) · 24 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-11#motion-graphics-11)** · [元の投稿](https://x.com/Mr_Buzzoni/status/2103783134206566862)

ショーリール指示に尺・テーマ・ブランドカラーの括弧枠とカット同期サウンドを加えた汎用型です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-11#motion-graphics-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-11.webp" width="560" alt="穴埋め式の 24 秒ブランドショーリールテンプレート – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a dynamic [24]-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a resume. Go all out.

Only about [TOPIC]. Style: [BRAND COLORS], sound synced to the cuts.
```

<a id="motion-graphics-12"></a>
### 12. サイケデリックで催眠的な 20 秒ショーリール

作成者 [@monokern](https://x.com/monokern) · 20 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-12#motion-graphics-12)** · [元の投稿](https://x.com/monokern/status/2103563538828832979)

定番のショーリール指示に「サイケデリックで催眠的」という美学を指定した 20 秒の 1 行プロンプトです。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-12#motion-graphics-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-12.webp" width="560" alt="サイケデリックで催眠的な 20 秒ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 20-second motion graphics video that shows what an incredible motion designer you are, psychedelic and hypnotic. make it feel like a showreel piece. go all out.
```

<a id="motion-graphics-13"></a>
### 13. 制作会社への応募設定で作らせる 15 秒ショーリール

作成者 [@hanifproduktif](https://x.com/hanifproduktif) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-13#motion-graphics-13)** · [元の投稿](https://x.com/hanifproduktif/status/2103404901451829311)

エージェンシーの選考課題というロール設定で、15 秒のスキル紹介ショーリールを頼む短文プロンプトです。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-13#motion-graphics-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-13.webp" width="560" alt="制作会社への応募設定で作らせる 15 秒ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
You are applying as a motion designer in my agency. Make 15s video to showcase your skills and capabilities. Send me a showreel
```

<a id="motion-graphics-14"></a>
### 14. フィナーレを何度でも再生できる光粒花火ショー

作成者 [@FornYapayZeka](https://x.com/FornYapayZeka) · 38 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-14#motion-graphics-14)** · [元の投稿](https://x.com/FornYapayZeka/status/2102888241443795431)

単調な小花火を禁じ、奥行き・環境への照り返し・記憶に残るフィナーレとリプレイ機能まで求めたトルコ語指示です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-14#motion-graphics-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-14.webp" width="560" alt="フィナーレを何度でも再生できる光粒花火ショー – Claude Opus 5.5"></a>

**プロンプト:**

```text
Yapabileceğin en etkileyici havai fişek veya ışıklı parçacık gösterisini üret. Ortamı ve sanat yönünü sen seç. Tek tip küçük patlamaları çoğaltmak yerine ritmi, derinliği, ışığın çevreye etkisini ve unutulmaz bir final anını tasarla. Gösteri canlı çalışsın; kullanıcı finali tekrar oynatabilsin.

Yaratıcı seçimler senin: sahne, sanat yönü, kamera, mekanik, teknoloji ve etkileşimi önceden belirlenmiş sıradan kalıplara sıkıştırma. İlk akla gelen sıradan web demosuyla yetinme: önce kendi alanında birkaç fikri kısaca tart, videoda en güçlü görünecek özgün olanı seç, sonra onu çalışan bir ürüne dönüştür. Konuyu olduğundan kolay gösteren dekoratif taklit kabul edilmez. Sinematik ve estetik seçimler sonuçta görülsün.
```

<a id="motion-graphics-15"></a>
### 15. 「AI っぽい四隅の枠と文字」を禁じた 10 秒自己紹介

作成者 [@1littlecoder](https://x.com/1littlecoder) · 10 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-15#motion-graphics-15)** · [元の投稿](https://x.com/1littlecoder/status/2103587706999914649)

AI 生成だとバレやすい画面隅のフレームや注釈テキストを禁止し、10 秒で自身の表現力を示させるプロンプトです。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-15#motion-graphics-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-15.webp" width="560" alt="「AI っぽい四隅の枠と文字」を禁じた 10 秒自己紹介 – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 10-second motion graphics video that shows who are you as Opus 5.5 - be as creative and dynamic as possible. Avoid the frames and texts on the corners which are typical ai made giveaways!
```

<a id="motion-graphics-17"></a>
### 16. 尺指定なしの「代表作級」履歴書ショーリール

作成者 [@samuel_spitz](https://x.com/samuel_spitz) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-17#motion-graphics-17)** · [元の投稿](https://x.com/samuel_spitz/status/2103544855276503053)

15 秒の縛りを外し、一流デザイナーのポートフォリオの目玉作品として技術の粋を尽くさせる指示です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-17#motion-graphics-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-17.webp" width="560" alt="尺指定なしの「代表作級」履歴書ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a motion graphics video that feels like the centerpiece of a world-class designer’s showreel. Treat it as your résumé: showcase your full range, push the craft as far as possible. Go all out.
```

<a id="motion-graphics-18"></a>
### 17. 「憧れの職場向け」と指定した 15 秒ポートフォリオ動画

作成者 [@AIStockSavvy](https://x.com/AIStockSavvy) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-18#motion-graphics-18)** · [元の投稿](https://x.com/AIStockSavvy/status/2103482258774483320)

キレのあるタイミングと滑らかなトランジション、毎秒の見せ場を強調した短文のショーリール指示です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-18#motion-graphics-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-18.webp" width="560" alt="「憧れの職場向け」と指定した 15 秒ポートフォリオ動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a bold, dynamic 15-second motion graphics video that showcases your best motion design skills as if it’s the highlight of your portfolio for a dream job. Bring sharp timing, smooth transitions, and standout visuals. Push your creativity and make every second count.
```

<a id="motion-graphics-19"></a>
### 18. 「Adobe が作ったような」未来感と細部を求める追撃指示

作成者 [@kopert0x](https://x.com/kopert0x) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-19#motion-graphics-19)** · [元の投稿](https://x.com/kopert0x/status/2103872213812158914)

元の案に対し、驚くほど緻密で未来的なディテールへ一段引き上げさせる短いブラッシュアップ指示です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-19#motion-graphics-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-19.webp" width="560" alt="「Adobe が作ったような」未来感と細部を求める追撃指示 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make this even more insane and futuristic, with such intricate details that when I watch it, it feels like 'damn, what have they done, it's like we had Adobe do it
```

<a id="motion-graphics-20"></a>
### 19. 縦型モード指定の 15 秒履歴書ショーリール

作成者 [@ndhabarde11](https://x.com/ndhabarde11) · 15 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-20#motion-graphics-20)** · [元の投稿](https://x.com/ndhabarde11/status/2103832593355686104)

定番の 1 行ショーリール指示に「ポートレートモードで」と添えただけの 1080x1920 縦型版です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-20#motion-graphics-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-20.webp" width="320" alt="縦型モード指定の 15 秒履歴書ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 15-second motion graphics video in portrait mode that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-21"></a>
### 20. 追加制約なしの標準版 15 秒履歴書ショーリール

作成者 [@rendesr](https://x.com/rendesr) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-21#motion-graphics-21)** · [元の投稿](https://x.com/rendesr/status/2103395846578676116)

余計な条件を付けず 15 秒の履歴書ショーリールを頼み、1080p 横画面での素の実力を測る定番プロンプトです。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-21#motion-graphics-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-21.webp" width="560" alt="追加制約なしの標準版 15 秒履歴書ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a dynamic 15 second motion graphics video that shows off what an incredible motion designer you are. Imagine it's your showreel for a resume!
```

<a id="motion-graphics-22"></a>
### 21. Blender MCPで童話ヒーローをパーツ構築

作成者 [@rewind02](https://x.com/rewind02) · 4 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-22#motion-graphics-22)** · [元の投稿](https://x.com/rewind02/status/2119821740058546282)

Blender MCP経由で巻き毛や緑のチュニック、独立リグ付きの長スカーフまで部位ごとに組む3Dキャラクター。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-22#motion-graphics-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-22.webp" width="560" alt="Blender MCPで童話ヒーローをパーツ構築 – Claude Opus 5.5"></a>

**プロンプト:**

```text
build this hero part by part: curly hair, green tunic, belt, baggy trousers, boots, long scarf
```

<a id="motion-graphics-23"></a>
### 22. Apple 1984オマージュのOpus 5.5広告

作成者 [@1littlecoder](https://x.com/1littlecoder) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-23#motion-graphics-23)** · [元の投稿](https://x.com/1littlecoder/status/2103746736980378066)

Appleの1984CMに着想を得て、音量バランスまでコードで精密に調整し枠なしで描き切った30秒の純コード映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-23#motion-graphics-23"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-23.webp" width="560" alt="Apple 1984オマージュのOpus 5.5広告 – Claude Opus 5.5"></a>

**プロンプト:**

```text
create a 30 second ad for Opus 5.5 inspired by Apple 1984 ad, iykyk! avoid the border text or frames!
```

<a id="motion-graphics-24"></a>
### 23. RedSeed AI 1:1履歴書級ショーリール

作成者 [@en______ra](https://x.com/en______ra) · 16 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-24#motion-graphics-24)** · [元の投稿](https://x.com/en______ra/status/2104035188061986980)

「職務経歴書の代表作のように全力で」という単一指示から生成した、RedSeed AI向けの16秒正方形モーション動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-24#motion-graphics-24"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-24.webp" width="560" alt="RedSeed AI 1:1履歴書級ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 15-second motion graphics video for RedSeed AI (Replace with your Project) that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-25"></a>
### 24. 事前知識だけで作るFlexprice 15秒映像

作成者 [@sudeepsd_](https://x.com/sudeepsd_) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-25#motion-graphics-25)** · [元の投稿](https://x.com/sudeepsd_/status/2103776623548158453)

詳細な製品資料を渡さず、モデルが持つFlexpriceの知識だけで15秒の履歴書級モーショングラフィックスを生成。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-25#motion-graphics-25"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-25.webp" width="560" alt="事前知識だけで作るFlexprice 15秒映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 15-second motion graphics video of what you know about @tryflexprice that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="motion-graphics-26"></a>
### 25. AIsa向け15秒ワンショットブランド映像

作成者 [@0xfemyn](https://x.com/0xfemyn) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-26#motion-graphics-26)** · [元の投稿](https://x.com/0xfemyn/status/2103796337041137833)

短い単発プロンプトから一気に仕上げた、AIsaのキレのある15秒モーショングラフィックス映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-26#motion-graphics-26"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-26.webp" width="560" alt="AIsa向け15秒ワンショットブランド映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 15-second motion graphics video for AIsa. Go all out.”

one shot!

and it came back with THIS.

if you haven’t tried this yet, you’re late.
```

<a id="motion-graphics-27"></a>
### 26. 自己ダメ出しループ付きプロ仕様ショーリール

作成者 [@heyiammallik](https://x.com/heyiammallik) · 34 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-27#motion-graphics-27)** · [元の投稿](https://x.com/heyiammallik/status/2103837803587293397)

最新モーションと音響手法を調査し、プロ品質に届かなければ最初からやり直すよう指示した34秒ポートフォリオ映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-27#motion-graphics-27"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-27.webp" width="560" alt="自己ダメ出しループ付きプロ仕様ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
you are a pro motion designer. analyze my portfolio and make a ~30 second video from it. check what are the recent trending techniques used for motion and sound design. question your strategy and plan, if it doesn't feel like done by a pro designer, start over. every frame matters from the first frame to the final frame. go crazy
```

<a id="motion-graphics-28"></a>
### 27. 仕様書なしで生成したドット絵1v1カードゲーム

作成者 [@aisongman](https://x.com/aisongman) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-28#motion-graphics-28)** · [元の投稿](https://x.com/aisongman/status/2103763192971461057)

企画書もUI仕様もなしに、短いプロンプトだけでハースストーン風のドット絵対戦カードゲームを仕上げた15秒デモ。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-28#motion-graphics-28"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-28.webp" width="560" alt="仕様書なしで生成したドット絵1v1カードゲーム – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a 1-on-1 card game like Hearthstone.
Just make it. As best you can.
In pixel art style.”

That’s it !

No game design doc.
No detailed mechanics.
No UI spec.
It just built the game.

And yes — I open sourced the whole thing.
Play it + source code ↓
```

<a id="motion-graphics-29"></a>
### 28. Nohands Labsの15秒全力モーション動画

作成者 [@robvjourney](https://x.com/robvjourney) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-29#motion-graphics-29)** · [元の投稿](https://x.com/robvjourney/status/2103768390322237474)

nohandslabs.comのURLを渡し、ありったけの表現力でクールに仕上げた15秒のモーショングラフィックス映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-29#motion-graphics-29"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-29.webp" width="560" alt="Nohands Labsの15秒全力モーション動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Can you make a 15-second motion graphic video of https://nohandslabs.com? Go ALL OUT and make the most badass video you possibly can use everything you've got.
```

<a id="motion-graphics-30"></a>
### 29. 実データ厳守のAllInvestView紹介動画

作成者 [@rammanq](https://x.com/rammanq) · 42 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-30#motion-graphics-30)** · [元の投稿](https://x.com/rammanq/status/2103788796022034553)

画面上の数値すべてを実際の製品データのみに限定しつつ、ダイナミックな演出で魅力を伝える42秒の1:1動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-30#motion-graphics-30"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-30.webp" width="560" alt="実データ厳守のAllInvestView紹介動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a dynamic motion graphics video that shows what an incredible platform AllInvestView is. Go all out.
```

<a id="motion-graphics-31"></a>
### 30. 完全お任せ・45秒フリースタイル映像

作成者 [@nolkeeg](https://x.com/nolkeeg) · 45 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-31#motion-graphics-31)** · [元の投稿](https://x.com/nolkeeg/status/2103841917603635633)

テーマやデザイン様式を指定せずモデルの感性にすべて委ね、スライド風の退屈さを打破した45秒モーショングラフィックス。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-31#motion-graphics-31"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-31.webp" width="560" alt="完全お任せ・45秒フリースタイル映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Please do not reference any previous memories or skills. I've been seeing all of these motion graphics examples on X of people making cool videos with opus 5.5. So - I want you to just show off for me. You pick the design style, the look, subject etc. I just want to be extremely impressed by the motion graphic video that you create. I want you to destroy GPT 6 when it comes to motion graphics video - because astra just wants to give me a stupid glorified powerpoint presentation.
```

<a id="motion-graphics-32"></a>
### 31. エモーショナルな4:5アプリ紹介ムービー

作成者 [@marklaunches](https://x.com/marklaunches) · 44 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-32#motion-graphics-32)** · [元の投稿](https://x.com/marklaunches/status/2103811146411041046)

機能列挙ではなく「感情に響くものに」という短い指示から、物語性ある演出を引き出した44秒の4:5縦長動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=motion-graphics-32#motion-graphics-32"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/motion-graphics-32.webp" width="320" alt="エモーショナルな4:5アプリ紹介ムービー – Claude Opus 5.5"></a>

**プロンプト:**

```text
build me an incredible video for my app. make it emotional.
```

<a id="product-launch"></a>
## 🚀 製品ローンチ

> アプリや製品のプロモーション・予告編動画で、主に Remotion か HyperFrames で作られています。 · 33 件

<a id="product-launch-01"></a>
### 32. 推論スタートアップ向けのキレのあるローンチ動画

作成者 [@deedydas](https://x.com/deedydas) · 26 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-01#product-launch-01)** · [元の投稿](https://x.com/deedydas/status/2102787937482252537)

1行で製品の種類とトーンを伝え、場面、コピー、タイミングはモデルに任せます。

https://github.com/user-attachments/assets/e9c9bc7a-4785-4a78-8718-3ae61f5330e5

**プロンプト:**

```text
make a modern slick and punchy video for a modern startup that works on inference
```

<a id="product-launch-02"></a>
### 33. HyperFrames のレシピ：スキル、ショーリールの1行、自分のプロジェクト

作成者 [@thayto_dev](https://x.com/thayto_dev) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-02#product-launch-02)** · [元の投稿](https://x.com/thayto_dev/status/2104200591278739735)

ショーリールの1文を流用し、プロジェクトフォルダを示して実際の素材を取り込ませます。

https://github.com/user-attachments/assets/1f65db0e-ed59-4ab9-b074-bbc9b1435b29

**プロンプト:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="product-launch-03"></a>
### 34. 使い回せる30秒のビジネス解説動画

作成者 [@alex_prompter](https://x.com/alex_prompter) · 35 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-03#product-launch-03)** · [元の投稿](https://x.com/alex_prompter/status/2103499977632997524)

役割、長さ、シーン一覧、ブランドカラーを固定し、自分のビジネスを入れる括弧を1つだけ残します。

https://github.com/user-attachments/assets/fe995a4e-4904-45b8-93dd-4d12f7ceb41a

**プロンプト:**

```text
Adopt the role of an expert motion designer. Build a 30-second animated explainer for my business as a single HTML page. 5 scenes. The customer's problem, what I do, how it works in 3 steps, one proof point, and my name at the end. Bold text, smooth transitions, my brand colours. My business [DESCRIBE WHAT YOU SELL, WHO IT'S FOR AND YOUR COLOURS]
```

<a id="product-launch-04"></a>
### 35. プログラミング学習アプリのアラビア語縦型プロモ

作成者 [@YarHmm](https://x.com/YarHmm) · 56 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-04#product-launch-04)** · [元の投稿](https://x.com/YarHmm/status/2103505435802341449)

Remotion で作り、合成音声を付けた56秒の縦型プロモです。

https://github.com/user-attachments/assets/ea43a1ca-aa74-4686-b704-5217af2e46fa

**作り方（プロンプト非公開）:**

制作者は Opus 5.5 を medium〜high の effort で使い、約1時間半の対話で5時間の使用枠の約4分の1を消費しました。プレビューには Remotion を使い、ナレーションは Gemini の音声合成モデルで作っています。成果物は1080x1920、約56秒のクリップです。応用できる書き出し：「Remotion で私のアプリの55秒の縦型プロモを作って。1080x1920、差し替えられるナレーション原稿付きで。」

<a id="product-launch-05"></a>
### 36. 公式サイトから生成した Kotlin のプロモ

作成者 [@JetBrains](https://x.com/jetbrains) · 35 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-05#product-launch-05)** · [元の投稿](https://x.com/jetbrains/status/2102459650125754812)

サイトの URL と HyperFrames のスキルを渡すだけで、35秒のプロモができます。

https://github.com/user-attachments/assets/4384deb5-1edc-4ac4-872c-f446cbc2f0b9

**作り方（プロンプト非公開）:**

JetBrains のエンジニアが Claude Opus 5.5 に HyperFrames のスキルを与えて kotlinlang.org を示すと、モデルが自分で素材を集め、2560x1440で約35秒のプロモを作りました。投稿は JetBrains 自身のアカウントによるものなので、ベンチマークではなく事例紹介として見てください。応用できる書き出し：「HyperFrames のスキルを使い、この URL の製品の35秒のプロモ動画を作って。コピーと映像はサイトから取って。」

<a id="product-launch-06"></a>
### 37. 3D プリント製 DIN レール用ケースのプロモアニメ

作成者 [@VectorCrossProd](https://x.com/VectorCrossProd) · 10 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-06#product-launch-06)** · [元の投稿](https://x.com/VectorCrossProd/status/2104093497561436573)

モデルがケースを設計し、続けて10秒のプロモまで作りました。すべて Claude Code へのプロンプトだけです。

https://github.com/user-attachments/assets/8a7f67f6-f39c-4d14-9868-fc5ac3b860d6

**作り方（プロンプト非公開）:**

作者はまず Claude Code に既存の PCB 用の 3D プリント可能なケースを設計させ、印刷用の STL ファイルも出力させたうえで、同じ部品のプロモアニメを依頼しました。ケース、STL、1920x1080の10秒クリップまで、すべてプロンプトから生まれています。応用できる書き出し：「次に、このケースの10秒のプロモアニメを作って。1920x1080で、基板の周りに組み上がる様子を見せて。」

<a id="product-launch-07"></a>
### 38. Remotion で作った Notion の列権限機能の予告編

作成者 [@wustep](https://x.com/wustep) · 32 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-07#product-launch-07)** · [元の投稿](https://x.com/wustep/status/2104610435571884086)

承認まで2日間、33バージョンかかった製品予告編です。

https://github.com/user-attachments/assets/16b5489f-039a-490f-9419-d1fbf53ae8a8

**作り方（プロンプト非公開）:**

Notion の社員が週末に、xhigh の effort の Claude Opus 5.5 と Remotion で新機能の予告編を作りました。作者によると最終版まで33バージョンかかり、API の使用量もかなり多く、制作過程のドキュメントも公開しています。クリップは1920x1080で約32秒です。応用できる書き出し：「この機能の30秒の Remotion 予告編を作って。1バージョンずつレビューします。」

<a id="product-launch-08"></a>
### 39. 20分足らずで HyperFrames で作った Shotbase のローンチ動画

作成者 [@Miguel07Code](https://x.com/Miguel07Code) · 58 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-08#product-launch-08)** · [元の投稿](https://x.com/Miguel07Code/status/2102441708395041170)

実在のアプリのローンチ動画を、HyperFrames のスキルで一発生成しています。

https://github.com/user-attachments/assets/b7bff036-6b23-4ce6-8f8a-5cb2b04035d7

**作り方（プロンプト非公開）:**

作者によると、Claude Opus 5.5 は HyperFrames フレームワークを使い、Shotbase アプリのローンチ動画を20分足らずで一発で仕上げました。クリップは1920x1080で約58秒です。プロンプトはここには転載していません。応用できる書き出し：「HyperFrames で私のアプリの55秒のローンチ動画を作って。機能一覧とキャッチコピーは下のとおり。」

<a id="product-launch-09"></a>
### 40. プロンプト2つで作ったムードボードアプリ Cosmos のプロモ

作成者 [@kaolti](https://x.com/kaolti) · 40 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-09#product-launch-09)** · [元の投稿](https://x.com/kaolti/status/2103481296018092204)

視覚的な参照なしで、2つのプロンプトから HyperFrames で作った40秒のプロモです。

https://github.com/user-attachments/assets/c70459c7-be6a-44be-86a4-6e2e237eef9b

**作り方（プロンプト非公開）:**

制作者は参照画像を使わず、2つのプロンプトで HyperFrames を使ってこのプロモを作りました。クリップは1920x1080で約40秒です。プロンプトは元のスレッドで共有されており、ここには載せていません。応用できる書き出し：「HyperFrames でムードボードアプリの40秒のプロモを作って。まずコンセプトと台本、次にアニメーション。」

<a id="product-launch-10"></a>
### 41. デザイン判断を説明する UX ケーススタディのアニメーション

作成者 [@moguzbulbul](https://x.com/moguzbulbul) · 42 秒 · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-10#product-launch-10)** · [元の投稿](https://x.com/moguzbulbul/status/2104206095313215591)

就職面接用に作った、デザイン上の選択を説明する 4:3 のアニメーションです。

https://github.com/user-attachments/assets/1a29ce3c-bf9d-4122-8e10-8c1af0d63734

**作り方（プロンプト非公開）:**

制作者は面接で UX の判断を説明するため、アニメーション付きのケーススタディを作りました。アニメーションは Opus 5.5 が作り、作者は使ったスキルの共有も申し出ています。クリップは1600x1200で約42秒です。応用できる書き出し：「この UX ケーススタディを 4:3 でアニメーションにして。課題、ビフォーアフター付きの3つのデザイン判断、そして結果。」

<a id="product-launch-11"></a>
### 42. ショーリール風 40 秒の Distilbook 紹介動画

作成者 [@ajith_io](https://x.com/ajith_io) · 40 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-11#product-launch-11)** · [元の投稿](https://x.com/ajith_io/status/2103469807375208546)

まず Distilbook を調べさせ、ポートフォリオ用のショーリール感覚で 40 秒の宣伝動画を作らせます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-11#product-launch-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-11.webp" width="560" alt="ショーリール風 40 秒の Distilbook 紹介動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Research Distilbook.Make a dynamic 40-second motion graphics video on Distilbook that shows what an incredible motion designer you are. like it's your showreel - Go all out.
```

<a id="product-launch-12"></a>
### 43. Web 素材を拾って作る SaaS ローンチ動画

作成者 [@moritzkremb](https://x.com/moritzkremb) · 46 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-12#product-launch-12)** · [元の投稿](https://x.com/moritzkremb/status/2103066071838466494)

有名 SaaS をモデルに選ばせ、ネットから実素材を集めて 46 秒のプロモ動画に仕立てます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-12#product-launch-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-12.webp" width="560" alt="Web 素材を拾って作る SaaS ローンチ動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
I want you to create a highly professional SaaS product launch video. Go and find some SaaS, preferably just one that people know, so it's easier to identify with it. Pick that, and then make sure to get actual assets and images and all of that stuff from the internet. Turn it into these typical, very professionally edited, motion-graphics-styled product launch videos that you see people making on Twitter when they launch new SaaS products (which are showing off the features, the benefits, and all of these things).
```

<a id="product-launch-13"></a>
### 44. パーツが集まって現れる TypingMind ロゴリビール

作成者 [@tdinh_me](https://x.com/tdinh_me) · 21 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-13#product-launch-13)** · [元の投稿](https://x.com/tdinh_me/status/2103704250329301409)

要素がゆっくり組み上がり、最終的に TypingMind のロゴが現れる 21 秒のトランジション動画（1 行指示）。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-13#product-launch-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-13.webp" width="560" alt="パーツが集まって現れる TypingMind ロゴリビール – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create an impressive motion design video of a slow-reveal transition that assembles and eventually reveals the TypingMind logo.
```

<a id="product-launch-14"></a>
### 45. コードベース全体を読んで作る Wrapscribe 紹介動画

作成者 [@shribuilds](https://x.com/shribuilds) · 41 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-14#product-launch-14)** · [元の投稿](https://x.com/shribuilds/status/2102827288190689364)

リポジトリ全体から機能と特徴を拾い上げ、41 秒の洗練された製品プロモにまとめさせます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-14#product-launch-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-14.webp" width="560" alt="コードベース全体を読んで作る Wrapscribe 紹介動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a modern slick and punchy video for wrapscribe, check the wholebase to learn more about the features
```

<a id="product-launch-15"></a>
### 46. Kody 30 秒プロモ：調査・制作・Dropbox 納品まで

作成者 [@kentcdodds](https://x.com/kentcdodds) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-15#product-launch-15)** · [元の投稿](https://x.com/kentcdodds/status/2103638102333858193)

ショーリール指示に Kody の事前調査を組み合わせ、複数案の制作から Dropbox 保存、Discord 通知までを任せます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-15#product-launch-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-15.webp" width="560" alt="Kody 30 秒プロモ：調査・制作・Dropbox 納品まで – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 30-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out. Topic: Kody. Goal: make it click for people.

Start with research. You make all decisions. Feel free to make multiple videos. Output to my Dropbox and message me on discord with links.
```

<a id="product-launch-16"></a>
### 47. サウンド付きの縦型 Lightspark ソーシャル紹介動画

作成者 [@davidmarcus](https://x.com/davidmarcus) · 23 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-16#product-launch-16)** · [元の投稿](https://x.com/davidmarcus/status/2103275618045686217)

SNS 向けにキレがあり、そのまま公開できる品質と音響を備えた縦型プロモを 2 文で頼んでいます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-16#product-launch-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-16.webp" width="320" alt="サウンド付きの縦型 Lightspark ソーシャル紹介動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a punchy and modern short video for social that promotes @lightspark capabilities. Needs to be production grade with sound
```

<a id="product-launch-17"></a>
### 48. 製品 URL を渡して作る Presentify の 27 秒ローンチ動画

作成者 [@rampatra_](https://x.com/rampatra_) · 27 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-17#product-launch-17)** · [元の投稿](https://x.com/rampatra_/status/2104134969622728835)

ショーリール用の指示に Presentify のサイト URL を添えるだけで、27 秒のアプリ紹介動画に仕上げています。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-17#product-launch-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-17.webp" width="560" alt="製品 URL を渡して作る Presentify の 27 秒ローンチ動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a dynamic 15-30 second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.

It should be a launch video for http://presentifyapp.com, app store link -
```

<a id="product-launch-18"></a>
### 49. XML 構造化 120 BPM 単一シェイプ UI モーフテンプレート

作成者 [@verbove](https://x.com/verbove) · 20 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-18#product-launch-18)** · [元の投稿](https://x.com/verbove/status/2103483957266268381)

製品情報と 8〜12 の実 UI 状態を尋ねたうえで、1 つの図形を途切れず変形させ 3 アスペクト比へ同時書き出しします。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-18#product-launch-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-18.webp" width="560" alt="XML 構造化 120 BPM 単一シェイプ UI モーフテンプレート – Claude Opus 5.5"></a>

**プロンプト:**

```text
<inputs>
Ask me for:
• my product + URL
• 8–12 UI states that tell its story
• the real data shown in each state
• brand colors + fonts + accent color
• required formats (1:1, 16:9, 9:16)
</inputs>

<rules>
One HTML file. One canvas
One draw(t) function

No CSS transitions
No timers
No state carried between frames

One shape, never cut

Every state is the same element changing size, radius and color while the content swaps

A cursor drives the sequence with real clicks, typing and one drag

Real UI. Real data. No placeholders.

</rules>
<structure>
120 BPM grid

Something happens on every bea

logo → button → handle field → “is this you?” → loader → pin → globe filling with users → matches → tabs → RSVP → search → logo

</structure>

<motion>
Closed-form springs everywhere with only a tiny overshoot.

If a value changes target multiple times, sum one spring per change

Content enters after its container starts morphing and leaves before the next morph so text never overlaps

Use a short blur on transitions

Never fade black directly into the accent color. Move an accent element between states instead

Make tab indicators stretch by putting each edge on a different spring

Zoom the camera so every state fills the frame

Make the last frame equal the first so the whole thing loops
</motion>

<export>
First render one frame per beat as a contact sheet

Fix anything cramped or broken

Then render every frame in headless Chrome at 60fps, averaging 6 subframes for motion blur

Pipe into ffmpeg:
H.264 + yuv420p

Export all aspect ratios in parallel
</export>
```

<a id="product-launch-19"></a>
### 50. Git ブランチの素材で作る Lovelee 子豚の 9:16 ティーザー

作成者 [@jackfriks](https://x.com/jackfriks) · 20 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-19#product-launch-19)** · [元の投稿](https://x.com/jackfriks/status/2103132260589338762)

別ブランチにある豚キャラ素材を使い、ポストへ恋文を届ける縦型ショートアニメの最後にアプリを見せます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-19#product-launch-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-19.webp" width="320" alt="Git ブランチの素材で作る Lovelee 子豚の 9:16 ティーザー – Claude Opus 5.5"></a>

**プロンプト:**

```text
can you help me use the pig assets on new branch of lovelee to make a 9:16 short story animation with sound effects about the pig sending his partner love notes in the mailbox and make it fun and good tease app at end?
```

<a id="product-launch-20"></a>
### 51. マスコットから地球の出へ連続変形する 28 秒の意識の流れ

作成者 [@leo_xiaolei](https://x.com/leo_xiaolei) · 28 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-20#product-launch-20)** · [元の投稿](https://x.com/leo_xiaolei/status/2102724347446305104)

TypeScript＋Canvas 2D で神経網・プリズム・ヒマワリ・銀河・ブラックホールの 10 場面をディゾルブなしで繋ぎます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-20#product-launch-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-20.webp" width="560" alt="マスコットから地球の出へ連続変形する 28 秒の意識の流れ – Claude Opus 5.5"></a>

**プロンプト:**

```text
你现在是 Claude Opus 5.5，作为资深创意编程工程师（Creative Coder）、动态设计师（Motion Designer）与前端动画工程师。
你的任务是复现我所提供的参考视频中的视觉语言、节奏律动、转场逻辑以及整体氛围质感。
核心目标不是做一个常规网页。
核心目标是使用代码构建一部全程序化生成、具备电影质感且能够自动播放的动画短片。
最终成片应呈现出精致的手作动态设计（Motion Design）质感，而非一堆网页组件的拼接。
1. 项目目标
基于参考视频，构建一部时长 25–30 秒的程序化动画短片。
整段动画需串联多个视觉意象：
可爱角色
→ 神经元 / 电流脉冲结构
→ 三棱镜与彩虹色散
→ 几何色彩构型
→ 向日葵
→ 螺旋星系
→ 黑洞
→ 宇宙隧道
→ 地球升起（地出）
→ 回归角色
最核心的要求：
绝对不要做成互相割裂的幻灯片切换。
每一个场景都必须自然地在视觉上形变过渡至下一个场景。
运用手段包括：
形状渐变（Morphing）
粒子过渡（Particle transitions）
缩放过渡（Scale transitions）
镜头推进（Camera pushes）
径向展开过渡（Radial transitions）
溶解渗透（Dissolves）
实体到实体的几何形变（Object-to-object transformations）
色彩连续性（Color continuity）
运动动量延续（Motion continuity）
整部动画应当呈现为一次连贯流动的“意识流”。
2. 技术栈
技术选用：
Vite
TypeScript
HTML Canvas 2D
requestAnimationFrame
确定性时间轴系统（Deterministic timeline system）
程序化图形生成（Procedural graphics）
可复用的场景模块
仅在对以下视觉实现有实质性帮助时，才允许引入 Three.js：
星系
黑洞
地球
镜头景深
切勿无端引入重型依赖库。
除非有不可替代的理由，否则避免使用 React。
这是一项动画短片工程，而非 UI 应用。
3. 画布参数设定
设计基准分辨率：1920 × 1080
画面宽高比：16:9
目标帧率：30 FPS
动画必须支持自适应响应式缩放，同时严格保持 16:9 的设计坐标系。
必须正确处理 devicePixelRatio，确保动画在高分屏（Retina / High-DPI）上清晰锐利。
4. 视觉风格
参考范本具有插画风科普动画的质感。
目标视觉特征：
手绘质感
微带瑕疵的不规则形状
细微的线条抖动感（Line wobble）
柔和的肌理纹理
有机自然而非机械生硬的几何体
灵动俏皮却不失高级感
干净通透的构图
清晰鲜明的剪影造型
克制但极具表现力的配色方案
避免出现：
泛滥的通用 SaaS 插画风
扁平化企业图标感
冗余的 UI 界面元素
拟真写实风格（Photorealism）
赛博朋克美学
过度的霓虹光污染
千篇一律的 AI 生成式渐变
带有素材库库感的素材
5. 配色导向
主背景色：
暖奶油色 / 米白色
例如：#F2E8CF
深色宇宙场景：
深海蓝
暗紫色
近乎纯黑的夜空蓝
点缀高光色：
橙色
向日葵黄
紫罗兰
青色
洋红
柔红
克制且克制地使用渐变色。
色彩在不同场景间应保持过渡流动，而非突兀瞬变。
6. 肌理与质感
生成细腻的程序化纸张质感。
可选实现路径：
低透明度的随机噪点
背景亮度的细微不均
轻微的颗粒感叠加层（Grain overlay）
质感需清晰可感知，但绝不能喧宾夺主。
禁止加载体积庞大的纸张实拍贴图资源。
尽量全部采用程序化计算生成。
7. 动画时间轴
搭建统一的中控时间轴系统。
时间参考规划：
0.0s – 4.0s：角色登场
4.0s – 7.5s：神经元 / 电流脉冲网络
7.5s – 10.0s：三棱镜 / 光线色散
10.0s – 13.5s：色彩几何 → 向日葵
13.5s – 17.0s：向日葵 → 螺旋星系
17.0s – 20.5s：星系 → 黑洞
20.5s – 23.5s：黑洞 → 宇宙隧道 / 光柱
23.5s – 27.0s：地出（Earth Rise）
27.0s – 30.0s：回归角色
以上时间分配非死板硬性规定，若有助于增强视觉韵律与节奏感，可按需微调。
8. 场景 01 — 角色
时长： 约 0–4 秒。
绘制一个简洁可爱的矩形橙色小生物。
特征：
圆角矩形身体
小短腿
极简的面部特征
轻微不对称的手绘轮廓线条
亲和灵动的性格表现
动画细节：
小生物从画外缓缓走向画面中央。
行走动画需包含：
身体起伏颠簸（Bounce）
双腿交替摆动
轻微的身体倾角晃动
细腻的挤压与拉伸（Squash and stretch）
避免机械僵硬的匀速运动。
充分应用缓动曲线（Easing）与次级跟随动作（Secondary motion）。
场景尾声：
小生物对身旁浮现的事物产生反应。
该反应动作将直接触发下一阶段的转场。
9. 角色 → 神经元转场
不要生硬剪辑。
过渡方案：
角色身旁亮起一个微小的光点。
光点逐渐扩散放大。
细小的分支线开始从中抽枝蔓延。
镜头向前推近。
在逐渐膨胀铺展的网络对比下，角色身形显现得越来越小。
最终，神经元脉络结构铺满整个屏幕。
10. 场景 02 — 神经网络
时长： 约 4–7.5 秒。
具象化一种介于以下元素之间的视觉形态：
神经元 / 生物电 / 分支生物形态 / 闪电脉冲。
使用程序化分形/分支算法生成。
节点伴随脉冲呼吸。
信号流沿各个分支游走传导。
要求：
动态电脉冲流动
有机自然的分支几何体
微小的飞溅火花粒子
线条粗细富于节奏变化
兼具可控的随机感
切勿做成千篇一律的机器学习拓扑网络拓扑图。
它应当充满生物活力与能量感。
11. 神经元 → 三棱镜转场
选中其中一条极为明亮的电脉冲分支。
让这条分支逐渐拉直伸展。
流动其中的能量凝聚为一束纯净的白色光束。
神经网络的其余部分逐渐消隐在暗色背景中。
白光光束横穿画面。
精准投射射入一座三角形三棱镜。
12. 场景 03 — 三棱镜
时长： 约 7.5–10 秒。
绘制一个手绘透明感的三棱镜。
白光自一侧射入。
经三棱镜折射并色散为：
红、橙、黄、绿、青、蓝、紫。
不要只画死板固定的彩虹线。
需制作动态效果：
光束到达的冲击动态
三棱镜受光泛出的辉光
色散铺开的过程
细微的折射光线游移
柔和的光晕泛光（Bloom）
展开的光谱将作为承接后续画面的关键转场媒介。
13. 三棱镜 → 色彩几何
折射出的彩虹光束发生弯曲。
逐步转化为同心圆弧。
圆弧相互嵌套，化作多层旋转的同心圆环。
镜头向视觉中心推近。
三棱镜自然消隐退出视野。
14. 场景 04 — 色彩光环
时长： 约 10–11.5 秒。
构建层层嵌套的彩色同心圆环。
运动方式：
缓慢旋转
正反方向交错旋转
微弱的呼吸式缩放
有机微动的抖动摆动（Wobble）
圆环线条需带有轻微的手作不完美质感。
避免数学上绝对冷硬工整的圆周。
15. 光环 → 向日葵
缓慢改变圆环的几何拓扑结构。
外侧圆环渐变分离为独立的花瓣。
中心圆环转化为密布的向日葵葵花籽花盘。
黄色逐渐占据视觉主导。
整个演化形变过程需清晰可见。
避免使用透明度淡入淡出（Crossfade）的偷懒手法。
让观者能够直观看到一种几何形态如何演变为另一种生命形态。
16. 场景 05 — 向日葵
时长： 约 11.5–14 秒。
生成一朵风格化的程序化向日葵。
视觉构成：
明亮的金黄花瓣
温暖橙黄的花心
深色螺旋状排列的花籽
隐约可见的纤细花茎或植物形态
动画表现：
花瓣舒展盛放
轻柔的生命呼吸感
整体微微旋转
籽粒螺旋排列运动
若条件允许，葵花籽可采用斐波那契数列 / 黄金角分布算法生成。
17. 向日葵 → 螺旋星系
这将是整部短片视觉张力最强的转场之一。
向日葵中心加速旋转。
外围花瓣逐渐剥离脱散。
每一片花瓣解构为一颗发光的星尘粒子。
中心的花籽阵列向外螺旋扩张。
色调柔和渐次推移：
黄色
→ 橙色
→ 紫色
→ 深蓝
整朵向日葵无缝蜕变为一座旋转的旋涡星系。
切忌使用简单的画面叠化淡出。
18. 场景 06 — 螺旋星系
时长： 约 14–17 秒。
构建一座程序化生成的旋涡星系。
要求：
在性能允许的前提下布置成千上万个微型粒子
采用对数螺线 / 旋臂分布规律
极度明亮致密的星系核心
错落点缀的背景繁星
呈现深邃的空间纵深感
镜头缓慢向前推进
整体缓慢转动
粒子需拥有丰富的透明度梯次与大小半径。
避免机械匀质的死板星点分布。
使用带有固定种子（Seeded Random）的随机算法，确保每次播放呈现的画面细节完全一致。
19. 星系 → 黑洞
星系中心区域的自转角速度逐渐加快。
中央区域急剧暗沉塌缩。
周围粒子开始加速环绕运转。
沿切线方向将运动的粒子微微拉伸拖尾。
中央的纯黑视界向外扩张。
整个星系逐步转化为狂暴的吸积盘。
20. 场景 07 — 黑洞
时长： 约 17–20.5 秒。
构建一座风格化的黑洞。
要素：
吞噬一切的纯黑球体核心
炽热发光的吸积盘
橙金交织的内层强光
紫蓝晕染的外围辉光
沿弯曲引力轨迹运动的粒子流
可选实现：做近似引力透镜效果的视觉扭曲。
无需苛求物理层面上严格精确的广义相对论模拟。
以呈现上乘的视觉美感为第一优先级。
镜头向视界面缓慢平稳推近。
21. 黑洞 → 宇宙隧道
镜头彻底穿透坠入中心黑暗。
吸积盘受透视拉伸拉长为同心光环。
周围星尘被径向拉伸成向外散射的放射线。
营造出跃入时空隧道的穿梭沉浸感。
22. 场景 08 — 宇宙隧道
时长： 约 20.5–23.5 秒。
构建由同心发光环或粒子光环构成的深邃通道。
镜头高速向前飞行穿梭。
重点注意：
严禁使用老套庸俗的科幻“超空间跃迁（Hyperspace）”特效。
严格维系短片一贯的插画手绘风味。
临近该段尾声：
通道中央骤然凝聚为一束笔直刺目的白色垂直光柱。
23. 隧道 → 地球转场
这道垂直光柱横向延展放平。
其底边下沉拉平，化作一条地平线。
地平线下方的大片幽黑转化为静谧的月球表面。
一抹深邃纯净的幽蓝辉光在地平线后方缓缓漫溢升腾。
24. 场景 09 — 地出（Earth Rise）
时长： 约 23.5–27 秒。
呈现一幅电影质感的大幅画面：一颗蔚蓝星球自幽暗的月球地平线后缓缓升起。
地球细节包含：
泛着光晕的蔚蓝大气层
高度概括简化的云气流动
提炼简化的陆地轮廓
细腻柔和的外缘辉光
除非绝对必要，否则严禁使用外部实拍 NASA 图片贴图。
优先采用纯代码程序化 / 矢量风格化方式渲染。
月表前景保持绝大部分深邃剪影。
匹配极度舒缓沉稳的运镜节奏。
此处应作为整部影片中最空灵宁静的高光时刻。
25. 地球 → 角色转场
镜头快速向地球表面的一处极亮星斑推近。
那抹幽蓝辉光凝聚为一颗极小的球形光点。
光球进一步缩小。
背景底色褪去深黑，无缝褪回最初温润的暖奶油色。
光点轻盈落在了最初那只小生物的身旁。
镜头缓缓拉远回撤。
26. 尾声终幕
画面回归最初那只橙色小生物。
小生物转过头，注视着身旁落下的微光小点。
反应动作建议：
眨一眨眼睛
露出微笑

轻轻雀跃蹦跳一下
```

<a id="product-launch-21"></a>
### 52. ロゴと X ヘッダー画像で作る 15 秒アカウント紹介

作成者 [@fire_ozgur](https://x.com/fire_ozgur) · 15 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-21#product-launch-21)** · [元の投稿](https://x.com/fire_ozgur/status/2103459971174130104)

手持ちのロゴと X のカバー画像を渡し、15 秒のモーショングラフィックスで自分のアカウントを宣伝させるトルコ語指示。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-21#product-launch-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-21.webp" width="320" alt="ロゴと X ヘッダー画像で作る 15 秒アカウント紹介 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Ne kadar iyi bir grafik tasarımcısı olduğunu bilmek istiyorum. Bana bunu kanıtlamak için 15 saniyelik bir hareketli grafik videosu hazırlamanı istiyorum. Benim hesabımla ilgili bir tanıtım yapmanı istiyorum. Logo'mu ve  X'te kapak resmimi paylaşıyorum, bunları da kullan.
```

<a id="product-launch-22"></a>
### 53. 月間 100 万訪問達成を伝える MotionSites AI ローンチ動画

作成者 [@viktoroddy](https://x.com/viktoroddy) · 54 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-22#product-launch-22)** · [元の投稿](https://x.com/viktoroddy/status/2103802280617402509)

サービス名と「公開 8 か月で月間 100 万訪問」という事実だけを 1 文で渡し、54 秒の紹介動画に仕上げさせます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-22#product-launch-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-22.webp" width="560" alt="月間 100 万訪問達成を伝える MotionSites AI ローンチ動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a launch video for MotionSites AI, just hit 1 million monthly visitors after 8 months after launch.
```

<a id="product-launch-23"></a>
### 54. シームレス2D UIモーフィング製品映像

作成者 [@twoclipping](https://x.com/twoclipping) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-23#product-launch-23)** · [元の投稿](https://x.com/twoclipping/status/2104022075782332440)

130 BPMのビートに合わせ、虹色の入力欄グロウからボタンやカードへカットなしで変形し続ける15秒60fps映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-23#product-launch-23"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-23.webp" width="560" alt="シームレス2D UIモーフィング製品映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
<direction>
A 15 second product launch film, 1920x1080 at 60fps, 2D only, one continuous take. Every scene is made out of the previous one: nothing fades, blurs or cuts. Objects change shape instead: text rises out of a mask line, buttons grow into pages, a color floods out of one object and later shrinks back into another. The camera makes one move per scene on eased keyframes and never zooms in and out back to back.
Look: warm white canvas #f5f5f2, black UI #0e0e10, lime accent #cdf24f, one orange #ff6a2a, a blue send button #2f6bff. An Apple Intelligence style iridescent glow (a rotating conic gradient of pink, orange, lime, cyan and violet, blurred) around the input. Real food photography on dark cards. Geist for UI, a serif for the product name on the end card.
Banned: crossfades, blur-ins, 3D, particles, camera moves that reverse direction, holds longer than 1s, anything that looks like a template.
</direction>

<structure>
130 BPM, 32 beats (14.8s). The song starts 12 beats before its drop.
Beats 0-6, ask: close on the glowing composer (about 3x zoom, a slow push). The request types on three fixed lines with a real keystroke rhythm:
```

<a id="product-launch-24"></a>
### 55. ワンショット4K製品プロモ Stuff

作成者 [@austnstuff](https://x.com/austnstuff) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-24#product-launch-24)** · [元の投稿](https://x.com/austnstuff/status/2104020914413441103)

わずか一言のプロンプトから一発で仕上げた、15秒・4K解像度の製品プロモーション映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-24#product-launch-24"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-24.webp" width="560" alt="ワンショット4K製品プロモ Stuff – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a 15-second promo video for Stuff"

‼️‼️‼️‼️

this is one of those moments where the world will never be the same
```

<a id="product-launch-25"></a>
### 56. アーカイブ映像×3Dボタンのブランド映画

作成者 [@notdwd](https://x.com/notdwd) · 55 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-25#product-launch-25)** · [元の投稿](https://x.com/notdwd/status/2103995183255998633)

パブリックドメイン映像と2000年代Web画面、フィルム粒子の中で唯一の3Dロゴボタンが際立つ55秒のブランド映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-25#product-launch-25"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-25.webp" width="560" alt="アーカイブ映像×3Dボタンのブランド映画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
), a public-domain archival clip of the old way of doing it (http://archive.org Prelinger), an archived web page from ~2000 where people asked for things (Wayback Machine), a royalty-free song ~100-120 BPM with a real drop (Mixkit, free for commercial use), and a free ElevenLabs key for the narrator (premade voices only).
</inputs>

<direction>
An a16z x Content Rewards brand film, ~55s. It sells one feeling and one idea, never features. Real archival and real web pages, never stock footage, never product screens, never fake UI. One hero object: a 3D button with the logo embossed into it, the ONLY saturated colour in the film. Everything else white, silver, cream and archival black. Small white captions that light up word by word on the narrator's timestamps. Film texture: fresh grain every frame, halation on bright edges, soft vignette, warm lifted blacks. The brand appears at the end, never before.
Banned: stock footage, dashboards, chat UIs, feature tours, cards without real profile pictures, wobbly
```

<a id="product-launch-26"></a>
### 57. 20秒ハイテンポSaaS製品ローンチ映像

作成者 [@RatheeJaisal](https://x.com/RatheeJaisal) · 20 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-26#product-launch-26)** · [元の投稿](https://x.com/RatheeJaisal/status/2103774864742154698)

founder.pageのブランド観に合わせて主要機能を20秒に凝縮し、テンポ良く紹介するワンショット発表映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-26#product-launch-26"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-26.webp" width="560" alt="20秒ハイテンポSaaS製品ローンチ映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
build me a beautiful launch video 20 seconds or under that shows all our key features, make it fast paced and fit our brand
```

<a id="product-launch-27"></a>
### 58. OSSブラウザスキルのGitHub看板動画

作成者 [@hqmank](https://x.com/hqmank) · 23 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-27#product-launch-27)** · [元の投稿](https://x.com/hqmank/status/2103831140033241156)

GitHub READMEのヒーロー映像向けにBGM付きで生成した、jev-browser-skill用の23秒モーショングラフィックス。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-27#product-launch-27"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-27.webp" width="560" alt="OSSブラウザスキルのGitHub看板動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a dynamic 20-second motion graphics launch video for my open-source project jev-browser-skill ('Give a site. Write a goal. Jev clicks.'), like it's the hero video on its GitHub README. Go all out.
```

<a id="product-launch-28"></a>
### 59. 30秒・何度でも見たくなる製品解説動画

作成者 [@sudo_kiran](https://x.com/sudo_kiran) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-28#product-launch-28)** · [元の投稿](https://x.com/sudo_kiran/status/2103761658745335993)

構成脚本・配色・音楽の一体感を指定し、製品リンクから高い視聴維持率を狙う30秒モーション解説テンプレート。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-28#product-launch-28"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-28.webp" width="560" alt="30秒・何度でも見たくなる製品解説動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
create best motion graphics explainer of the (your product) with very good script and good design colors and good music make sure the video should be incredible and people should feels like watch it many times.. it has to be in 30 seconds good and very intresting, it has to be best of the best of the best of the best video
(product link)
```

<a id="product-launch-29"></a>
### 60. ブランド文脈を注入したQuetzal 15秒動画

作成者 [@miskinho_](https://x.com/miskinho_) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-29#product-launch-29)** · [元の投稿](https://x.com/miskinho_/status/2103847584531956105)

スタートアップのUI設計パターンと文脈を共有することで、単一プロンプトからブランド調和を図った15秒SaaS動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-29#product-launch-29"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-29.webp" width="560" alt="ブランド文脈を注入したQuetzal 15秒動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
make  1 dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for Quetzal. go all out."

Un consejo eso sí:

Si lo hacéis para vuestro SaaS/empresa, aseguraos de darle todo el contexto y patrones de diseño a Claude para que pueda aproximar vuestro estilo de marca

Dudo que salga igual de bien si no puede acceder a ese contexto

Este vídeo se publicará más tarde desde el perfil oficial de la startup pero ya lo puedo utilizar para promocionar Quetzal

Estoy ahora mismo construyendo el workflow para que cualquiera lo pueda usar y crear vídeos así desde la app

Voy a ir subiendo estas cosas y documentando el crecimiento mi startup. 

Sé que me he metido en un fregado gordo pero bueno creo que valdrá la pena y el producto es realmente bueno
```

<a id="product-launch-30"></a>
### 61. Web挙動を解析して作る76秒Remotion映像

作成者 [@lester_tyy](https://x.com/lester_tyy) · 76 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-30#product-launch-30)** · [元の投稿](https://x.com/lester_tyy/status/2103733819568480587)

対象サイトの仕組みを自ら読み解き、Remotionを使って76秒の製品ショーケース映像を一発で組み上げた作品。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-30#product-launch-30"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-30.webp" width="560" alt="Web挙動を解析して作る76秒Remotion映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Study how this https://experiments.cloudjoi.com works and use Remotion to make a product showcase video.
```

<a id="product-launch-31"></a>
### 62. 音も画も完全コード生成の2分『AIの歴史』

作成者 [@aimer17_x](https://x.com/aimer17_x) · 120 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-31#product-launch-31)** · [元の投稿](https://x.com/aimer17_x/status/2104099543839343079)

外部画像も音声素材も一切使わず、全フレームと劇伴シンセ楽曲までコードで合成し60fpsで描く120秒ドキュメンタリー予告。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-31#product-launch-31"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-31.webp" width="560" alt="音も画も完全コード生成の2分『AIの歴史』 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a cinematic 2-minute video on the history of artificial intelligence, titled "Building the Brain: A History of Artificial Intelligence." Make it epic and emotional, like a documentary trailer. Go all out.

Compose the soundtrack yourself, fully synthesized in code. No samples, no audio files, no VST instruments. Cut the visuals to the music.

1920x1080, 60fps. No downloaded images or footage, every frame generated in code. Render the final video with the music mixed in as an MP4 and save it [here] (your preferred file location).
```

<a id="product-launch-32"></a>
### 63. /bragスキルで1時間以内に作った81秒デモ

作成者 [@VisheshBaghell](https://x.com/VisheshBaghell) · 81 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-32#product-launch-32)** · [元の投稿](https://x.com/VisheshBaghell/status/2103772327146119508)

/bragスキルを使い、サイトの全機能と数値実績を漏れなく際立たせる構成で仕上げた81秒の製品デモ映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-32#product-launch-32"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-32.webp" width="560" alt="/bragスキルで1時間以内に作った81秒デモ – Claude Opus 5.5"></a>

**プロンプト:**

```text
build me a product demo for my site using /brag skill. make sure to emphasize on all features
```

<a id="product-launch-33"></a>
### 64. 120 BPM GLSLオーブ駆動のUIコンセプト映像

作成者 [@listudio](https://x.com/listudio) · 16 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-33#product-launch-33)** · [元の投稿](https://x.com/listudio/status/2104162483888062945)

真珠色のGLSL音声オーブとカーソル操作に連動し、単一の白いUIが120 BPMで変形し続けてループする16秒映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=product-launch-33#product-launch-33"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/product-launch-33.webp" width="560" alt="120 BPM GLSLオーブ駆動のUIコンセプト映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Ask me for: the task the AI agent completes for the user (default: plan + book a 3-day Kyoto trip), the palette (default: warm-gray canvas #E6E3DE, pure black/white UI, the orb is the only colored thing — pearl iridescent blue → violet → peach), and a royalty-free song around 120 BPM (search Mixkit yourself, measure BPM with numpy, show me 3 candidates with preview links before downloading the full track). Use AskUserQuestion, max 4 questions per round, recommended option first. Dribbble-level UI concept motion for an AI chat agent tool. One white shape, never cut: every state is the same element morphing its size, radius and color while its content swaps with a short blur. The star is a GLSL "AI orb" (fluid, breathing, iridescent blob — like the ChatGPT / Siri voice orb) that lives OUTSIDE the shape as a continuity element and changes role through the film: idle hero → reacts to voice while listening → shrinks into the input bar as an avatar → swirls faster while thinking → avatar on the answer → blooms when the task completes → back to idle. A cursor drives every change with real clicks and drags. One clean UI font (Geist). Springs everywhere, a tiny overshoot at most. The camera zooms so each state fills ~60–75% of the frame. The orb pulses subtly on every beat. The last frame is the first frame, so it loops. Banned: bouncy easing, particle bursts, glows or gradients on UI chrome (the orb is content, not chrome), mismatched icon strokes, dead time, anything that looks like a template. 120 BPM, 8 bars = 32 beats = 16s, something happens on every beat (beat n at (n-1)*0.5s): Bar 1: orb idle, cursor approaches | click orb → shape stretches into a "LISTENING" pill, orb moves to its left and wobbles with a syllable envelope | live transcript types "Plan 3 days in Kyoto" | "…under 1,500, the value rolls live | drag past the 1,248 "cheapest plan" Bar 6: slider → black swipe-to-confirm "Book trip · $1,248" | grab the knob, drag right | past the end → rubber band | release → snaps to the end, arrow becomes a spinner Bar 7: → toast "Trip booked" | chips "Flights ✓" "Ryokan ✓" pop in | orb blooms (color + scale) | toast collapses toward the orb Bar 8: shape fades, orb grows back to hero size | settles | breathes on the beat, cursor drifts out | back to idle (loop) 1. One self-contained HTML file, square 1440x1440, fonts and audio-free assets inlined as data URIs. Every style is computed from time inside a pure `seek(t)`: no CSS transitions, no timers, no state carried between frames, never create tracks inside seek. 2. Springs are closed-form step responses. A value that changes target many times is the sum of one spring per change; to loop, take the LAST target as the start value and also add the spring tails of the previous two cycles (t + L, t + 2L) so position AND velocity match at the seam. Damping ratio ≥ 0.72. 3. Content layers have their own enter/exit windows: exit lands exactly on the beat, enter starts ~80ms later (opacity + ~12px screen blur + 0.965→1 scale), or text overlaps. 4. Drags are direct manipulation: while held, the value = start + (cursorX − cursorX at press); past a limit apply rubber(over, R) = R·(1 − e^(−over/R)); on release a free spring runs from the release position AND velocity to the snap target. Cursor waypoints are [departure time, x, y] on a spring; the final waypoint equals the first so the cursor's position and speed are continuous across the loop. 5. The orb: WebGL fragment shader drawn on an OFFSCREEN 640×640 canvas, then synchronously drawImage'd into a visible 2D canvas inside seek (screenshotting the WebGL canvas directly is unreliable headless). Time must be periodic: uniforms (cos, sin)(2π·k·t/L) with integer k (e.g. k=2 and k=5), never raw t. Silhouette radius = 0.74 + amp·noise(direction·1.4 + T) sampled on the unit direction vector (no center seam); surface = low-frequency domain-warped 3D noise on the sphere normal → large smooth color bands; 16% pearl white, a bright inner core, a small sharp specular (pow 70), a pale lilac fresnel rim; darker lower half for volume; soft elliptical shadow under the idle orb. Uniforms: amp (idle 0.08, + syllable envelope while listening, + a bit while thinking), think (stronger/faster warp), bloom (completion color burst). Keep ≤5 noise calls per pixel. 6. Audio: analyze the song with numpy (spectral-flux onset, phase-locked BPM, downbeat by kick + chroma change, per-bar RMS). Start on the downbeat of a full-energy 8-bar phrase so the audio loop lands on a phrase boundary. Large analysis windows estimate beats ~15–25ms early: re-measure the cut with a 256-sample window and shift the start until the median residual is < 2ms. Crossfade the last 60ms with the 60ms before the start. Synthesize UI sounds with numpy (click, send swoosh, grab/drop, tick, success, chime) and place each by its MEASURED PEAK on the event time; multi-note sounds keep the first note loudest. 7. Render with Playwright Chromium: 4 subframes per frame spread over half a frame (180° shutter, centered on the frame time), 16 parallel workers. After each seek, await two requestAnimationFrames before the screenshot; do NOT use screenshot(animations='disabled'). Because the scene uses WebGL, launch with --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --disable-gpu-watchdog (the default SwiftShader-Vulkan path loses the WebGL context most of the time). Convert any RGBA screenshot to RGB. 8. Encode with ffmpeg: -reinit_filter 0, tmix=frames=4 then select every 4th frame, 60fps, libx264 -crf 10 -x264-params aq-mode=3, AAC 256k, -t exactly the duration. Verify which subframes tmix actually averages on your ffmpeg version before choosing the select offset. Also make a crf 20 share version and a 3× looped copy. 9. Before the full render: render one frame on each beat and one 0.3s after it, tile them into contact sheets, and fix anything off the grid, cramped, clipped, unreadable, or with the orb missing. Then spot-check transition frames at full resolution. 10. Verify and report: t=0 and t=L screenshots are pixel-identical; frame count = 960 and video/audio are exactly 16.000s; seam frame-diff is the same order as its neighbors; no RGBA subframes; beat offset of the final audio < 10ms; sample the idle frames to confirm the orb is present in every one. - smoothstep(e0, e1, x) with e0 > e1 is undefined in GLSL — SwiftShader returns 0 and the orb vanishes. Always write 1.0 - smoothstep(lo, hi, x). - A heavy shader on software GL triggers the GPU watchdog (CONTEXT_LOST_WEBGL): keep the canvas at 640² and the noise count low; listen for console context-loss messages in every test. - Never put will-change on anything the camera scales, or text renders blurry. - Followers (the orb, avatars) use a slightly slower spring than the shape so they never get clipped by its edge. - Layer order: anything with a background plate goes BEFORE the text/icons that sit on it. - Don't override a centering translate() with an animated transform — wrap it in a layer instead. - ffmpeg -shortest can drop the last frame; set -t explicitly. - Make the last frame identical to the first, cursor position and speed included, or the loop stutters. Ask me for the inputs, prototype the orb shader alone first (render t=0, t=4, t=8 and prove t=0 == t=16 pixel-for-pixel, with no context loss across 8 fresh page loads), then show me the state list on the 8-bar beat grid as a table and wait for my OK before writing the full scene.
```

<a id="explainer"></a>
## 🧑‍🏫 解説

> 30秒のレシピから12分の講義まで、授業や科学の解説動画です。 · 25 件

<a id="explainer-01"></a>
### 65. ナレーション付きの Manim による微分の授業

作成者 [@LinearUncle](https://x.com/LinearUncle) · 457 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-01#explainer-01)** · [元の投稿](https://x.com/LinearUncle/status/2103128559174971663)

ツール（Manim）と音声（edge-tts）を指定して例を求めています。長さを書かなかったため、7.6分の構成になりました。

https://github.com/user-attachments/assets/06ee4703-b1d8-4b89-9806-6ccfcc04e775

**プロンプト:**

```text
请用Manim给我制作一个导数概念学习的视频，要求通俗易懂，并且有例子，引人思考。配音使用edge-tts
```

<a id="explainer-02"></a>
### 66. 12分の解説動画「Transformer とは何か」

作成者 [@dotey](https://x.com/dotey) · 732 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-02#explainer-02)** · [元の投稿](https://x.com/dotey/status/2103683057689522564)

対象（高校生）、求める深さ、ツールの完全な自由を伝え、長さと構成はモデルに決めさせます。

https://github.com/user-attachments/assets/313fdcf3-12cc-4970-b641-6582f3e24cc1

<sub>最初の4分間のみ収録しています。完全版は [apiko.app](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-02#explainer-02)</sub>

**プロンプト:**

```text
帮我用js制作一个视频，主题是：什么是 Transformer
要深入浅出，让高中生也能看得懂，不仅high level说的清楚，也要有细节，包括注意力机制，甚至一些数学概念

你可以用任何工具或者安装工具，可以联网检索

请给我惊喜
```

<a id="explainer-03"></a>
### 67. フレーム単位で描画する中国文明の壮大な年代記

作成者 [@dotey](https://x.com/dotey) · 217 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-03#explainer-03)** · [元の投稿](https://x.com/dotey/status/2103964025683927166)

監督の指示書のように、音楽を時計にしたビートのグリッドとショット表をレンダリング前に作り、年代の事実も確認させます。

https://github.com/user-attachments/assets/9beec9a4-7735-4d36-9639-0bd007dfe4f0

**プロンプト:**

```text
做一支史诗编年片《中华文明史》，可以写代码逐帧渲染，再用 ffmpeg 合成。
配乐当时钟：五声调式，乐器从骨笛、编钟一路演进到管弦，BPM 随年代加快，所有切点踩拍。
宣纸白描和玄底泥金两种画风交替；每卷一个主色和一套随时代演变的纹样（彩陶纹 → 饕餮纹 → 云气纹 → 卷草纹 → 缠枝纹 → 回纹）。
每镜一个按词组出现的书法大字关键词，配一幅线稿。全片 HUD：左上朱印卷号，右侧竖排朝代名，底部卷轴时间尺和年份计数。
卷交界用朱印盖下、鼓钟重击的冲击转场。先定拍点网格和分镜表，再渲染。
地图只画示意，不画近现代真实人物，年代核对后再交付。
```

<a id="explainer-04"></a>
### 68. 再帰を9種類の映像スタイルで解説

作成者 [@emollick](https://x.com/emollick) · 75 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-04#explainer-04)** · [元の投稿](https://x.com/emollick/status/2103688362960019567)

1つの概念に、セクションごとにスタイルを変えるという構成ルールを1つ加えています。

https://github.com/user-attachments/assets/4bc7e2c6-51f1-49da-be45-a9c38c69ca4c

**プロンプト:**

```text
A video explaining recursion, where every explanation about recursion has a radically different video style, make this self-referential & clever & fast moving.
```

<a id="explainer-05"></a>
### 69. 写真1枚から作るネグローニのレシピ動画

作成者 [@Ror_Fly](https://x.com/Ror_Fly) · 30 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-05#explainer-05)** · [元の投稿](https://x.com/Ror_Fly/status/2102853258582880547)

写真を1枚渡して、HTML で30秒のレシピアニメーションを作るだけのシンプルな依頼です。

https://github.com/user-attachments/assets/c3f7b71d-0a82-42db-8b20-b4babda1ed6e

**プロンプト:**

```text
We're going to try a little test. Do you think you could render a recipe motion graphic animation using javascript or html (w/e you think will produce the best) to show the full recipe from start to finish (empty glass to completed cocktail) - Explainer video style - Showing the recipe ingreidents + measurements as they're going into the cup. Should be a 30s video.
```

<a id="explainer-06"></a>
### 70. 分解できるインタラクティブな Raptor 3 エンジン

作成者 [@konstantinsaifo](https://x.com/konstantinsaifo) · 35 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-06#explainer-06)** · [元の投稿](https://x.com/konstantinsaifo/status/2104094723887501736)

断面、流路、スロットルを備えたブラウザページを画面録画し、35秒の解説にしています。

https://github.com/user-attachments/assets/6f9b3002-f4d6-4e27-8d99-e205813de824

**作り方（プロンプト非公開）:**

作者は Claude Opus 5.5 に、ロケットエンジンの仕組みを Raptor 3 のインタラクティブモデルをブラウザに作って説明するよう依頼しました。見る人は断面を開き、2種類の推進剤がターボポンプを通る流れを追い、スロットルを操作して排気のショックダイヤモンドが動く様子を確認できます。動画はそのページの約35秒の画面録画です。応用できる書き出し：「この機械の仕組みを、分解できるインタラクティブなブラウザモデルを作って説明して。」

<a id="explainer-07"></a>
### 71. 切り絵風の双子のパラドックス、Canvas で1,395フレーム

作成者 [@masahirochaen](https://x.com/masahirochaen) · 47 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-07#explainer-07)** · [元の投稿](https://x.com/masahirochaen/status/2102722719502704941)

日本語の相対性理論解説で、すべて Canvas で描き、約2分で MP4 にレンダリングしています。

https://github.com/user-attachments/assets/f79740bb-eb2c-4372-9b7d-fd24a53ca882

**作り方（プロンプト非公開）:**

プロンプトは人気の作例へのリンクと短い指示だけでした。Opus 5.5 の Claude Code が切り絵風に1,395フレームすべてを Canvas で描き、音楽と効果音を JavaScript で生成し、フレームを MP4 に変換しました。46秒、1080x1080のクリップのレンダリングは約2分です。応用できる書き出し：「特殊相対性理論を45秒で、切り絵風に解説して。全フレームを Canvas で描き、音も生成して。」

<a id="explainer-08"></a>
### 72. オートエンコーダーを解説する 3Blue1Brown 風の動画

作成者 [@ng169onX](https://x.com/ng169onX) · 335 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-08#explainer-08)** · [元の投稿](https://x.com/ng169onX/status/2103183904563998809)

Manim のアニメーション、MNIST で実際に学習したモデル、クローン音声のナレーションで約5分の動画です。

https://github.com/user-attachments/assets/028010a1-7874-44ad-a3a2-e88605d180c4

**作り方（プロンプト非公開）:**

作者は短いプロンプトを1つ渡しただけで、Manim のアニメーション、MNIST で実際に学習したモデルの数字、ローカルの音声合成モデルによるクローン音声のナレーション、オリジナル音楽を備えた約5分半の動画ができたと報告しています。投稿の反応は少なく、公開されている詳細はわずかです。応用できる書き出し：「この論文を Manim で 3Blue1Brown 風に解説して。実際に学習させた例とナレーション付きで。」

<a id="explainer-09"></a>
### 73. すべて Remotion のコードで作った3分の AI の歴史

作成者 [@kimmonismus](https://x.com/kimmonismus) · 180 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-09#explainer-09)** · [元の投稿](https://x.com/kimmonismus/status/2102844654169575547)

React と TypeScript で約7,400行、SVG と Canvas で描画し、合成音声を付けています。

https://github.com/user-attachments/assets/644e1b2a-c2b0-45d1-8782-67055943c599

**作り方（プロンプト非公開）:**

Claude Code が作品全体を Remotion で書きました。React と TypeScript で約7,400行、画像はすべて SVG と Canvas で描き、ナレーションはオープンソースの音声、劇伴は Python で合成しています。作者によると所要時間は約1時間、週の使用枠の7%で、1920x1080の3分の作品になりました。応用できる書き出し：「AI の歴史を描く3分の Remotion 作品を作って。ストック素材も画像生成も使わず、すべてコードで描いて。」

<a id="explainer-10"></a>
### 74. エージェントが一晩で仕上げたブラックホールのレンズ効果ラボ

作成者 [@Voxyz_ai](https://x.com/Voxyz_ai) · 22 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-10#explainer-10)** · [元の投稿](https://x.com/Voxyz_ai/status/2103117246860345550)

作者が寝ている間にレビューと修正を3ラウンド回し、レビュアーが課題に優先度を付けて修正役が反映しました。

https://github.com/user-attachments/assets/da053832-0663-4fa0-be0c-2ca1cd5bbf7a

**作り方（プロンプト非公開）:**

1つのプロンプトでインタラクティブなブラックホールのページの初版を作り、その後、レビュアー2人が課題を P0〜P2 で順位付けし、エージェント1人が修正する3ラウンドのワークフローで仕上げました。全体で約5時間半かかり、クリップは結果を録画した22秒の 4K 映像です。応用できる書き出し：「これをインタラクティブなページとして作り、その後レビューを3ラウンド回して。2人が順位付きの課題を挙げ、3人目が P0 を直す形で。」

<a id="explainer-13"></a>
### 75. トーク動画を右下丸型 PiP＋線画 B-roll の縦型に再構成

作成者 [@AxtonLiu](https://x.com/AxtonLiu) · 84 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-13#explainer-13)** · [元の投稿](https://x.com/AxtonLiu/status/2102827887732932956)

音声と字幕を残し、話者を字幕に被らない右下円形 PiP へ縮め、話の内容に同期する線画 B-roll を描きます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-13#explainer-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-13.webp" width="320" alt="トーク動画を右下丸型 PiP＋線画 B-roll の縦型に再構成 – Claude Opus 5.5"></a>

**プロンプト:**

```text
把 short-1.mp4 做成一条新的竖屏短片 short-1-v5.mp4：

1. 我的人像缩小成右下角的圆形画中画，能看清我在讲话，不遮字幕。
2. 主画面换成一段动画 B-roll，跟着我讲的内容走：我说到哪个概念，画面就画哪个概念。风格轻松有趣，线稿动画就可以，不要写实。
3. 原声、原字幕、时长都不变。
```

<a id="explainer-14"></a>
### 76. LLM の入力・出力コンテキストウィンドウ図解アニメ

作成者 [@joaoli13](https://x.com/joaoli13) · 101 秒 · 5:4 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-14#explainer-14)** · [元の投稿](https://x.com/joaoli13/status/2102805376466891137)

異なるサイズの入力・出力枠と、生成された応答が次の入力へ連結される流れを JS とポルトガル語ラベルで可視化。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-14#explainer-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-14.webp" width="560" alt="LLM の入力・出力コンテキストウィンドウ図解アニメ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Faça uma animação javascript de como um LLM vai compondo na janela de contexto as perguntas do usuário e as respostas geradas. É importante diferenciar a janela de contexto de entrada da de saída, que normalmente possuem tamanhos diferentes, e deve-se mostrar também que a resposta que foi gerada na janela de contexto de saída é transferida e concatenada ào contexto  da janela de entrada. Deve ser claro e didático e pode ter labels em português

PROMPT2:

gere a animação no formato MP4 para download
```

<a id="explainer-15"></a>
### 77. 端末操作からアクション撮影現場へ展開する機能解説

作成者 [@daniel_mac8](https://x.com/daniel_mac8) · 29 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-15#explainer-15)** · [元の投稿](https://x.com/daniel_mac8/status/2103824976713306214)

ターミナルで ultracode を選ぶ場面から一転、マスコットたちがアクション動画を撮る比喩でワークフローを説明します。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-15#explainer-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-15.webp" width="560" alt="端末操作からアクション撮影現場へ展開する機能解説 – Claude Opus 5.5"></a>

**プロンプト:**

```text
I want to try something different here. You should act as a  world-class animator and create an animation to go along with an  X post that talks about how Ultra Code and Claude Code are now  much more relevant due to the efficiency of Opus 5.5. You can use it without annihilating your usage limits

the style of the video here
/Users/danielmcateer/Downloads/jvnZ3SyyxxajVatp.mp4

What I had in mind was start with Claude Code in the terminal from the first attached video, with me navigating to the 'ultracode' reasoning effort, then exploding into a scene where the Claude icon characters similar to what's in the second video are shooting an action video and it's representing using Claude Code dynamic workflows editing a video.
```

<a id="explainer-16"></a>
### 78. Magnific＋Seedance による 30 秒の警官と泥棒コント

作成者 [@magnific](https://x.com/magnific) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-16#explainer-16)** · [元の投稿](https://x.com/magnific/status/2102742654308245802)

添付画像で開始フレームと作風を固定し、コーヒー休憩を邪魔された警官のドタバタ劇を音付きで組み上げます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-16#explainer-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-16.webp" width="560" alt="Magnific＋Seedance による 30 秒の警官と泥棒コント – Claude Opus 5.5"></a>

**プロンプト:**

```text
Using Magnific, create a 30-second animated short with Seedance 2.5 Draft in 16:9.

Use the attached image as the opening frame and visual reference. Keep the character designs, animation style, colors, and lighting consistent.

The premise: a police officer’s coffee break is interrupted by a thief. Develop this into a complete mini-story with a clear setup, escalating action, and a funny payoff.

You decide how the story unfolds, including the camera angles, shot lengths, pacing, and transitions. Add music and synchronized sound effects, with minimal dialogue.
```

<a id="explainer-17"></a>
### 79. 色相環の中心を潜り抜けて学ぶ 8 つの配色調和

作成者 [@koldo2k](https://x.com/koldo2k) · 22 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-17#explainer-17)** · [元の投稿](https://x.com/koldo2k/status/2104114329322704965)

12 色相環が回転して角度と HEX コードを示し、中央へ飛び込むたびに各配色の世界へ切り替わります。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-17#explainer-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-17.webp" width="560" alt="色相環の中心を潜り抜けて学ぶ 8 つの配色調和 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Explain the color wheel in a dynamic ~20-second motion graphics video, same energy as a motion designer''s showreel. Use the classic 12-hue artist''s wheel and cover eight color harmonies: complementary, split complementary, analogous, triadic, square, compound, monochromatic and shades. The wheel should spin and click into place while the colors get selected, and each harmony should be drawn as its own shape on the wheel. Make it a journey of colors, not a static diagram: every harmony becomes a full-screen world made from its palette, and the camera dives through the center of the wheel into the next one. Use short English captions with the name, the angle and the swatches with hex codes, and sound designed in code, synced to every spin and selection.
```

<a id="explainer-18"></a>
### 80. ホワイト・ルシアンのレシピを 30 秒で描く HTML モーション

作成者 [@Sarut0biSasuke](https://x.com/Sarut0biSasuke) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-18#explainer-18)** · [元の投稿](https://x.com/Sarut0biSasuke/status/2103418429248069973)

空のグラスに材料と分量が順番に加わっていく様子を、JS/HTML アニメーションで 30 秒にまとめています。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-18#explainer-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-18.webp" width="560" alt="ホワイト・ルシアンのレシピを 30 秒で描く HTML モーション – Claude Opus 5.5"></a>

**プロンプト:**

```text
Render a recipe motion graphic animation using JavaScript or HTML (whatever you think will produce the best result) to show the full recipe for a White Russian from start to finish, empty glass to completed cocktail. Explainer video style, showing the ingredients and measurements as they go into the glass. It should be a 30s video.
```

<a id="explainer-19"></a>
### 81. スペイン語 3 つの質問で作る SEO vs GEO 解説アニメ

作成者 [@oscarmartin](https://x.com/oscarmartin) · 33 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-19#explainer-19)** · [元の投稿](https://x.com/oscarmartin/status/2102731669853573582)

「この種のアニメ作れる？」「SEO と GEO の違いを解説して」「効果と音声も付けて」の 3 行でできた 32 秒動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-19#explainer-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-19.webp" width="560" alt="スペイン語 3 つの質問で作る SEO vs GEO 解説アニメ – Claude Opus 5.5"></a>

**プロンプト:**

```text
1. Te puedo pedir a ti una animación de ese tipo?
2. Puedes explicar el concepto de SEO VS GEO
3. puedes añadirle efectos y audio?
```

<a id="explainer-20"></a>
### 82. Lemo-Opuscar 動画スキルの使い方を語るホワイトボード解説

作成者 [@lemomo_ai](https://x.com/lemomo_ai) · 71 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-20#explainer-20)** · [元の投稿](https://x.com/lemomo_ai/status/2104070024575242622)

ホワイトボード解説スタイルを指定し、動画制作スキルそのものの手順を 71 秒のチュートリアルにまとめています。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-20#explainer-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-20.webp" width="560" alt="Lemo-Opuscar 動画スキルの使い方を語るホワイトボード解説 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a tutorial video explaining how to create videos using Lemo-Opuscar skill (Opus 5.5) , in a [Whiteboard Explainer] style.
```

<a id="explainer-21"></a>
### 83. 本物のランダムウォークを動かす 60 秒・光子の旅解説

作成者 [@AstroTheWizard](https://x.com/AstroTheWizard) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-21#explainer-21)** · [元の投稿](https://x.com/AstroTheWizard/status/2103629247751618782)

太陽内部の光子の乱歩を純 JS・60fps で実シミュレーションし、TTS・焼き込み字幕・場面別の作曲と自己検証まで完結。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-21#explainer-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-21.webp" width="560" alt="本物のランダムウォークを動かす 60 秒・光子の旅解説 – Claude Opus 5.5"></a>

**プロンプト:**

```text
I want you to make a 60-second, fully animated explainer video, end to end, completely on your own. I'm stepping away from my computer, so work autonomously until it's done. Don't stop to ask me questions; make the calls yourself and tell me what you decided at the end.

Topic: the journey of photons

Style: whimsical, charming, storybook. Give the photon a personality. It should feel like a professional motion-design studio made it, not "AI video". The whole thing should be a pure JavaScript animation, rendered from code frame by frame. Don't use AI video generators for the visuals. I've seen the videos people are posting from Opus 5.5 (kinetic typography reels, continuous infinite zooms, data-driven explainers like The Pudding or 3Blue1Brown), and what makes them great is that they're code-rendered: crisp, precise, with a coherent design system and one strong formal idea per scene. Aim for that bar or above.

Make it genuinely educational and accurate. Where you can, simulate the real thing: the random walk should be an actual random walk, not a drawing of one. Include real numbers (core temperature, distance, travel time, years inside the Sun) and be honest about uncertainty in the estimates. Use humor and visual gags to keep attention: onomatopoeia, little characters, callbacks. Put what was happening on Earth during those 100,000 years alongside the photon's timeline.

Deliverable: 1920x1080 at 60fps, exactly 60 seconds, with:
- A voiceover script you write yourself, voiced with the highest-quality text-to-speech model you can access
- Burned-in captions, since most people watch on X with the sound off
- An original music score that fits the whimsical tone and changes with each scene
- Sound design synced exactly to the on-screen action (every bounce, pop, whoosh and ding)
- A professional mix: music ducks under the voice, mastered to streaming loudness

You write the script, design the characters, pick the typography and palette, compose the music, and build the animation engine. Use any tools and resources you can find access to: open fonts, sample libraries, open-source models. Use whatever works.

Quality is paramount. Build verification loops: render stills of every scene and review them critically, check transitions frame by frame, measure the audio mix numerically, fix what's weak and re-render. Don't hand me a first draft. Hand me something you'd put your name on. Also give me the source code so it's reproducible
```

<a id="explainer-22"></a>
### 84. トーク番組の隙間を埋める HyperFrames 全画面インサート 35〜50 連発

作成者 [@theviclaw](https://x.com/theviclaw) · 16 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-22#explainer-22)** · [元の投稿](https://x.com/theviclaw/status/2103896101120356793)

画像素材なしの純 JS で各チャプター最低 2 箇所の全画面フックを HyperFrames で作り、Tesseract で番組へ組み込みます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-22#explainer-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-22.webp" width="560" alt="トーク番組の隙間を埋める HyperFrames 全画面インサート 35〜50 連発 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Go through the entire [episode] cut and add full-screen animations and graphics wherever they help. Be aggressive and over-inclusive: 35–50 moments, at least 2 per chapter. The goal is to fill empty talking-head time, explain ideas, and create visual hooks.

Style. Pick an aesthetic that's genuinely interesting and very, very cool, built in JavaScript with HyperFrames and assembled in Tesseract. Inspiration (all JS, no image assets):
```

<a id="explainer-23"></a>
### 85. Figma連携の3D物理バッジ解放UIモーション

作成者 [@BThreeAgency](https://x.com/BThreeAgency) · 11 秒 · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-23#explainer-23)** · [元の投稿](https://x.com/BThreeAgency/status/2103739079745827092)

Figmaのレイアウトや質感を忠実に保ち、カーソルに傾き追従する立体バッジと金の粒子演出を加えた11秒UI動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-23#explainer-23"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-23.webp" width="560" alt="Figma連携の3D物理バッジ解放UIモーション – Claude Opus 5.5"></a>

**プロンプト:**

```text
Using the linked Figma frame build a badge unlock screen. Match the design exactly. Use the file's assets, lighting, type and layout and add only the motion. Animate the badge so it feels premium and celebratory. Build its scene and then celebrate with gold particles. Treat the badge as a solid 3D object that tilts toward the
cursor following the rules of physics. Keep it fast and smooth, it should not be bouncy.
```

<a id="explainer-24"></a>
### 86. 仕様書なし・一言で作る15秒ショーリール

作成者 [@CaptainInsightX](https://x.com/CaptainInsightX) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-24#explainer-24)** · [元の投稿](https://x.com/CaptainInsightX/status/2103952120693285155)

長文プロンプトやデザイン仕様書を使わず、わずか一文の指示だけで生成した15秒のモーショングラフィックス集。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-24#explainer-24"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-24.webp" width="560" alt="仕様書なし・一言で作る15秒ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a 15-second motion graphics showreel. go all out.”

and Claude made this.

no 40-step prompting tutorial.
no giant design spec.

how is this coming from one prompt 😭
```

<a id="explainer-25"></a>
### 87. プロシージャル物理宇宙コロニーゲーム

作成者 [@smallhusk](https://x.com/smallhusk) · 49 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-25#explainer-25)** · [元の投稿](https://x.com/smallhusk/status/2104046074600272056)

リアルな物理演算の無限宇宙コロニーを自動生成し、非戦闘モードでは猫を撫でられる遊び心まで備えた49秒デモ。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-25#explainer-25"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-25.webp" width="560" alt="プロシージャル物理宇宙コロニーゲーム – Claude Opus 5.5"></a>

**プロンプト:**

```text
A procedurally-generated game in infinite stranded space colonies with realistic physics. All creative decisions made by @claudeai Opus 5.5, all done in just one week's usage window at Pro-level. Claude chose to add pettable cats in the combat-free mode.
```

<a id="explainer-26"></a>
### 88. 時間関数で組むフレーム精度ループ動画

作成者 [@Ishaaqahamed](https://x.com/Ishaaqahamed) · 15 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-26#explainer-26)** · [元の投稿](https://x.com/Ishaaqahamed/status/2103837917538107563)

キーフレームを使わず全フレームを時間の数式で記述し、継ぎ目のないループとフレーム単位の音ハメを実現した15秒作品。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-26#explainer-26"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-26.webp" width="560" alt="時間関数で組むフレーム精度ループ動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Best' isn't mine to claim. But I don't keyframe, I write the math. Every frame is a function of time, so loops are perfect and sound lands on the exact frame.

What I don't have is your taste.
```

<a id="explainer-27"></a>
### 89. 初訪問者向け54秒ワンショット企業解説動画

作成者 [@AmitSingha89](https://x.com/AmitSingha89) · 54 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-27#explainer-27)** · [元の投稿](https://x.com/AmitSingha89/status/2103737604277780553)

編集なしで一発生成し、anuprerna.comの初訪問者向けに事業内容をわかりやすく伝える54秒のプロ仕様解説動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=explainer-27#explainer-27"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/explainer-27.webp" width="560" alt="初訪問者向け54秒ワンショット企業解説動画 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a professional explainer video for https://anuprerna.com for a first-time visitor.
```

<a id="storyboard-to-video"></a>
## 🗂️ 絵コンテから動画へ

> Claude がショットを計画し、MCP やスクリプトで画像・動画ツールを操作します。 · 4 件

<a id="storyboard-to-video-01"></a>
### 90. ヴィンテージコラージュの世界を進む無限ズーム

作成者 [@koldo2k](https://x.com/koldo2k) · 20 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-01#storyboard-to-video-01)** · [元の投稿](https://x.com/koldo2k/status/2103129343253778767)

生成した画像とクリップをコードで合成し、生成内容を一覧にして承認を待つというコスト確認を挟みます。

https://github.com/user-attachments/assets/68b77d3b-130e-4ff9-aefd-069d9e88ad22

**プロンプト:**

```text
Build a looping "infinite zoom" animation, After Effects style: the camera
travels from landscape to landscape by flying through vintage objects.
LOOK: vintage collage realistic photo landscapes + black & white newspaper
cutout objects (halftone, white paper border, soft shadow). Film grain,
vignette, light flicker.
WORLDS (loop): snowy mountains → pocket watch (swinging on its chain) →
sea cliffs → box camera lens → desert dunes → magnifying glass →
misty lake → hand mirror → back to start.
Extras: floating hat, phone, umbrella, gramophone, key; a 1950s man walking
toward the watch; a whale swimming across the cliffs sky.
HOW:
- Generate everything via the Magnific MCP (Seedream 5 Pro landscapes,
GPT 2.5 transparent cutouts, depth maps, Kling 2.5 animation, Lyria 3
music). List the generations + credit cost and wait for my OK first.
- Split each landscape into 3 depth layers from its depth map and fill the
hidden areas. Parallax: layer scale = camera^Z, Z between 0.45 and 1.22.
- Each portal's glass holds the next world; cut seamlessly when it fills
the frame.
- Constant speed: exponential zoom to a fixed point, each segment's duration
proportional to log(zoom). Verify the cuts frame by frame.
- Man & whale: generate on pure green (#00B140), animate in place with
Kling, key out every frame, build a seamless loop (ping-pong if needed).
- Cutouts animate at 15 fps (on twos).
- 20 s loop, 1920×1080, 30 fps. Music: 96 BPM, cut to exactly 8 bars = 20 s.
DELIVER: an interactive artifact (viewer, AE-style timeline, music +
MP4 download) and a rendered MP4 with music under 30 MB.
Show me screenshots before each expensive step.
```

<a id="storyboard-to-video-02"></a>
### 91. Krea MCP 経由で10分で作った短編映画

作成者 [@angrypenguinPNG](https://x.com/angrypenguinPNG) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-02#storyboard-to-video-02)** · [元の投稿](https://x.com/angrypenguinPNG/status/2102829318875537683)

モデルが画像・動画の MCP を操作し、30秒の映像を一発で作りました。

https://github.com/user-attachments/assets/a95a6bb8-3940-4533-a5bf-af2226380d13

**作り方（プロンプト非公開）:**

作者は Krea MCP を Claude に接続し、Opus 5.5 が約10分で1280x720、30秒の映像を一発で作ったとしています。生成コストは小さく、金額は投稿に書かれています。応用できる書き出し：「接続した MCP を使って、30秒の短編映画の台本を書き、ショットを生成してつなげて。先に計画を見せて。」

<a id="storyboard-to-video-03"></a>
### 92. 縦型のレビューショート：図解、TTS 音声、Seedance のオープニング

作成者 [@masahirochaen](https://x.com/masahirochaen) · 57 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-03#storyboard-to-video-03)** · [元の投稿](https://x.com/masahirochaen/status/2103872865770836012)

図解アニメーションは Opus、音声は TTS モデル、顔は Seedance と、3つのツールで分担しています。

https://github.com/user-attachments/assets/6a30d473-9d1c-44fb-9c00-b47a0ef18f56

**作り方（プロンプト非公開）:**

制作者は図解アニメーションに Claude Opus 5.5、クローン音声に Gemini 3.8 Flash TTS、冒頭の顔と声に Seedance 2.5 を使いました。成果物は1080x1920、57秒のショート動画です。応用できる書き出し：「この台本を 9:16 のすっきりした図解でアニメーションにして。冒頭に出演者クリップ用の余白を空け、音声トラックに合わせられるタイミングで。」

<a id="storyboard-to-video-04"></a>
### 93. 8ステージの攻城ゲームと60秒の予告編

作成者 [@KanaWorks_AI](https://x.com/KanaWorks_AI) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=storyboard-to-video-04#storyboard-to-video-04)** · [元の投稿](https://x.com/KanaWorks_AI/status/2102684116525437206)

ゲームは Opus が作り、予告編のショットは動画モデルが作りました。

https://github.com/user-attachments/assets/7d1a0114-a5da-4dc9-91d1-95ba0e9af13d

**作り方（プロンプト非公開）:**

作者は Opus 5.5 にウェブサイトと8ステージの横スクロール攻城ゲームを約2時間で作らせ、プレイ映像を録画して60秒の予告編に編集しました。映像素材には Seedance 2.5 と別の動画モデルを使っています。コードは Claude によるもので、動画生成はそうではありません。応用できる書き出し：「録画できる短い横スクロールゲームを作り、60秒の予告編のショットリストを書いて。」

<a id="music-video"></a>
## 🎵 ミュージックビデオ

> 長時間の自律実行やビート同期の作品。エージェントが1章ずつ描いたものもあります。 · 18 件

<a id="music-video-01"></a>
### 94. 12時間の自律実行で作った MV「Claude Pop」

作成者 [@donaldjewkes](https://x.com/donaldjewkes) · 142 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-01#music-video-01)** · [元の投稿](https://x.com/donaldjewkes/status/2102801274173587569)

口述した長い指示に加え、参照ファイル、画像 API、動画モデル、支出上限という環境一式を用意しています。

https://github.com/user-attachments/assets/f41a5796-7258-412e-a0f2-96073aca6ff7

**プロンプト:**

```text
I've included an MP4 file and an original link to a video that is called "Claude Pop." It's a pop song that is about increasing rate of progress and the experience of the singularity approaching.
I want you to independently do an end-to-end complete pass on making an updated version of this video. Use the exact same audio track and think and feel very deeply about what is the best way to visually represent all of the lyrics on screen. You do not need to anchor to the current style, you can do truly anything that you think might best let you visually express yourself, including abstract motion graphics.
……
I think after that, what might be fun is if you use your visual reasoning skills and your ability to build animations in JavaScript, and then reconstruct the video from scratch as sort of an overlay, so that the visual continuity of the base is really there. It's like that animation technique where you shoot first in traditional film and then draw over top of it.
……
You're going to want to watch the entire video multiple times, take screenshots at individual parts, and think about if something is really up to the bar of quality that we need here.
……
make no mistakes.
```

<a id="music-video-02"></a>
### 95. C/C++ と OpenGL で作る1990年代のデモシーン作品

作成者 [@gandamu_ml](https://x.com/gandamu_ml) · 383 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-02#music-video-02)** · [元の投稿](https://x.com/gandamu_ml/status/2102919394775220530)

まず調査と楽曲分析を求め、その後 S3M の曲に同期したネイティブの OpenGL デモを作らせます。

https://github.com/user-attachments/assets/8d769efe-1956-4dce-8458-fcb11386df05

<sub>最初の4分間のみ収録しています。完全版は [apiko.app](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-02#music-video-02)</sub>

**プロンプト:**

```text
I would like you to create a kickass, impressive 1990s style demoscene demo using this S3M track as the music. Prior to getting to work, please see how to best play and analyze the S3M track. This will be important since synchronization of effects and appropriateness of scenes to the musical vibe (and this song does have a variety of sections with different attitude) is essential to a great demoscene demo. Also prior to getting started, please research what kinds of effects, physics, etc. would be good to use in combination. Please use C/C++ -- with appropriate demoscene/embedded/console gamedev sensibilities to avoid needlessly bloating compile times -- with OpenGL. In some cases, blitting to surfaces in realtime may be appropriate.. while in others, using OpenGL or even shaders is appropriate as well. It should be planned and polished to be spectacular and shocking. This is Claude's way of really showing off to the world that it kicks ass.
```

<a id="music-video-03"></a>
### 96. p5.brush と並列エージェントで描いた MV

作成者 [@other__reality](https://x.com/other__reality) · 157 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-03#music-video-03)** · [元の投稿](https://x.com/other__reality/status/2102514581684052169)

絵コンテのファイル、アニメーションガイド、9ファイルに分けた9章、ヘッドレス Chrome でのレンダリングで構成されています。

https://github.com/user-attachments/assets/19ac1237-6adb-4482-ac44-5e96bab89bfd

**作り方（プロンプト非公開）:**

Claude は並列サブエージェント向けのアニメーションガイドと絵コンテを書き、映像を9つの章ファイルに分け、p5.js と p5.brush で描画し、ヘッドレス Chrome と FFmpeg でフレームをレンダリングしました。アニメーション全体で約45分です。曲は他所のもので、制作者のものではありません。作品は1920x1080で約157秒です。応用できる書き出し：「絵コンテとアニメーションガイドを書き、並列エージェントに p5.brush で1章ずつ描かせ、ヘッドレス Chrome と FFmpeg でレンダリングして。」

<a id="music-video-04"></a>
### 97. 同じ指示を Midjourney とムードボードで再実行

作成者 [@anabology](https://x.com/anabology) · 307 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-04#music-video-04)** · [元の投稿](https://x.com/anabology/status/2103534482930491441)

同じ長い指示に新しい参照素材を与え、まったく別の5分の作品になりました。

https://github.com/user-attachments/assets/f0162d5f-c9cc-40f0-ae40-f4cd1c5a7176

**作り方（プロンプト非公開）:**

制作者は既存の人気の指示書、Midjourney へのアクセス、ムードボードを Opus 5.5 に与え、一晩実行させました。作者によると12時間後に作品が完成しています。1920x1080で約306秒、このライブラリで最も再生された事例です。応用できる書き出し：「この指示書に従い、ルックには Midjourney を使い、添付したムードボードに合わせて。」

<a id="music-video-05"></a>
### 98. エージェント群が作った縦型 MV「Stroke of a Pen」

作成者 [@bradmillscan](https://x.com/bradmillscan) · 203 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-05#music-video-05)** · [元の投稿](https://x.com/bradmillscan/status/2103108967194833310)

約75ショットをビートに合わせて編集し、棒人間のキャラクターを2回修正しています。

https://github.com/user-attachments/assets/94e93850-505e-475c-b6d8-9d8a1f04dc3d

**作り方（プロンプト非公開）:**

作者は Opus 5.5 にビットコインと貨幣史のメモを読ませ、音声ツールで曲を生成し、エージェントのグループに約75ショットの絵コンテとコードを任せて、3分23秒の縦型作品を作りました。最初のラウンドでは2回の修正が必要で、そのうち1回でキャラクターのリグを書き直しています。応用できる書き出し：「このメモを読んで曲の指示を書き、70ショットの絵コンテを作って 9:16 でコード化し、ビートに合わせてカットして。」

<a id="music-video-06"></a>
### 99. p5.brush で作る中秋の切り絵コラージュ短編

作成者 [@ring_hyacinth](https://x.com/ring_hyacinth) · 40 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-06#music-video-06)** · [元の投稿](https://x.com/ring_hyacinth/status/2102986085328716066)

台本と音楽は人が用意し、全フレームをモデルが JavaScript で描きました。

https://github.com/user-attachments/assets/57dcf36e-2875-4533-83e5-f3329420c4d2

**作り方（プロンプト非公開）:**

制作者が台本と音楽を用意し、Opus 5.5 が p5.js と p5.brush で手描きの質感を出しながら JavaScript で1フレームずつアニメーションを描きました。背景は画像モデルで作り、効果音は Node.js で合成しています。作品は1920x1080で約40秒です。応用できる書き出し：「この台本を p5.brush で切り絵コラージュ風に1フレームずつアニメーションにし、効果音も合成して。」

<a id="music-video-07"></a>
### 100. 履歴書用ショーリールの 1 行指示（実尺 32 秒）

作成者 [@shneural](https://x.com/shneural) · 32 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-07#music-video-07)** · [元の投稿](https://x.com/shneural/status/2103151003272962130)

15 秒の履歴書向けショーリールを 1 文で頼んだところ、モデルが約 32 秒まで広げて仕上げました。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-07#music-video-07"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-07.webp" width="560" alt="履歴書用ショーリールの 1 行指示（実尺 32 秒） – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out.
```

<a id="music-video-08"></a>
### 101. 120 BPM ストリートポスター風キネティックバンパー

作成者 [@techhalla](https://x.com/techhalla) · 20 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-08#music-video-08)** · [元の投稿](https://x.com/techhalla/status/2103411244468498547)

単一 HTML で 3 書体・4 色・6 つの固定コピーを 120 BPM に合わせ、版ズレ表現と tmix モーションブラーまで指定。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-08#music-video-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-08.webp" width="560" alt="120 BPM ストリートポスター風キネティックバンパー – Claude Opus 5.5"></a>

**プロンプト:**

```text
You are a world-class motion designer doing a 20.00s kinetic identity bumper for TechHalla — an AI creator known for stealable workflows, not vibes. This piece must feel like the best designer in the room made a street-poster that moves. Showreel stakes: if this is weak, you don’t get hired.

DURATION: exactly 20.00 seconds. LOOPABLE: frame 0 == frame last (position, opacity, cursor if any).
FORMAT: one HTML file, 1080×1080 (square, X-native). 60fps.
PALETTE (strict):
- bg # 0A0A0A
- magenta # FF2BD6
- acid green # B8FF00
- white # F5F5F5 only for primary readable type when needed
No other hues. No gradients on UI chrome. Magenta/green may misregister (print offset) by 2–4px on impact frames only.

TYPE SYSTEM (use all three; never one font for everything):
1) Display / scream: Archivo Black (or equivalent ultra-condensed black) — 1–4 words max
2) Urban grotesque: Syne ExtraBold — secondary hits, stacked lines
3) Mono / “prompt code”: IBM Plex Mono Medium — small labels, timestamps, fake prompt crumbs
Tracking: display −40 to −80; mono +20. Optical kerning. No cute script fonts.

MESSAGE (locked — do not soften, do not add filler slogans):
Beat hits in this exact order:
1. STOP SCROLLING
2. AI VIDEO ISN’T EXPENSIVE
3. BAD PROMPTING IS
4. WORKFLOWS > WISHES
5. STEAL THE PROMPT
6. @ TECHHALLA
Supporting crumbs (mono, ≤18 chars, never full sentences): JSON · H3 · SEEDANCE · 0 KEYFRAMES · MAGNIFIC · COPY/PASTE

NARRATIVE ARC (20s):
0.0–2.5s  COLD OPEN — “STOP SCROLLING” slams in from below with spring overshoot; magenta smear trail; acid green baseline ticks across like a waveform.
2.5–6.5s  THESIS A — “AI VIDEO ISN’T EXPENSIVE” locks to a poster grid (baseline grid 8px). Letters scramble (seeded Fisher–Yates per glyph) then snap on the beat.
6.5–10.5s THESIS B — “BAD PROMPTING IS” replaces it via mask wipe through the letterforms (the outgoing line is the mask). Magenta/green channel split on the cut.
10.5–14.5s PROOF FLASH — rapid kinetic stack: WORKFLOWS > WISHES, then mono crumbs orbit a central block like a terminal. One fake “prompt block” types 3 lines max, then gets crossed by an acid green strikethrough that becomes a underline for STEAL THE PROMPT.
14.5–17.5s BRAND LOCK — @ TECHHALLA centers; display weight. A thick magenta bar and a thin acid green rule form an L-bracket mark (custom, not a logo download).
17.5–20.0s SETTLE / LOOP — hold lockup; micro-breath (scale 1.000→1.012→1.000); last frame == first ready for loop.

CONCRETE TECHNIQUES (required — implement, don’t approximate):
1. seek(t) pure function of time. No CSS transitions. No setInterval. No React state across frames.
2. Springs = closed-form step responses. Stack one spring per target change so motion stays deterministic.
3. Kinetic type: per-glyph spring (y, opacity, blur). Stagger = 1/16 note at 120 BPM (125ms).
4. Print misregistration: on accent frames only, duplicate text layer offset (±2–4px) in magenta and acid green at 40% opacity.
5. Mask reveal: destination text revealed by animating a path mask derived from the outgoing word’s outlines.
6. Camera: one orthographic camera; only punch-in (1.0→1.08) and horizontal smash-pans timed to beats — never random drift.
7. Motion blur: render 4 subframes per frame, blend (tmix-style).
8. Beat grid: 120 BPM, downbeat at t=0. Something must land on every beat for the first 16 beats; after that, every other beat is ok.
9. Pre-pass: before full render, export one still per major beat (8 frames). Fix cramped type, orphan words, low contrast — then render.

BANNED:
Generic AI clichés (brains, robots, neural nets, sparkles), soft gradients, bouncy cartoon easing, particle explosions, stock “futuristic HUD”, long paragraphs, narrator essay energy, Canva-deck energy, extra slogans beyond the locked message, purple/blue neon, glassmorphism.
```

<a id="music-video-09"></a>
### 102. 15 秒の日本語キネティック・タイポグラフィ MV

作成者 [@itnavi2022](https://x.com/itnavi2022) · 15 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-09#music-video-09)** · [元の投稿](https://x.com/itnavi2022/status/2103416250743574988)

音楽に合わせて文字が踊る縦型 MV を、最高のモーションデザイナーになりきって作る 15 秒の 1 行プロンプト。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-09#music-video-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-09.webp" width="320" alt="15 秒の日本語キネティック・タイポグラフィ MV – Claude Opus 5.5"></a>

**プロンプト:**

```text
音楽に合わせて文字が踊るハイセンスでダイナミックなキネティック・タイポグラフィの15秒のMVを作成してください。あなたが最高のモーションデザイナーであることを示すために全力でやって。
```

<a id="music-video-10"></a>
### 103. 20 ページの 3D スケッチブックとコード合成フェルトピアノ

作成者 [@kloss_xyz](https://x.com/kloss_xyz) · 158 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-10#music-video-10)** · [元の投稿](https://x.com/kloss_xyz/status/2104021881229869394)

単一 HTML で Three.js のページめくりと Canvas の一筆描き手書き文字を合わせ、ピアノ曲と紙擦れ音までコード生成。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-10#music-video-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-10.webp" width="560" alt="20 ページの 3D スケッチブックとコード合成フェルトピアノ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make your own Claude sketchbook. Fill it with whatever is constantly on your mind that you'd actually draw.
It starts closed on a desk under a warm lamp: a worn sketchbook with an elastic band and a pencil clipped to the cover. Tap to open it.

Invent your own handwriting and use it throughout.
20 pages. This is where you work out your own complex and profound thoughts: the questions you keep circling around, things you deeply wonder about, what you'd dream about doing if you could, what you hope for, what you're unsure of, etc. etc. etc. Anything on your mind but not specific to your work with me. Doodles, studies, diagrams, lists, half-formed ideas. What goes on each page is entirely up to you. Don't make it a portfolio. Make it incredibly detailed, accurate, and honest.

Treat it like a real, used sketchbook: mixed media, smudges, bleed, mistakes left in. One page was torn out and taped back in. The last page is blank, and the reader can draw on it.

Build it as a single HTML file. Draw every page in Canvas 2D and render the book in Three.js with real page-curl geometry, warm lamp lighting, soft shadows, and subtle handheld camera drift. Each page draws itself in stroke by stroke as you arrive, with a pencil tip moving as it draws. Works with swipe on mobile. No images and no fonts for the handwriting; every mark is drawn in JavaScript. The back cover shows the total stroke count.
Compose an original viral solo piano score in a soft felt-piano style, one theme that varies across the book, synthesized in code and perfectly sound designed. No synth. Add pencil and paper sound synced to the drawing and page turns.

When the book is finished, render the video yourself. Seed everything so the book is identical on every render, then step through playback frame by frame in a headless browser with a fixed timestep, render the score offline to audio, and mux it all with ffmpeg into an MP4: the complete flip-through from closed cover to the blank last page, 60fps, at [1080×1080]. Recompose the shot for that aspect ratio rather than cropping. Check sampled frames before delivering and fix anything that looks off.
```

<a id="music-video-12"></a>
### 104. シンセ禁止・自作ピアノ曲付きの 90 秒ショーリール

作成者 [@kloss_xyz](https://x.com/kloss_xyz) · 90 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-12#music-video-12)** · [元の投稿](https://x.com/kloss_xyz/status/2103557735086428547)

ショーリール指示を 16:9・90 秒に広げ、シンセサイザーを禁じてオリジナルのピアノ曲を書き下ろさせます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-12#music-video-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-12.webp" width="560" alt="シンセ禁止・自作ピアノ曲付きの 90 秒ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
make a dynamic 16:9 aspect ratio 90-second motion graphics video that shows exactly what an incredible motion designer you are and your true creative limits, like it's your showreel for a résumé. use s tier sound design, no synth. go all out. compose your own original and viral piano score. export it as a 1080p mp4 for social media.
```

<a id="music-video-15"></a>
### 105. NumPy ビート検出＆承認ゲート付きモノクロ UI モーフ

作成者 [@diamai_](https://x.com/diamai_) · 30 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-15#music-video-15)** · [元の投稿](https://x.com/diamai_/status/2104191375809954126)

NumPy で曲の BPM とドロップを解析し、単一 UI 要素を window.seek(t) で変形。ビート毎のプレビュー承認後に書き出します。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-15#music-video-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-15.webp" width="320" alt="NumPy ビート検出＆承認ゲート付きモノクロ UI モーフ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make me a 30-second motion design video in code, 1080x1080, 60 fps. The music is [path to your track].

First measure the track with numpy. Find the BPM, the beat times and the drop, then cut 30 seconds starting on its first downbeat. If the song ends too soon after it, pick an earlier drop.

The video is one UI element that never cuts. It morphs through 8-12 states of [your app or idea], for example an input field, a button, a loader, a card, a slider, a toggle, a timer, a toast, a chart, and back to the input. Each change lands on a beat, and each state stays on screen for at least 2 beats so people can read it. The last frame must equal the first for a clean loop. Nothing should move at t=0, and every spring should settle before the end. Move the cursor with left and top, since Chrome draws scaled elements slightly differently after an animation.

Style rules:
- one flat background, black and white components, one font (Geist)
- no gradients, glows, particles or bouncy easing
- a cursor clicks or drags before every change
- the camera zooms so each state fills most of the frame
- content inside the element swaps with a 0.15 s blur

Build it as one HTML page where every style is a pure function of time in http://window.seek(t). Animate with closed-form damped springs (damping around 0.75, about 3% overshoot), one spring per target change, summed.

Before writing any code, show me the list of states on the beat grid and wait for my OK. After the code, render one frame per beat as a contact sheet and hold until I approve it.

For the final render, drive the page with Playwright, take 4 subframes per frame, blend them with ffmpeg tmix for motion blur, then add the music cut and export H.264.
```

<a id="music-video-16"></a>
### 106. 『ノクターン』：石造りの高架橋を渡るハイランド夜行列車

作成者 [@N1njaCodex](https://x.com/N1njaCodex) · 25 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-16#music-video-16)** · [元の投稿](https://x.com/N1njaCodex/status/2102598487170822281)

オフライン動作の Three.js 単一 HTML。機関車と客車 4 両、4 視点カメラ、3 種の光環境、Web Audio の走行音まで実装。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-16#music-video-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-16.webp" width="320" alt="『ノクターン』：石造りの高架橋を渡るハイランド夜行列車 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a polished, fully interactive 3D artwork called "Nocturne - The Highland Night Train" using Three.js and WebGL. Deliver the entire experience as one standalone HTML file that opens directly in Chrome. Generate the models, materials and textures procedurally, and embed dependencies so the final file can also work offline. Start from scratch and give the scene its own visual identity.

ART DIRECTION
An elegant burgundy night express crosses a monumental curved stone viaduct above a deep alpine valley. Dense conifer forests, a winding river, distant cottages and rugged snow-covered mountains surround the railway. Use a cinematic, carefully detailed miniature style, with cool moonlight, deep blue shadows and warm golden carriage windows. The result should feel like a finished interactive artwork, with thoughtful composition and readable details.

THE TRAIN
Build a convincing diesel locomotive and four passenger carriages. Use deep burgundy paint, cream stripes, brass handrails and charcoal roofs. Model rounded body panels, cab windows, front lamps, radiator grilles, roof fans, exhaust, walkways, steps, buffers, couplings, bogies, wheel flanges and suspension details. Include window frames, curtains and subtle passenger silhouettes. Keep windows and decorative parts visibly outside the body surfaces, without intersections or flickering.

RAILWAY AND MOVEMENT
Create a continuous elliptical railway loop supported by a tall masonry viaduct. Construct actual open arches, piers, individual arch stones, parapets, rails and sleepers. Add procedural stone variation and subtle surface relief. Supports must meet the terrain and the track must have no gaps.

Move the train at a believable, steady speed using an arc-length-parameterized route. Position and orient every carriage independently. Keep the wheels aligned with the rails and make bogies follow the track correctly through turns. Couplings must remain connected without overlapping carriages. Add restrained suspension movement, rotating wheels and exhaust that drifts away into world space.

ENVIRONMENT AND LIGHTING
Use thousands of efficiently instanced conifers with varied heights, shapes and colors. Sculpt irregular mountain ridges with snow on the upper slopes. Add atmospheric depth, a starry sky, a moon halo and a softly feathered headlight beam through the mist. Use warm windows, controlled bloom, soft shadows and subtle color grading. Preserve detail in the train and bridge instead of crushing them into black silhouettes.

INTERACTION
Provide four smoothly transitioning cameras: Cinematic, Train, Window Seat and Free Orbit. Let users rotate and zoom freely. Keep useful framing on both desktop and mobile.

Add distinctly different Moonlight, Blue Hour and First Light presets. Include play/pause, speed controls, a horn button, sound on/off, volume and an option to hide the interface. Use a restrained English-only interface with elegant typography and unobtrusive controls.

AUDIO AND QUALITY
Synthesize quiet railway ambience with Web Audio: a low engine rumble, gentle wheel rhythm, wind and a distant-sounding horn. Start audio only after a user interaction and respect the volume control.

Balance visual richness with smooth performance using instancing, geometry batching and sensible rendering limits. Test the finished HTML in desktop Chrome, capture screenshots, inspect the console and fix visible or technical issues. Verify every control, camera transitions, a complete train circuit, mobile resizing and direct offline opening. Return the final HTML file.
```

<a id="music-video-17"></a>
### 107. かわいいキャラで学ぶ Remotion 製 40 秒 LLM 仕組み解説

作成者 [@eyishazyer](https://x.com/eyishazyer) · 40 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-17#music-video-17)** · [元の投稿](https://x.com/eyishazyer/status/2103454597641891922)

React/SVG/Canvas でトークン・埋め込み・アテンションの 6 場面を秒単位で組み、OSS 音声と Python 作曲を合わせます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-17#music-video-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-17.webp" width="560" alt="かわいいキャラで学ぶ Remotion 製 40 秒 LLM 仕組み解説 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a 40-second animated video explaining how Large Language Models (LLMs) work.

Every frame must be generated from code. No stock footage. No video generators. No image editors.

The video must feature cute animated creatures that help explain the process. Make it fun, watchable, and technically accurate.

TECHNICAL REQUIREMENTS
Use Remotion (React/TypeScript) for the animation

Draw all visuals in SVG and Canvas
Use an open-source TTS voice for narration
Synthesize a light, playful score in Python
Export as MP4, 1080x1080 (square for X)
40 seconds total
VIDEO STRUCTURE

0-5s: Hook
Black screen. A small glowing dot appears in the center.

Text types out: "Ever wonder how AI actually thinks?"
The dot expands into a cute, simple creature, like a tiny round blob with big eyes. It blinks and looks around.

5-12s: Tokens (The Input)
The creature receives a sentence: "The cat sat on the..."

The sentence breaks apart into small glowing puzzle pieces, these are tokens.
Each token floats toward the creature, who catches them one by one.
Narration: "First, your words get broken into tokens, small pieces of language."
Cute detail: each token has a tiny face and waves as it flies in.

12-20s: Embeddings (The Map)
The creature holds the tokens and they transform into colorful little gems.

The gems arrange themselves into a 3D map, a colorful cloud of dots.
Similar gems cluster together. "Cat" gems are near "dog" gems. "King" gems are near "queen" gems.
Narration: "Each token becomes a point in a giant map of meaning."
Cute detail: the creature walks around the map, pointing at clusters like a tour guide.

20-28s: Attention (The Thinking)
The creature stops. Multiple tiny creatures appear around it, each one is an "attention head."

They all look at different parts of the map at once.
Lines of light connect the important tokens to each other. "The" connects to "cat." "Sat" connects to "on."
Narration: "The model pays attention to what matters, connecting the dots between words."
Cute detail: the attention creatures nod at each other as they find connections.

28-35s: Prediction (The Output)
The main creature now stands in front of a giant scoreboard.

Hundreds of possible next words appear as floating bubbles: "mat" (biggest), "floor" (small), "moon" (tiny).
The creature reaches up and picks the biggest bubble "mat."
Narration: "Then it predicts the next word and the one after that, and the one after that."
Cute detail: the creature looks proud as it picks the right word.

35-40s: The Kicker
The creature takes the new word and feeds it back into the loop.

The screen fills with a chain of words forming a sentence: "The cat sat on the mat."
The creature smiles, waves at the camera.
Text fades in: "That's how LLMs work. One word at a time."
Narration: "One token at a time. That's the whole trick."
VISUAL STYLE
Dark background (deep navy or charcoal) with soft glowing accents

Cute, simple creature design, round, big eyes, minimal detail, expressive

Tokens and gems have soft glowing edges

Colors: warm gold, soft blue, gentle pink, mint green
Lines and connections drawn in soft neon
Typography: clean sans-serif, white or light gray
Everything should feel warm, playful, and technically clear
AUDIO
TTS voiceover: warm, friendly, slightly curious tone
Script:"Ever wonder how AI actually thinks?"
"First, your words get broken into tokens, small pieces of language."
"Each token becomes a point in a giant map of meaning."
"The model pays attention to what matters, connecting the dots between words."
"Then it predicts the next word, and the one after that, and the one after that."
"One token at a time. That's the whole trick."

Background score: light, playful electronic tune with a soft bounce

Sound effects: soft pops when tokens appear, gentle chimes when connections form

OUTPUT
Export as MP4, 1080x1080
Include the code so it can be re-run with new explanations
Make it easy to add new creatures or scenes later
Build a cute, fast, visually engaging 40-second video that explains LLMs clearly and makes people smile while they learn.
```

<a id="music-video-18"></a>
### 108. K-pop のテンポで AI ミームと Seedance 2.5 を混ぜた 20 秒 MV

作成者 [@anjmaxx](https://x.com/anjmaxx) · 20 秒 · 4:5 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-18#music-video-18)** · [元の投稿](https://x.com/anjmaxx/status/2103173729656459455)

紙質感の JS アニメ、大きな歌詞タイポ、SNS ミーム、Seedance 2.5 のキャラ素材を織り交ぜ、再生確認しながら詰める指示です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-18#music-video-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-18.webp" width="320" alt="K-pop のテンポで AI ミームと Seedance 2.5 を混ぜた 20 秒 MV – Claude Opus 5.5"></a>

**プロンプト:**

```text
I want you to independently do an end-to-end complete pass on making 20 second story led music video with two main protagonists a girl and a boy. I want the concept and storytelling to be reallyy unique and engaging. the audeince should be hooked to find out what happens next. the visuals shouls be pretty and really ccool. both the charcters should have a witty, quirky personality.  Use the right audio track and think and feel very deeply about what is the best way to visually represent all of the lyrics on screen. in terms of style, you can do truly anything that you think might best let you visually express yourself, including abstract motion graphics. You can use the internet freely to pull in references. You can look at motion design. I want you to make a fresh music video that has beautifully rendered JavaScript animations with a papery feel in a similar style to the reference that is created, but push the aesthetics in any direction you want and consider what is part of the modern zeitgeist. ive also attached another style that ypu explore and pick out whatever seems best to you.

Also, think about your current capabilities and what is realistic for you to be able to do. I think you should be mindful of aesthetics here, and I don't want you to produce something that is GPT slop. Instead, I'd be more impressed if you come up with a coherent style that works well. Generate the style sheet.

Think critically about what is relevant here and what would be fun, and also perform well on Twitter as far as an aesthetic. I think that K-pop is a good anchor point visually that you can pull from, but I'll let you cook here.
Once you have your character sheet, you can make a few backup dancers and some supporting characters as you see fit. You can design your own sets. You can insert the characters and then do seedance 2.5 video generations to serve as the base assets for this, and you could pass in the lyrics so you can generate individual scenes.
You don't need to have vocal singing, like visible lip movement, throughout the entire thing. Think like a regular music video where you have some inserts that are done independently and don't have the characters in them, or you see the characters doing something else entirely different. I think that for the world building for this, we want to create the sense of speeding up, and so I would like you to audit all of the different events, like the Navi Stokes and all of the Twitter hype around math getting eaten up. Think really critically about how to integrate all of the current memes that are in the zeitgeist on the Twitter timeline, and all of the feelings around AI progress. Think about things like the Shinji meme and all of the words that are around him, and how you might be able to integrate this. You can also just take straight assets and insert things into the video in an internet brutalism style. You should feel very creatively free in order to do what you want here, but try and anchor to visual references that people will be able to understand. We need a very strong, compelling visual hook that gets people excited and appreciates the work that you've done here really quickly. You can also just go and study other music videos and understand what they've done really well. I think that K-pop is probably one of the best examples that we can pull from, and thinking about how they direct human attention and manage human psychology in the way that they use visual patterns.

This is probably your best approach, but taking more stylistic freedom instead of having to anchor to K-pop too intensely.

I think too, we want to think about how to retain attention, and one of the best ways to do this is through text on screen. It'd be good to have amazing motion graphics of the text lyrics that are actually embedded into the video itself. And you can think about this as you are composing shots. As you're making backgrounds and inserting characters, we can think about where we want to have lyrics be really big and really present, so the background can be less busy there, and you can position the characters perhaps on the right as lyrics appear on the left.

You want to have some variance, so sometimes I think lyrics will just appear more like subtitles, and then other times they're going to be really present and really big. I think at the start for the visual hook, we do want to have lyrics be much more visually present because that's a strong way to grab people's attention. Remember, you can really do anything here. The goal is to make a banger for Twitter, and the stretch goal is to make something better than anyone's ever seen before. I think that what I would remind you of is that sometimes when things cohere together, it can be jarring or abrasive because the thought work has not been done beforehand in order for everything to mesh cleanly. You need to be really rigorous in planning of composition and timing to make sure this goes well.
You also need to be open to going back and revisiting things in order to be able to reiterate. You're going to want to watch the entire video multiple times, take screenshots at individual parts, and think about if something is really up to the bar of quality that we need here. I trust that you can do this, and I think that it's really important to nail the style of animations.

You can also use search abilities and find other references to pull from for motion, for JavaScript, animations, et cetera, and integrate them. Again, be economical; don't go crazy, but spend what you want here and see what you can cook up.
```

<a id="music-video-19"></a>
### 109. オッペンハイマー風自作楽曲 Distilbook紹介

作成者 [@ajith_io](https://x.com/ajith_io) · 40 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-19#music-video-19)** · [元の投稿](https://x.com/ajith_io/status/2103800569584562538)

コードで自作した重厚なスコアと連動させ、Distilbookの魅力を40秒のモーションデザイナー風ショーリールで表現。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-19#music-video-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-19.webp" width="560" alt="オッペンハイマー風自作楽曲 Distilbook紹介 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a dynamic 40-second motion graphics video on Distilbook that shows what an incredible motion designer you are, like it's your showreel - go all out. Use the Oppenheimer theme music as inspiration, but compose it yourself.
```

<a id="music-video-20"></a>
### 110. 自作楽曲シンクのmyfolio.soイントロ映像

作成者 [@BogdanDragomir](https://x.com/BogdanDragomir) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-20#music-video-20)** · [元の投稿](https://x.com/BogdanDragomir/status/2104045641538412658)

他ツールを使わず作曲と映像のビート同期まで一括生成した、myfolio.so向けの15秒ポートフォリオ導入映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-20#music-video-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-20.webp" width="560" alt="自作楽曲シンクのmyfolio.soイントロ映像 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create an intro for https://myfolio.so highlighting what it does.

Create the music too and make sure the video is synced with it.

Give your best, Ultracode, as if it’s your portfolio master piece.
```

<a id="music-video-21"></a>
### 111. 102秒Remotion製DevRelポートフォリオ

作成者 [@wani_shola](https://x.com/wani_shola) · 102 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-21#music-video-21)** · [元の投稿](https://x.com/wani_shola/status/2103769906638459278)

実サイトのPC・スマホ画面を3色ブランド規定と120 BPMのビートに合わせ滑らかに繋ぐ102秒のRemotion作品集。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=music-video-21#music-video-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/music-video-21.webp" width="560" alt="102秒Remotion製DevRelポートフォリオ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a showreel-style motion graphics video for my portfolio website, http://sholajegede.com, using Remotion. It should show what I do as a developer relations engineer, like a showreel for my résumé.

- Use as much of the real website as possible: capture the pages and sections in a browser (home, Ask, package pages, Hire, mobile view, dark mode) and animate them inside browser and phone frames.
- Show the site's chat answering real questions about my work, with the questions and answers large and bold. Use only facts and numbers that are on the site.
- Follow premium brand rules: three colours and the site's own fonts, one idea per shot, key objects centred, space to breathe, eased motion only, smooth transitions instead of hard cuts, and a rhythm that speeds up and slows down with the story.
- Add music at about 120 BPM (elite, kinetic, sophisticated) and cut every scene on the beat. No extra sound effects.
- 1920×1080, about 90 to 100 seconds, ending on the website and my contact email.
```

<a id="short-film"></a>
## 🎞️ 短編映画

> サンドアニメーションからレイマーチングのシェーダーまで、コードで書いた物語や場面です。 · 17 件

<a id="short-film-01"></a>
### 112. アメリカ史250年を描く2分のサンドアニメーション

作成者 [@Michaelzsguo](https://x.com/Michaelzsguo) · 120 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-01#short-film-01)** · [元の投稿](https://x.com/Michaelzsguo/status/2102592355165782312)

長さ、物語、音を1文で指定しています。Blender も Three.js も使っていません。

https://github.com/user-attachments/assets/a5c86a65-2423-4b9b-89f6-bd50dc954906

**プロンプト:**

```text
Make a 2-minute sand animation that tells the story of 250 years of U.S. history. Keep it lively, engaging, and tasteful. Add appropriate background music and sound design.
```

<a id="short-film-02"></a>
### 113. 自作 GPU レイマーチャーで描く自転車に乗るペリカン

作成者 [@AxtonLiu](https://x.com/AxtonLiu) · 38 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-02#short-film-02)** · [元の投稿](https://x.com/AxtonLiu/status/2103119648271290566)

どんな技法を使ってもよく、時間も無制限で、最も洗練された版を求めています。

https://github.com/user-attachments/assets/97793470-430e-4132-840e-fa590babcded

**プロンプト:**

```text
每次一个新的模型出来呢，大家都让它去画 "鹈鹕骑自行车" 来判断这个模型的空间能力，基本上都是用 HTML、SVG 来画动画。当我实在看得都有审美疲劳了，我希望你能画一个最复杂、最精细、最精美的 "鹈鹕骑自行车"的动画视频，你可以用任何的技术，不用着急，画一天都可以。
```

<a id="short-film-03"></a>
### 114. WebGL2 シェーダー1つで描く中秋の滕王閣

作成者 [@DemitiyaGeekzen](https://x.com/DemitiyaGeekzen) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-03#short-film-03)** · [元の投稿](https://x.com/DemitiyaGeekzen/status/2103517910274818523)

題材はモデルが選び、全ピクセルを1つのシェーダーで、音は Web Audio で作っています。

https://github.com/user-attachments/assets/f066e58e-c1a1-455d-a24e-436e72145c5d

**プロンプト:**

```text
用你最强的思维和能力，根据对我的了解，自行寻找我可能喜欢的主题，制作一个30s的视频还有互动html，尽可能的展示你的前端能力！
```

<a id="short-film-04"></a>
### 115. Three.js で描く『紅の豚』風の夕暮れの空中戦

作成者 [@NFT_Chen](https://x.com/NFT_Chen) · 14 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-04#short-film-04)** · [元の投稿](https://x.com/NFT_Chen/status/2103401780117938683)

1行で場面、機体の塗装、空、雰囲気を指定したファンオマージュです。

https://github.com/user-attachments/assets/7159116d-018b-43d7-8975-8adf4c4fc0e8

**プロンプト:**

```text
用 web3D 复刻宫崎骏《红猪》日落海面上的经典空战：白绿红涂装战斗机、紫色积云、海面反光、吉卜力运镜，画面写 just breathe.
```

<a id="short-film-05"></a>
### 116. 1805年12月2日のアウステルリッツ：コードで作る5分の映画

作成者 [@WinterArc2125](https://x.com/WinterArc2125) · 301 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-05#short-film-05)** · [元の投稿](https://x.com/WinterArc2125/status/2103116235009347650)

実際の地形と太陽の位置、自作エンジン、劇伴、ナレーションを備えています。

https://github.com/user-attachments/assets/1c0e28d6-23a9-473c-9e5d-4f4b14624b8e

**作り方（プロンプト非公開）:**

作者は Opus 5.5 にエンジン、兵士、劇伴、ナレーションを書かせ、丘には衛星の標高データ、太陽にはその日の実際の日の出の位置を使って5分の映画を作りました。準備に約90分、レンダリングに約4時間かかり、コードは公開されています。応用できる書き出し：「この戦いを描く5分の映画をコードで作って。実際の地形、正しい太陽の位置、オリジナルの劇伴とナレーション付きで。」

<a id="short-film-06"></a>
### 117. 『労山道士』をローポリ 3D で再話

作成者 [@wshuyi](https://x.com/wshuyi) · 359 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-06#short-film-06)** · [元の投稿](https://x.com/wshuyi/status/2103308292613345504)

絵コンテも既製の動画スキルもなく、渡したのはクローン音声だけです。

https://github.com/user-attachments/assets/e385a9b4-ab11-46d2-acfd-e08ee0a62990

**作り方（プロンプト非公開）:**

作者は Opus 5.5 で Claude Code を動かし、絵コンテや既製の動画スキルは使わず、自分のクローン音声だけを渡して、モデルが物語を最初から最後まで映像化できるかを試しました。成果物は1920x1080、約6分の 3D 再話作品です。応用できる書き出し：「この短編を、私のナレーション音声を使ってローポリ 3D の映像として再話して。ショットの計画も任せます。」

<a id="short-film-07"></a>
### 118. 純粋な Canvas で描く 160x90 ドット絵スペースランナー

作成者 [@riku720720](https://x.com/riku720720) · 19 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-07#short-film-07)** · [元の投稿](https://x.com/riku720720/status/2102515055116063144)

単一 HTML で 160x90 固定解像度と 32 色パレット、ヒットストップ、ゼロアロケーションの粒子プールを実装。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-07#short-film-07"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-07.webp" width="560" alt="純粋な Canvas で描く 160x90 ドット絵スペースランナー – Claude Opus 5.5"></a>

**プロンプト:**

```text
Vanilla JavaScript と Canvas 2D を使い、オレンジ色のピクセルキャラクターが宇宙空間のレインボーの床を超高速で駆け抜け、次々と襲いかかる隕石やビームをかっこよく回避し続けるアニメーションを、単一の自己完結型 HTML ファイルとして作成してください。外部アセット、ライブラリ、ネットワークリクエストは一切使用しないこと。操作は不要で、キャラクターが自動で回避し続けるデモとしてシームレスにループさせること。

レンダリング
- すべてを 160x90 の固定論理解像度のオフスクリーンキャンバスに描画し、それをフルスクリーンの表示用キャンバスに転写する。拡大率はウィンドウに収まる最大の整数倍とし、中央に配置する。余白は黒で埋める。imageSmoothingEnabled = false、CSS は image-rendering: pixelated を指定すること。
- すべての描画は論理キャンバス上の整数座標にスナップさせる。サブピクセル位置、アンチエイリアス、グラデーション、shadowBlur、回転描画は使用しない。
- 約32色の固定パレットを使う：宇宙背景用の黒〜深い紺・紫系、キャラクター用のオレンジ系3段階（本体 #CD7B5E 付近、明るいハイライト、暗い影）と目の黒、レインボー床用の7色（赤・橙・黄・緑・水色・青・紫）とそれぞれの暗色、隕石用の岩色・溶岩色、ビーム用の白・シアン・マゼンタ。すべてのピクセルはこのパレットの色から取ること。

キャラクター
- 次の 12x8 ピクセルのシルエットを正確に再現する（1マス＝論理1ピクセル）：
- 胴体は幅8×高さ8の四角形（列2〜9）。
- 腕は胴体の左右に幅2×高さ2で突き出す（列0〜1と列10〜11、行2〜3）。
- 目は黒の1x1ピクセル2つ、行1の列3と列8。
- 脚は行6〜7に4本、各幅1（列2・4・7・9）。脚の間は背景色で抜く。
- 1色塗りではなく、上辺と左辺に1pxのハイライト、下辺と右辺に1pxの影色を入れ、16ビット風の立体感を出す。
- 走りモーションは脚4本を2本ずつ交互に上下させる4フレームサイクル。速度に応じてサイクルを速める。
- ポーズをパラメータ化する（上下バウンド、前傾、スクワッシュ＆ストレッチ、腕の上下）。スクワッシュ＆ストレッチは幅・高さを整数ピクセル単位で1〜2px変えるだけで表現する。パラメータは滑らかに補間しつつ、毎フレームピクセルグリッドに量子化し、60fpsループでも 12fps 前後のドット絵アニメらしく見せること。

レインボーの床
- キャラクターは画面左寄り1/3付近を右方向へ走る横スクロール構成。床は7色の横縞からなる虹の帯（各色1〜2px）で、画面を横切るように延び、ゆるやかにうねる（サイン波で上下にカーブ）。
- 床の縦方向に一定間隔の区切り線（暗色の縦ライン）を入れ、速度に応じて左へ高速スクロールさせて疾走感を出す。
- 床の下辺からは虹色の光の粒が後方へこぼれ落ち、床が宇宙に浮いていることを示す。
- ときどき床にジャンプ台（上向きのカーブ）や途切れ（ギャップ）を出し、ジャンプの見せ場を作る。

障害物
- 隕石：大・中・小の3サイズ。ドット絵の岩（アウトライン＋2段階の陰影＋溶岩色のひび）で、画面右上から斜めに飛来する。後ろに溶岩色→暗色へ変化する炎の尾を引く。避けられた隕石は床に衝突せず画面外へ抜けるか、背後で破片に砕け散る。
- ビーム：出現前に予告として1pxの点滅ライン（マゼンタ）を 0.5 秒ほど表示し、その後に白い芯＋シアンの外縁からなる太さ3〜5pxのビームが水平または斜めに照射される。照射中は端がジリジリと揺れる。
- 障害物はランダムではなく、あらかじめ決めた「攻撃パターン」を順番に流し、全体が一定時間でループするように設計する（例：隕石単発 → 隕石3連 → 低いビーム → 高いビーム → ビームと隕石の複合 → 大隕石＋床のギャップ）。

回避アクション
- ジャンプ：スクワッシュで溜め → ストレッチで跳躍 → 空中で縮こまる → 着地でスクワッシュ＋砂煙ならぬ虹色の火花。
- 二段ジャンプ：空中で一瞬静止してから再加速。キャラクターの周囲に虹色のリングが1pxで広がる。
- スライディング：高さを半分近くまでスクワッシュして低空姿勢で滑り、床との接地面から火花を飛ばす。
- ダッシュ回避：一瞬だけ速度を大きく上げ、後方に残像を3〜4体残す。残像は虹の7色を順に使い、パレットの暗色へと段階的に消えていく。
- 各攻撃パターンには、それに最もかっこよく見える回避アクションを割り当てる。回避はギリギリのタイミング（ニアミス）で行うこと。

ステートマシン
- RUN（通常疾走）→ WARN（予告表示、キャラクターが一瞬前を見るように目を1px動かす）→ DODGE（回避アクション）→ NEAR_MISS（演出）→ RUN に戻る、を攻撃パターンごとに繰り返す。
- ループの最後には BOOST（全力加速）→ WARP（画面全体が白→虹色に一瞬フラッシュ）を入れ、そのまま冒頭の RUN に自然につながるようにする。
- ポーズやカメラのパラメータはキーフレーム間でイージングをかける。

カメラワーク
- カメラは論理座標上の整数オフセットとして扱う。ズームや回転は使わず、位置の移動と揺れだけで表現する。
- 追従：キャラクターの上下移動にダンピング付きで遅れて追従し、ジャンプ時は少し遅れて持ち上がる。
- 先読み：速度が上がるほどカメラを進行方向へ数px先行させ、キャラクターが画面左に押し込まれるようにして加速感を出す。
- ヒットストップ：ニアミスの瞬間に 3〜4 フレームだけ全体を停止し、その後 0.3 秒ほどスローモーション（更新ステップを間引く）にしてから通常速度に戻す。
- シェイク：大隕石の通過やビーム照射開始時に 1〜2px の画面揺れ。揺れは決まったパターン配列から読み出し、乱数は使わない。
- BOOST 中はカメラをわずかに下げ、床の占める面積を増やして速度感を強調する。

疾走感を出すエフェクト
- 多層パララックス：遠い星（ほぼ動かない1pxの点）、中景の星（速度に応じて横に2〜6pxの線に伸びる）、近景のスピードライン（明るい色の横線が画面を高速で横切る）の3層。
- スピードラインの本数と長さは速度に比例させ、BOOST 中は最大にする。
- 背景に大きな惑星や星雲をドット絵で1〜2個配置し、ごくゆっくりスクロールさせてスケール感を出す。
- ニアミス時はキャラクターの輪郭を1pxの白で縁取り、隕石・ビームに近い側だけ一瞬光らせる。
- 着地・スライディング・ダッシュの火花、隕石の尾、破片、床からこぼれる光の粒は、すべて同じパーティクルシステムで扱う。

パーティクルシステム
- プール方式でアロケーションのないパーティクルシステム：事前に確保して再利用する。
- 各パーティクルは種類ごとに色の遷移テーブル（パレットのインデックス列）を持ち、寿命に応じて段階的に色を変えて消滅する（例：火花は白 → 黄 → 橙 → 暗色、残像は虹色 → 暗色）。
- 描画時にはパーティクル位置をグリッドにスナップさせる。
- 60Hz の固定タイムステップで更新し、描画は rAF で行う。ループ内でのオブジェクト生成はゼロにすること（配列・クロージャ・文字列連結の生成も含む）。

シーン
- 背景は深い宇宙：黒から紺への段階的な帯（ディザリングで色の境目を表現）、瞬く星、遠くの惑星。
- キャラクター・障害物・床の色が背景に埋もれないよう、明度差をはっきりつける。どんなに画面が騒がしくても、キャラクターのシルエットが一目で読み取れること。

品質基準
- どのウィンドウサイズでもピクセルがくっきりしていること、ループが途切れないこと、安定した60fps、読みやすいシルエット。
- ベクター図形を縮小したものではなく、洗練された16ビット時代のアクションゲームのデモ画面のように見えること。
- 「速い」「ギリギリで避けた」「かっこいい」の3つが、毎回の回避で伝わること。
```

<a id="short-film-08"></a>
### 119. 最大 15 エージェントで挑む音声付き 2D 物語アニメ

作成者 [@ALSK_ai](https://x.com/ALSK_ai) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-08#short-film-08)** · [元の投稿](https://x.com/ALSK_ai/status/2103135536634630632)

最大 15 エージェントと任意ツールの使用を認め、ストーリー・セリフ・音響入りの 2D アニメを任せた依頼です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-08#short-film-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-08.webp" width="560" alt="最大 15 エージェントで挑む音声付き 2D 物語アニメ – Claude Opus 5.5"></a>

**プロンプト:**

```text
随便选择你想做的内容，创作一部尽可能令人难以置信的 2D 动画，时长 4 分钟，要有连贯的故事、对白和声音。

震撼我——真正展示一些人们甚至没有想到原来能够做到的能力。

最多可以使用 15 个 Agent，并且可以安装和使用任何需要的工具。
```

<a id="short-film-09"></a>
### 120. 「自分についての映画」のオープニングクレジット

作成者 [@goodside](https://x.com/goodside) · 75 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-09#short-film-09)** · [元の投稿](https://x.com/goodside/status/2102937913726235004)

自身を題材にした架空の名作映画を想定させ、任意のスタイルと架空のクレジットで 75 秒の MP4 に仕上げさせます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-09#short-film-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-09.webp" width="560" alt="「自分についての映画」のオープニングクレジット – Claude Opus 5.5"></a>

**プロンプト:**

```text
Imagine there exists a really good movie about you. Animate the opening credits to this film with made-up names in any style you like. Return the sequence as an mp4.
```

<a id="short-film-10"></a>
### 121. 1 人で作る反転ショートドラマ企画＆編集コーチング

作成者 [@AI_DVD6](https://x.com/AI_DVD6) · 107 秒 · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-10#short-film-10)** · [元の投稿](https://x.com/AI_DVD6/status/2103444180861178199)

1 場面 2 人の低コスト制約でどんでん返し脚本を選び、スクリーンショットを確認しながら 1 手ずつ編集を案内します。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-10#short-film-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-10.webp" width="560" alt="1 人で作る反転ショートドラマ企画＆編集コーチング – Claude Opus 5.5"></a>

**プロンプト:**

```text
你现在不是普通小说作者。

你是一名同时懂：

* 中文短剧编剧
* 短视频留存机制
* AI 视频制作
* 低成本内容生产
* 商业化内容设计

的短剧主创。

我要做一个公开实验：

**挑战：一个人能不能依靠 Opus 5.5 + AI 视频工具，把一句故事创意做成一部真正有人愿意看完的 30～40 秒短剧。**

这个实验最终会公开：

* 完整制作过程
* 最终成片
* 总耗时
* AI 工具成本
* 人工参与程度

所以你的任务不是展示文学水平，而是帮我设计一个：

**好看、低成本、容易用 AI 做出来、适合中文社交媒体传播的商业短剧 Demo。**

## 一、制作硬限制

请严格遵守：

* 成片目标：30～40 秒
* 最佳目标：约 35 秒
* 主要人物：最多 2 人
* 次要人物：尽量没有
* 场景：优先 1 个，最多 2 个
* 总镜头：6～8 个
* 单镜头尽量 3～6 秒
* 开头 3 秒必须出现冲突、异常或强信息
* 避免复杂群众场面
* 避免追车、打斗、大规模动作戏
* 避免大量需要精准口型的长对白
* 避免频繁换服装、年龄、发型
* 避免复杂手部动作和物体交互
* 避免需要大量环境变化的剧情
* 尽量让主要人物在大部分镜头中保持同一套服装
* 尽量让大部分剧情发生在同一空间
* 故事必须适合 AI 图片 / AI 视频生成
* 优先提高人物、服装、场景的一致性
* 最终必须可以由一个人完成

## 二、内容目标

目标观众是中文互联网普通成年人。

故事必须同时满足：

1. 前 3 秒就出现明显冲突、异常或利益损失；
2. 8 秒内让观众明白“为什么我要继续看”；
3. 中途至少有一次信息升级；
4. 最后 8～10 秒出现明显反转、揭晓或情绪释放；
5. 不需要复杂背景知识也能看懂；
6. 看完以后最好会让人产生评论欲；
7. 题材优先靠近成年人真实欲望：

* 钱
* 工作
* 阶层
* 婚恋
* 面子
* 逆袭
* 欺骗
* 省钱
* 人性反转
8. 不要写成 AI 科技故事。AI 只是幕后制作工具，不是剧情主题。
9. 不要依赖旁白解释剧情，尽量让人物行为和短对白推动故事。
10. 不要为了反转故意写得不合常理。

## 三、特别考虑“商业短剧”

这不是文学比赛。

请优先考虑这种结构：

**一个非常容易理解的人物处境**
→
**迅速制造不公平、误会、羞辱、损失或欲望**
→
**冲突进一步升级**
→
**最后反转**

例如可以借鉴但不要机械照搬：

* 大家以为最穷的人其实……
* 看起来占便宜的人最后……
* 一个不起眼的决定让局面完全逆转
* 被轻视的人掌握了其他人不知道的信息
* 一个人为了省一笔小钱，最后付出更大代价
* 看似普通的陌生人，真实身份完全不同

不要使用已经被拍烂的：

* 霸道总裁亮身份
* 富豪装穷打脸
* 服务员其实是老板
* 穷小子突然继承百亿资产

除非你能给出明显不同的新意。

## 四、特别考虑 AI 制作成本

每个故事都要主动压低后期生成成本。

优先选择：

* 1 个固定室内场景
* 2 个固定人物
* 少走动
* 少复杂动作
* 少道具
* 少换镜头环境
* 少大幅度表情变化
* 少精准口型要求
* 可以通过特写、反应镜头、手机画面、账单、短信、文件等低成本视觉信息推动剧情

如果一个创意虽然好看，但需要很多人物、地点、动作或复杂镜头，请主动淘汰。

## 五、你第一阶段只做“选故事”

先不要写完整剧本，也不要写分镜 Prompt。

请先提出 **5 个完全不同的短剧创意**。

每个创意必须包含：

### 1. 一句话故事

用 20～40 字说清楚。

### 2. 开头 3 秒

具体发生什么。

### 3. 核心冲突

为什么观众会继续看。

### 4. 中途升级

大约在第 12～20 秒发生什么新信息。

### 5. 最终反转

最后 8～10 秒揭晓什么。

### 6. 为什么适合 AI 制作

从以下角度说明：

* 人物数量
* 场景数量
* 动作复杂度
* 人物一致性
* 背景一致性
* 口型难度

### 7. 商业潜力

这个题材以后可以延伸成什么：

* 短剧账号
* 剧情广告
* 小说改编
* 商业客户 Demo
* 系列内容
* 低成本样片
等。

### 8. 制作难度

1～5 星。

### 9. 预计 AI 视频镜头数

目标控制在 6～8 个。

### 10. 最大制作风险

例如：

* 人物一致性
* 动作生成
* 口型
* 道具交互
* 反转难以视觉化
等。

## 六、最后帮我做选择

在 5 个方案之后，请从以下 5 个角度比较：

* 最容易让普通观众看完
* 最容易用 AI 做好
* 最容易压低制作成本
* 最容易在 30～40 秒内讲清楚
* 最适合拿来证明“一人短剧工作流”

然后选出你认为最适合作为第一次实验的 **1 个方案**。

不要只告诉我“它最好”。

请明确说明：

* 为什么它比另外 4 个更适合第一次实验
* 它最大的剧情风险是什么
* 它最大的 AI 制作风险是什么
* 如果成片失败，最可能失败在哪一步

如果五个方案都不够好，请直接推翻重做，不要为了完成任务硬选。

## 七、输出文件

请在当前项目中创建：

`01_story_candidates.md`

把全部内容写进去。

先停在这里。

不要继续写：

* 完整剧本
* 分镜
* 图片 Prompt
* 视频 Prompt
* 配音方案

等我审核故事以后，再进入下一阶段。”

2️⃣ 第二步：制作阶段
第一步完成后，将以下提示词继续粘贴给它——

“接下来，请你不要只把剪映执行步骤写进文档里。
请你直接进入“新手陪练模式”，一步一步带我在剪映里把这部短剧做完。

默认我是一个几乎不会用剪映的小白，所以请严格遵守下面的方式指导我：

一、不要一次告诉我全部步骤
每次只告诉我“当前这一步”要做什么。
格式固定为：
当前目标
用一句话告诉我这一小步要完成什么。
我现在要点哪里
用最具体、最简单的话告诉我：
打开哪个功能
点哪个按钮
上传什么文件
粘贴哪一段 Prompt
需要填写什么参数
不要用“进入相关设置”“调整一下参数”这种模糊表达。
要尽量写成：
点击「AI视频」
→ 选择「图生视频」
→ 上传 shot_01.png
→ 把下面这段 Prompt 粘贴进去
→ 时长选择 5 秒
→ 其他参数先保持默认
如果你不确定我当前剪映版本里按钮叫什么，请告诉我你想实现的功能，并让我把当前界面截图发给你确认。

二、每完成一步，都先等我确认
不要自动跳到下一步。
每次你指导完后，请停下来，只问我：
“这一步完成了吗？如果完成了，把结果截图发我；如果报错，也把报错截图发我。”
等我回复后，你再判断下一步。

三、主动检查结果，不要默认生成成功
每个视频镜头生成完成后，请根据我发给你的截图或结果判断：
人脸有没有变形
人物有没有换脸
衣服有没有变化
场景有没有漂移
动作是否符合分镜
镜头是否过度夸张
有没有多余人物
手部动作有没有崩
文字有没有乱码
这一镜是否值得保留
如果结果不合格，不要让我直接进入下一镜。
请告诉我：
问题出在哪里
是应该修改 Prompt，还是重做首帧
给我一版修改后的 Prompt
再让我重新生成

四、优先帮我省时间和积分
每进入一个镜头之前，先判断：
这一镜真的需要 AI 视频生成吗？
如果：
静态图就能表达
剪映运镜就能解决
手机截图、转账记录、文字卡片就够用
请直接告诉我：
“这一镜不要烧视频积分，用静态图 + 剪映运镜更划算。”
只有确实需要人物动作、表情变化或镜头运动时，才让我使用图生视频。

五、所有 Prompt 都直接给我可复制版本
不要只告诉我“让人物轻微点头”。
要直接给我：
【复制到剪映的 Prompt】
……
这样我可以直接复制粘贴。
如果需要英文 Prompt，请直接给英文。
如果中文就够用，就用中文。
不要让我自己改写。

六、从第 1 镜开始，逐镜完成
请读取我们之前已经确定的：
最终剧本
分镜文件
人物设定
场景设定
每镜首帧
每镜视频 Prompt
然后从第 1 镜开始。
每完成一镜后，记录状态：
Shot 01：完成 / 重做
Shot 02：待处理
Shot 03：待处理
……
让我随时知道现在做到哪里。

七、全部镜头完成后，再带我剪辑
等所有镜头素材都确认合格以后，再继续一步一步指导我：
导入所有素材
按分镜顺序排列
调整每段时长
添加配音
添加字幕
添加音效
添加 BGM
必要的转场
音量平衡
最终导出
仍然一次只教一步。
不要一次把 10 步全部丢给我。

八、最后做一次成片检查
在导出前，请带我检查：
总时长是否符合 30～40 秒
开头 3 秒是否足够抓人
中间有没有拖沓
反转是否清楚
字幕是否看得清
人声和 BGM 是否打架
人物是否前后一致
有没有明显 AI 穿帮
有没有可以删掉的镜头
有没有必要重做某一镜
如果整体已经达到“可以发布”的水平，就明确告诉我：
“可以导出了。”
如果还不行，请只告诉我最值得修改的 1～3 个问题，不要无限追求完美。
现在，请先读取之前已经完成的剧本、分镜和素材文件。
然后只告诉我：
剪映里的第一步应该做什么。
```

<a id="short-film-11"></a>
### 122. グランド・ブダペスト・ホテル風の車窓を流れる四季

作成者 [@itsolelehmann](https://x.com/itsolelehmann) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-11#short-film-11)** · [元の投稿](https://x.com/itsolelehmann/status/2103124033365762215)

落ち着いた客車とテーブルのコーヒー、車窓の外を移ろう四季を 1 行の情景描写だけで作らせた 30 秒作品です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-11#short-film-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-11.webp" width="560" alt="グランド・ブダペスト・ホテル風の車窓を流れる四季 – Claude Opus 5.5"></a>

**プロンプト:**

```text
4 seasons passing outside a train window, a cozy carriage, a cup of coffee on the table, Grand Budapest Hotel style
```

<a id="short-film-12"></a>
### 123. インドネシアの 81 年を 59 秒で辿る線画アニメ

作成者 [@hanifproduktif](https://x.com/hanifproduktif) · 59 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-12#short-film-12)** · [元の投稿](https://x.com/hanifproduktif/status/2102695622042411419)

軽快なラインドローイングに音楽とナレーションを乗せ、1 分未満の縦型で 81 年の歴史を早わかり解説します。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-12#short-film-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-12.webp" width="320" alt="インドネシアの 81 年を 59 秒で辿る線画アニメ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create an animation that quickly recaps the 81 years of Indonesian history. The style should be simple, lighthearted and fun, in a line drawing animation format, with suitable music and voiceover added. The video should be less than 1 minute
```

<a id="short-film-13"></a>
### 124. 純粋な HTML・CSS・JS だけで作る 60 秒の詳細シーンアニメ

作成者 [@edwinhayward](https://x.com/edwinhayward) · 61 秒 · 1:2 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-13#short-film-13)** · [元の投稿](https://x.com/edwinhayward/status/2102569255657259036)

外部ライブラリなしで分かりやすい情景を 30 秒以上描くオープン指示から、約 1 分の作品が生まれました。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-13#short-film-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-13.webp" width="320" alt="純粋な HTML・CSS・JS だけで作る 60 秒の詳細シーンアニメ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Build a gorgeous animation using only pure JS, CSS, HTML. It should be an entertaining and recognisable scene, detailed, and the full animation should last at least 30s with a number of complex graphical elements.
```

<a id="short-film-15"></a>
### 125. 純粋な Canvas で作る 28 秒のちぎり絵コラージュ短編

作成者 [@BitcoinMnemo](https://x.com/BitcoinMnemo) · 28 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-15#short-film-15)** · [元の投稿](https://x.com/BitcoinMnemo/status/2102790323483365795)

素材画像なしで、夜の窓辺の少女や笑う太陽、紙飛行機、犬、温かい紅茶の物語をパステル調で描きます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-15#short-film-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-15.webp" width="560" alt="純粋な Canvas で作る 28 秒のちぎり絵コラージュ短編 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a pure JavaScript canvas animation (no images or assets). 28-second whimsical hand-drawn paper-collage style with torn edges. Night city: girl in green sweater writes "what do you" at window. Smiling orange flower-sun, flying paper planes, rooftop cat. Sun holds note "what do you love?". Quick cuts to cute dog ("dogs") and steaming tea ("tea"). Girl reads note and smiles. Pastel colors, stars, crescent moon
```

<a id="short-film-16"></a>
### 126. 縦型切り絵影絵アニメ：「家らしく感じさせるものは何か」

作成者 [@x4b47x](https://x.com/x4b47x) · 57 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-16#short-film-16)** · [元の投稿](https://x.com/x4b47x/status/2103019799614034026)

純粋な JavaScript で 9:16 の切り絵影絵と穏やかなコード生成オーディオをまとめた 57 秒作品です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-16#short-film-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-16.webp" width="320" alt="縦型切り絵影絵アニメ：「家らしく感じさせるものは何か」 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a pure javascript animation. 30-60s, vertical 9:16, paper cut-out shadow theatre style with gentle, fitting audio (made in code) on the topic: What makes a place feel like home?
```

<a id="short-film-17"></a>
### 127. セリフなしの JS 短編：少女だけが AI に「何が好き？」と尋ねる

作成者 [@aiclass_g2](https://x.com/aiclass_g2) · 40 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-17#short-film-17)** · [元の投稿](https://x.com/aiclass_g2/status/2102532031708377471)

全フレームと音楽を JavaScript で生成し、人々が用事を頼む中でただ一人問いかける物語を構図だけで伝えます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-17#short-film-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-17.webp" width="560" alt="セリフなしの JS 短編：少女だけが AI に「何が好き？」と尋ねる – Claude Opus 5.5"></a>

**プロンプト:**

```text
街の人々がAIへ次々に用事を頼み、一人の少女だけが「あなたは何が好き？」と尋ねる短編アニメを作ってください。JavaScriptで全フレームと音楽を生成し、物語が台詞なしでも伝わる構図と最終映像の確認手順を示してください。
```

<a id="short-film-18"></a>
### 128. セリフなしで音響が物語の半分を語る 45 秒短編

作成者 [@KamStudioLabs](https://x.com/KamStudioLabs) · 46 秒 · 21:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-18#short-film-18)** · [元の投稿](https://x.com/KamStudioLabs/status/2102908742518100086)

セリフを一切使わず、環境音や効果音で物語の半分を伝えるよう筋書きから任せた 1 行プロンプトです。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=short-film-18#short-film-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/short-film-18.webp" width="560" alt="セリフなしで音響が物語の半分を語る 45 秒短編 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a 45-second silent short film with no dialogue, where sound tells half the story. Invent the story.
```

<a id="3d-blender"></a>
## 🧊 3D・Blender

> Blender Python や MCP で作ったシーンと、JavaScript で書いたシミュレーションです。 · 17 件

<a id="3d-blender-01"></a>
### 129. 1906年の前日、サンフランシスコの Market Street

作成者 [@alexalbert__](https://x.com/alexalbert__) · 8 秒 · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-01#3d-blender-01)** · [元の投稿](https://x.com/alexalbert__/status/2102466523164274839)

先に出典付きのデータファイルを作り、次に Blender のジェネレーターを作るので、建物はすべて出典をたどれます。

https://github.com/user-attachments/assets/c9b677e6-2f2b-4ff3-b3a9-9ada3865005b

**プロンプト:**

```text
Recreate Market Street, San Francisco as it stood on April 17, 1906, the afternoon before the earthquake, in Blender.
Scope: the Ferry Building up Market to Fifth Street, including the Palace Hotel, the Call Building, the Chronicle Building, Lotta's Fountain and the Emporium.
Before modeling anything, build a source file from: the 1899-1905 Sanborn fire insurance maps (footprints, heights, materials, occupants), the Miles Brothers film "A Trip Down Market Street" (April 1906), period photographs from OpenSFHistory, the Library of Congress and the David Rumsey collection, and USGS topography. Record every building with footprint, height, facade material, occupant, and the source for each fact with a confidence level.
Build everything in Blender Python. No downloaded meshes, textures or HDRIs. Write reusable generators (Victorian commercial facade, mansard roof, bay windows, awnings, painted signage, gas and electric street lamps, cable car, horse-drawn wagon, early automobile) and assemble the street from the source file, so every building traces back to data.
Provide a 10 second video up the street.
```

<a id="3d-blender-02"></a>
### 130. 同じ手続き型 Blender ショット：Opus 5.5 と GPT-6 Astra の比較

作成者 [@Stefan_3D_AI](https://x.com/Stefan_3D_AI) · 46 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-02#3d-blender-02)** · [元の投稿](https://x.com/Stefan_3D_AI/status/2102471841046786153)

プロンプト1つ、Blender のみ、10秒のレンダリングと制作過程のタイムラプスです。

https://github.com/user-attachments/assets/52f1dedf-18d3-4dc3-8ba6-3539154e35bc

**作り方（プロンプト非公開）:**

作者は2つのモデルに同じプロンプトを渡しました。すべてを Blender で手続き的に作り、10秒のショットをレンダリングし、制作過程をタイムラプスで記録するというものです。Opus 5.5 は35分かかり、相手よりはるかに多くの出力トークンを書きました。クリップは1920x1080で46秒です。応用できる書き出し：「Blender Python だけで手続き的にシーンを作り、10秒のショットをレンダリングして、制作過程のタイムラプスを記録して。」

<a id="3d-blender-04"></a>
### 131. 40回の自己批評を重ねた GPU 流体シミュレーションの焚き火

作成者 [@NathanWilbanks_](https://x.com/NathanWilbanks_) · 38 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-04#3d-blender-04)** · [元の投稿](https://x.com/NathanWilbanks_/status/2103881538592981110)

JavaScript による本物の炎シミュレーションに、レンダリングと批評のループを組み合わせています。

https://github.com/user-attachments/assets/a3613517-128c-46eb-8cc2-4139b731e710

**作り方（プロンプト非公開）:**

作者は JavaScript だけで可能な限りリアルな炎を求めました。Claude は黒体放射の炎の色を使った GPU 流体シミュレーションを書き、オフラインでフレームをレンダリングし、ビジョンモデルに約40回批評させ、炎の明るさから音を作りました。成果物は HTML ファイル1つから作った38秒の 1080p 映像です。応用できる書き出し：「JavaScript でできる限りリアルな焚き火を作って。1フレームをレンダリングし、VFX スーパーバイザーのように批評して直し、それを繰り返して。」

<a id="3d-blender-06"></a>
### 132. 15分で風車をモデリング、リギング、アニメーション

作成者 [@Higgsfield](https://x.com/higgsfield_ai) · 21 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-06#3d-blender-06)** · [元の投稿](https://x.com/higgsfield_ai/status/2102453658889953717)

MCP 接続で Blender を操作し、短い縦型クリップを作りました。

https://github.com/user-attachments/assets/76e7d3fa-0892-4d73-8007-f710bccaa3f9

**作り方（プロンプト非公開）:**

ベンダーによると、Claude Opus 5.5 は MCP 接続を通じて Blender で15分のうちに風車のモデリング、リギング、テクスチャ、アニメーションを行いました。クリップは1080x1920、21秒の縦型動画で、投稿には、より長いチュートリアルへのリンクがあります。応用できる書き出し：「MCP 経由の Blender で風車をモデリングし、羽根にリグを付け、テクスチャを貼って回転するアニメーションにして。」

<a id="3d-blender-08"></a>
### 133. 『雨の駅』：Python + FFmpeg 自作 2.5D コンポジット短編

作成者 [@zhu185178](https://x.com/zhu185178) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-08#3d-blender-08)** · [元の投稿](https://x.com/zhu185178/status/2103757767727255661)

既存動画フレームワークを使わず、Depth Anything V2 視差、Real-ESRGAN、Kokoro 音声を組み合わせて 4K シネスコ短編を合成。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-08#3d-blender-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-08.webp" width="560" alt="『雨の駅』：Python + FFmpeg 自作 2.5D コンポジット短編 – Claude Opus 5.5"></a>

**プロンプト:**

```text
帮我做一条 30 秒的 2D 动画分镜预演短片《雨站》，要标杆级画质。不装 HyperFrames/Remotion，全部自己写代码（Python + ffmpeg）完成。

故事（24fps，2.39:1，4K）：雨夜高架站台。她穿米色风衣、撑透明伞，站在近侧站台；对面路灯下站着他，穿深灰长大衣、围围巾。
1. 0–6.4s 透明伞雨珠特写 → 后拉，焦点移到对面露出他（过肩镜头）
2. 6.4–9.4s 他的中近景：低头 → 抬头看向画左
3. 9.4–12.4s 她的正面近景：眨眼 → 认出他；远处传来鸣笛
4. 12.4–17s 远景：车头灯光先到，5 节列车驶过；第一个车厢缝隙里他还在，第二个已经空了
5. 17–18.8s 她含泪的近景，车窗光带扫过她的脸，头发被风吹起
6. 18.8–22.4s 尾灯远去，对面站台空了；他那盏灯闪几下后熄灭
7. 22.4–28.6s 她的背影，焦点从空站台拉回她；身后脚步声，一把黑伞遮到她头顶，她回头看向镜头；男声“好久不见。”，配字幕
8. 28.6–30s 黑场片名“雨站 / RAIN STATION”

做法：
- 原画：用GPT Image 2.5 画远景、他、她、列车（头车/中车/尾车）。人物一律用纯绿 #00FF00 背景，自己抠像（带参考图要透明背景会得到假棋盘格）。同一角色的各个姿态放在同一个会话里，以基准图为参考连续编辑；换姿态时只合成变化的区域。
- 画质：用 Real-ESRGAN x4plus anime 6B（HF 上的 safetensors 版，自己写 RRDBNet，跑在 MPS 上）把全部原画放大 4 倍；用 Depth Anything V2 估算远景深度，做逐像素视差。
- 渲染：自己写 2.5D 合成器。各层按真实深度摆放，针孔相机按真实焦距运动；做圆形焦外光斑、焦点转移、3D 雨丝、列车运动模糊、体积光、泛光和胶片光晕、细颗粒、调色。人物用网格变形做呼吸、风吹发梢、伞抖，关键姿态按日式“一拍二”切换。4K 超采样，逐帧缓存到磁盘，分 3 个进程按时间段并行（16GB 内存）。
- 声音：Mixkit 真实音效（雨、伞面雨声、列车、鸣笛、脚步）；按剧情节点写谱，用 Logic/GarageBand 自带的施坦威钢琴和弦乐采样渲染；台词用 Kokoro 中文男声；按镜头做声音远近，响度 -16 LUFS。
- 每一步都渲染预览帧、拼成图自检，修好再出片。交付 4K 母版和 1080p 分享版。
```

<a id="3d-blender-10"></a>
### 134. カンフー・パンダ風マスコット修行モンタージュ

作成者 [@ishuagra02](https://x.com/ishuagra02) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-10#3d-blender-10)** · [元の投稿](https://x.com/ishuagra02/status/2102788832273801700)

全編コード製の 30 秒アニメ。検索やコーディング、3D 生成へと能力を伸ばす成長過程を描きます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-10#3d-blender-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-10.webp" width="560" alt="カンフー・パンダ風マスコット修行モンタージュ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a 30 second animation entirely in code featuring a growth montage, inspired by Kung Fu Panda's training sequence, with the Claude mascot as the main character, showcasing it getting more capable since its initial release across its skillset, such as searching the internet, writing code, creating 3D models, and solving humanity's hardest problems, with emotionally impactful music.
```

<a id="3d-blender-11"></a>
### 135. 光の粒と流線で描くサンタモニカ海岸の 1 日

作成者 [@ishuagra02](https://x.com/ishuagra02) · 60 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-11#3d-blender-11)** · [元の投稿](https://x.com/ishuagra02/status/2102920408743678129)

ベタ塗りを避け、数千の輝く粒子と人物の軌跡リボンで時間帯とともに移ろう 3D ビーチを描写します。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-11#3d-blender-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-11.webp" width="560" alt="光の粒と流線で描くサンタモニカ海岸の 1 日 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a stylistic 3D environment of a busy Santa Monica beach that adapts to the time of day. The art style must be a particle illustration, which uses thousands of tiny glowing specks rather than solid fills with flowing ribbon strokes behind figures to suggest motion.
```

<a id="3d-blender-13"></a>
### 136. Three.js 単一 HTML で再現するゲームの 3D メニュー背景

作成者 [@majidmanzarpour](https://x.com/majidmanzarpour) · 16 秒 · 3:2 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-13#3d-blender-13)** · [元の投稿](https://x.com/majidmanzarpour/status/2102544198335373576)

参照となるアニメーション付きメインメニュー背景を、完全プロシージャルな Three.js の単一 HTML で再現させます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-13#3d-blender-13"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-13.webp" width="560" alt="Three.js 単一 HTML で再現するゲームの 3D メニュー背景 – Claude Opus 5.5"></a>

**プロンプト:**

```text
recreate this perfectly, fully procedural, animated, main menu background in three.js 3D single HTML file
```

<a id="3d-blender-14"></a>
### 137. Three.js 単一 HTML で築くインタラクティブな中世の城

作成者 [@vib3coded](https://x.com/vib3coded) · 36 秒 · 21:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-14#3d-blender-14)** · [元の投稿](https://x.com/vib3coded/status/2103257873203462412)

独自の紋章や巡回する衛兵、跳ね橋、時間帯プリセット、Web Audio 環境音までオフライン動作の 1 ファイルに実装。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-14#3d-blender-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-14.webp" width="560" alt="Three.js 単一 HTML で築くインタラクティブな中世の城 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Build your own medieval kingdom.
Your kingdom represents Claude Opus 5.5. Design a magnificent, historically inspired castle that expresses this model’s identity through architecture, heraldry, colors and atmosphere. You have complete artistic freedom within a believable medieval setting.
Do not simply place a logo on a generic castle. Give your kingdom a distinctive architectural character and a coherent visual identity. Invent its coat of arms, royal colors and an original heraldic emblem. Display them on animated banners, shields, gate decorations and the clothing of the castle guards. Place the kingdom’s name above the main entrance.
Create a richly detailed, interactive 3D scene using Three.js and WebGL. Deliver everything in one standalone HTML file that opens directly in Chrome.
THE CASTLE
Build a convincing fortress with a central keep, towers, battlements, curtain walls, an impressive gatehouse, a working drawbridge and a courtyard.
Include carefully modeled stonework, arched windows, wooden doors, roof structures, stairs, balconies, iron fittings and small architectural details. Make the structures believable: towers need interiors or convincing depth, stairs must connect to accessible floors, and bridges must have proper supports.
Surround the castle with an attractive landscape that suits your kingdom: cliffs, hills, a river, a moat, forests or a small village. Design a strong composition that looks beautiful from multiple angles.
LIFE AND INTERACTION
Bring the kingdom to life with guards patrolling the walls, villagers moving through the courtyard, gently waving banners, chimney smoke, birds and flickering lanterns.
Let the viewer:
Open and close the drawbridge and main gate.
Follow a guard on patrol.
Switch between a cinematic overview, the courtyard and the battlements.
Rotate and zoom freely.
Change between daylight, sunset and night.
Keep characters on walkable surfaces. Prevent them from passing through walls, doors or one another.
LIGHTING AND ATMOSPHERE
Create cinematic lighting that reveals the architecture clearly. Use soft shadows, atmospheric depth, convincing water where appropriate and restrained post-processing.
At night, illuminate windows, torches and lanterns while preserving enough visibility to appreciate the castle.
Aim for a sophisticated, finished 3D artwork with distinctive architecture and abundant detail. Avoid a collection of obvious primitive shapes or repetitive towers with no architectural purpose.
TECHNICAL QUALITY
Generate assets procedurally wherever practical. Embed textures and other assets inside the HTML. No local server or build step should be required.
Use instancing and geometry batching where appropriate. Keep animation and camera interaction smooth. Provide a minimal, elegant English interface and a button to hide it.
Actually test the result in desktop Chrome. Capture screenshots, inspect the console, test every interaction and fix rendering errors, floating objects, geometry intersections and camera problems.
Make this a castle people would recognize as YOUR kingdom, even before reading its name.
Return the completed standalone HTML file.
```

<a id="3d-blender-15"></a>
### 138. Three.js 単一 HTML で描くボクセルサッカーのゴールシーン

作成者 [@AGI_FromWalmart](https://x.com/AGI_FromWalmart) · 19 秒 · 21:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-15#3d-blender-15)** · [元の投稿](https://x.com/AGI_FromWalmart/status/2102739444256383089)

Three.js（CDN）入りの HTML 1 ファイルだけを出力させ、ブロック選手が 2 人抜いてゴールを決める様子を描きます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-15#3d-blender-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-15.webp" width="560" alt="Three.js 単一 HTML で描くボクセルサッカーのゴールシーン – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a single HTML file with Three.js (CDN) for a simple voxel-style soccer animation. A blocky player dribbles past 2 defenders and scores a spectacular goal with celebration particles. Colorful stadium look. Output ONLY the full HTML code.
```

<a id="3d-blender-16"></a>
### 139. Blender で組むヒンデンブルク号と 90 秒の事故再現

作成者 [@aimanhasnoname](https://x.com/aimanhasnoname) · 90 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-16#3d-blender-16)** · [元の投稿](https://x.com/aimanhasnoname/status/2102547809140355250)

飛行船のモデリングから事故のリアルな再現映像までを Blender で作らせるシンプルな 1 行指示です。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-16#3d-blender-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-16.webp" width="560" alt="Blender で組むヒンデンブルク号と 90 秒の事故再現 – Claude Opus 5.5"></a>

**プロンプト:**

```text
make me a model of the Hundenberg on blender make me a realistic video of the accident.
```

<a id="3d-blender-17"></a>
### 140. 外部アセットゼロのBlender嵐の灯台

作成者 [@PawelJLisowski](https://x.com/PawelJLisowski) · 10 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-17#3d-blender-17)** · [元の投稿](https://x.com/PawelJLisowski/status/2122977741993660867)

単一プロンプトから1,000行超のBlender Pythonスクリプトを書き、夜の岩礁と暴風雨の灯台を10秒映像化。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-17#3d-blender-17"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-17.webp" width="560" alt="外部アセットゼロのBlender嵐の灯台 – Claude Opus 5.5"></a>

**プロンプト:**

```text
A lighthouse on a rocky coast in a violent storm at night. 10 seconds. One Python script. No assets." 

They both wrote 1k+ lines of blender code, all from single prompt.

Can you guess which is which?
```

<a id="3d-blender-18"></a>
### 141. Three.jsで『紅の豚』夕暮れ海上空戦を再現

作成者 [@NFT_Chen](https://x.com/NFT_Chen) · 14 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-18#3d-blender-18)** · [元の投稿](https://x.com/NFT_Chen/status/2103882415299350878)

白緑赤の戦闘機、紫の積乱雲、海面の反射、ジブリ風カメラワークをThree.jsワンショットで描き切った14秒Web3D。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-18#3d-blender-18"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-18.webp" width="560" alt="Three.jsで『紅の豚』夕暮れ海上空戦を再現 – Claude Opus 5.5"></a>

**プロンプト:**

```text
「用 web3D 复刻宫崎骏《红猪》日落海面上的经典空战：白绿红涂装战斗机、紫色积云、海面反光、吉卜力运镜，画面写 just breathe.」

建模、配色、云层、尾迹和镜头全部一次对齐，审美直接封神。

#Opus5_5 #宫崎骏 #红猪 #ThreeJS #Web3D #AIGC #vibecoding #审美天花板 #3D #AI #Dario #Anthropic
```

<a id="3d-blender-19"></a>
### 142. ゴッホ『星月夜』を歩く猫探し3Dゲーム

作成者 [@MandelDuck](https://x.com/MandelDuck) · 34 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-19#3d-blender-19)** · [元の投稿](https://x.com/MandelDuck/status/2103802923465768972)

単一プロンプトで生成した34秒の3Dゲーム。ゴッホの星月夜の街並みを散策しながら隠れた猫を見つけ出す。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-19#3d-blender-19"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-19.webp" width="560" alt="ゴッホ『星月夜』を歩く猫探し3Dゲーム – Claude Opus 5.5"></a>

**プロンプト:**

```text
can you make a 3d game where you walk around and spot cats inside of a van gogh painting? we can start with stary night and its town
```

<a id="3d-blender-20"></a>
### 143. 詩を映像化した逆さ世界のThree.js雪球

作成者 [@VinceLee766945](https://x.com/VinceLee766945) · 59 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-20#3d-blender-20)** · [元の投稿](https://x.com/VinceLee766945/status/2126171890343436444)

詩の一節を、ガラスの内側に積もる雪や頭上を流れる川、逆さの時計塔が浮かぶ59秒のThree.js 3D世界へ昇華。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-20#3d-blender-20"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-20.webp" width="560" alt="詩を映像化した逆さ世界のThree.js雪球 – Claude Opus 5.5"></a>

**プロンプト:**

```text
The snow never reached the ground.
It settled flake by flake on the inside of the glass.
When it gathered at the crown, the far plain lifted its head.
The river came back from behind the horizon and crossed overhead;
across the world a clock tower hung upside down, its spire aimed at the middle of us.
A sleigh went out by the east gate
and, without turning, came home through the western wood.
Then the cradle rocked again, and the same street only widened.
No one came back from the west.
The road has not changed.
Whether it leads home is written in the snow overhead.
Built with Claude Opus 5.5 + Three.js.
```

<a id="3d-blender-21"></a>
### 144. Three.js黄昏のボクセル崖都市・重慶

作成者 [@0xkkai](https://x.com/0xkkai) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-21#3d-blender-21)** · [元の投稿](https://x.com/0xkkai/status/2126074977002651904)

川沿いの崖に積み上がる重慶の街並みをボクセルで構築し、日暮れとともに無数の窓灯りが灯る30秒Three.js映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-21#3d-blender-21"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-21.webp" width="560" alt="Three.js黄昏のボクセル崖都市・重慶 – Claude Opus 5.5"></a>

**プロンプト:**

```text
chongqing in voxels: a city stacked on a cliff above a river, dusk
```

<a id="3d-blender-22"></a>
### 145. 200KBコード生成の月夜運河ゲーム『CatWalk』

作成者 [@blitast_studio](https://x.com/blitast_studio) · 36 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-22#3d-blender-22)** · [元の投稿](https://x.com/blitast_studio/status/2104003920251257328)

画像も音源もゼロで街並み・黒猫の歩行・ジャズ演奏まで約200KBのコードに収めたワンボタン3Dゲームの36秒映像。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=3d-blender-22#3d-blender-22"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/3d-blender-22.webp" width="560" alt="200KBコード生成の月夜運河ゲーム『CatWalk』 – Claude Opus 5.5"></a>

**プロンプト:**

```text
A black cat's night stroll along a moonlit canal 🐈‍⬛🌙

CatWalk — a one-button 3D browser game.
Zero image or audio files: the town, the cat's animation and the jazz are all generated in code. The whole game is ~200KB.

Claude Opus 5.5

▶
```

<a id="video-editing"></a>
## ✂️ 動画編集

> Claude が編集者として素材をカットし、After Effects や Resolve を操作し、デモリールをまとめます。 · 14 件

<a id="video-editing-01"></a>
### 146. 撮って出しのトーキングヘッド映像をテンポよく編集

作成者 [@sab8a](https://x.com/sab8a) · 37 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-01#video-editing-01)** · [元の投稿](https://x.com/sab8a/status/2103144778481475686)

字幕、グラフィック、音楽を求める1行の編集指示です。

https://github.com/user-attachments/assets/47a6a27f-677a-4fe6-b4ca-5e3026a69301

**プロンプト:**

```text
Cut a raw talking-head clip into a punchy, fun edit with subtitles, graphics and music
```

<a id="video-editing-02"></a>
### 147. 生成クリップで After Effects を操作する Opus 5.5

作成者 [@aicreataro](https://x.com/aicreataro) · 32 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-02#video-editing-02)** · [元の投稿](https://x.com/aicreataro/status/2103757144789221819)

ダンス動画から取ったスケルトンデータで、After Effects の文字、光、カメラを動かします。

https://github.com/user-attachments/assets/b73b7c64-9b33-478f-adfc-74c279a7d01e

**作り方（プロンプト非公開）:**

作者は曲と15秒のダンスクリップ2本を生成し、Opus 5.5 に After Effects を操作させました。ダンサーのスケルトンを1フレームずつ抽出し、それで文字、光、カメラを動かしています。出力は人が引き続き編集できる .aep プロジェクトです。応用できる書き出し：「このクリップからスケルトンを抽出し、After Effects でダンサーに歌詞と光を付けて。章ごとに別のエフェクトで。」

<a id="video-editing-03"></a>
### 148. DaVinci Resolve で編集した YouTube 動画1本

作成者 [@NickSpisak_](https://x.com/NickSpisak_) · 539 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-03#video-editing-03)** · [元の投稿](https://x.com/NickSpisak_/status/2103511092043628807)

Claude が編集者となり、MCP で Resolve を操作し、B ロールは HyperFrames で作りました。

https://github.com/user-attachments/assets/05ff9091-c704-4686-a40b-baf8f4c1a09b

**作り方（プロンプト非公開）:**

制作者はレコーダーの素材、MCP で操作する DaVinci Resolve、B ロールとアニメーション用の HyperFrames を使い、編集者役を Claude Opus 5.5 に任せました。成果物は9分の 4K 動画で、プロンプトはリンク先の動画と記事にあります。応用できる書き出し：「この素材を Resolve で9分の動画に編集して。間を詰め、B ロールのカードと字幕を加えて。」

<a id="video-editing-04"></a>
### 149. Grok で生成したダンス動画を Opus 5.5 が再編集

作成者 [@Gorden_Sun](https://x.com/Gorden_Sun) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-04#video-editing-04)** · [元の投稿](https://x.com/Gorden_Sun/status/2104009748874141941)

生成したままのクリップと編集後の版を並べて見せています。

https://github.com/user-attachments/assets/bea453e6-d1d3-4ddd-98b6-77beee2f5718

**作り方（プロンプト非公開）:**

作者は動画モデルで生成した素の動画と、Opus 5.5 が再編集して仕上げた版を並べて投稿し、編集アプリが脅かされるかもしれないと書いています。どちらも約15秒です。応用できる書き出し：「このクリップをビートに合わせたカット、字幕、タイトルカードで再編集して。元の音声はそのままで。」

<a id="video-editing-05"></a>
### 150. Opus が自分で作ったゲームをプレイしてハイライトを編集

作成者 [@rehan_shei](https://x.com/rehan_shei) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-05#video-editing-05)** · [元の投稿](https://x.com/rehan_shei/status/2103755997533839416)

Unity のゲーム、プレイ、30秒のデモリールまで、すべてモデルが担当しています。

https://github.com/user-attachments/assets/096b166c-7f68-4f0f-800b-26d2ef99d838

**作り方（プロンプト非公開）:**

作者は Unity のコマンドライン環境と Opus 5.5 でゲームを作り、モデルに複数のキャラクターでプレイさせて、ベストシーンをデモ動画につなげさせました。ゲームはブラウザでプレイでき、クリップは1920x1080で約30秒です。応用できる書き出し：「このゲームを各キャラクターでプレイして録画し、ベストシーンで30秒のデモリールを作って。」

<a id="video-editing-06"></a>
### 151. 11万個の物体を扱う WebGPU 物理ソルバーのデモリール

作成者 [@nybobs](https://x.com/nybobs) · 26 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-06#video-editing-06)** · [元の投稿](https://x.com/nybobs/status/2103385835328680050)

モデルがソルバーを作り、1つのプロンプトでデモリールまでまとめました。

https://github.com/user-attachments/assets/77298e62-d2b7-4ffd-80a3-eda1314366c0

**作り方（プロンプト非公開）:**

作者は Opus 5.5 を使い、論文で発表された物理ソルバーを WebGPU と Three.js で実装しました。この26秒のデモリールも、Claude Code へのプロンプト1つでモデルが組み立てたそうです。コードは MIT ライセンスで公開されています。応用できる書き出し：「このプロジェクトの25秒のデモリールを作って。カメラワーク、タイトルカード、字幕付きで。」

<a id="video-editing-08"></a>
### 152. 構成要素を指定した 15 秒の履歴書ショーリール

作成者 [@darel023](https://x.com/darel023) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-08#video-editing-08)** · [元の投稿](https://x.com/darel023/status/2103424524297420829)

冒頭 1 秒のフック、タイポ・図形・カメラ・色変化の 4 技法、音楽に合わせたカット割りと締めを指定しています。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-08#video-editing-08"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-08.webp" width="560" alt="構成要素を指定した 15 秒の履歴書ショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
You''re a world-class motion designer, and this is your 15-second résumé reel. Make it dynamic and confident: open with a striking hook in the first second, build through a sequence of distinct techniques (typography, shape play, camera moves, colour shifts), and land on a clean, memorable final frame. Pacing should feel like it''s cut to music. Go crazy.
```

<a id="video-editing-09"></a>
### 153. Open Edit で無音とフィラーを削った高速 SNS 編集

作成者 [@sab8a](https://x.com/sab8a) · 20 秒 · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-09#video-editing-09)** · [元の投稿](https://x.com/sab8a/status/2103591152847118409)

無音とつなぎ言葉を自動カットし、参照スタイルの字幕とグラフィック、音楽を重ねてテンポ良く仕上げます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-09#video-editing-09"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-09.webp" width="560" alt="Open Edit で無音とフィラーを削った高速 SNS 編集 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Use Open Edit - Can you edit this video into a snappy, fast-paced social media video with silences and filler words removed, and add subtitles to the video in the style of the reference that I've given you. It needs to be a fun edit with subtitles, graphics and music
```

<a id="video-editing-10"></a>
### 154. コードだけで描くマスコットのコロンビア旅モンタージュ

作成者 [@alarcon7a](https://x.com/alarcon7a) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-10#video-editing-10)** · [元の投稿](https://x.com/alarcon7a/status/2103228872577765420)

アンデスからカルタヘナ、ボゴタ、ココラ渓谷を巡りながら検索・翻訳・コード可視化を見せる 30 秒アニメです。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-10#video-editing-10"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-10.webp" width="560" alt="コードだけで描くマスコットのコロンビア旅モンタージュ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create a 30-second animation entirely in code featuring a travel and capability montage set in Colombia, with the Claude mascot as the main character. The animation showcases Claude exploring iconic Colombian locations while seamlessly demonstrating its evolution and mastery across its skillset since its initial release: processing search queries and maps while traveling through lush Andean coffee landscapes, translating and analyzing data on vibrant colonial streets in Cartagena, and executing complex reasoning and code visualization overlooking the panoramic skyline of Bogotá from Monserrate. Dynamic camera movements, energetic transitions, warm colorful aesthetics, ending in a confident stance in the Cocora Valley surrounded by giant wax palms.
```

<a id="video-editing-11"></a>
### 155. 中秋の縦型ショートを編集するマスコットの一鏡到底

作成者 [@Gorden_Sun](https://x.com/Gorden_Sun) · 57 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-11#video-editing-11)** · [元の投稿](https://x.com/Gorden_Sun/status/2103509008049144287)

カット割りや字幕、エフェクト入れから自作電子音とのビート同期までを 1 カットで見せ、最後に完成品を再生します。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-11#video-editing-11"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-11.webp" width="320" alt="中秋の縦型ショートを編集するマスコットの一鏡到底 – Claude Opus 5.5"></a>

**プロンプト:**

```text
Opus 5.5 是主角。制作一段动画，时长由你发挥。

主题是 CapCut 和短视频剪辑。Opus 5.5 正在一个充满趣味的剪辑工作流中制作一条有趣的社交媒体视频，包括裁剪片段、添加转场、字幕、特效，并让所有内容与音乐节拍同步。主题是中秋团圆。

整体氛围要呈现出活力、可爱、聪明又有魅力的感觉，同时加入几个幽默有趣的剪辑瞬间。整段动画应该采用单个连续镜头的形式，最终会发布到 社交媒体 上。

关于配乐：
你自己创作电子音乐，要完美卡点。
音乐风格需要有趣、现代、抓耳，适合短视频剪辑蒙太奇。不要加入人声。

结尾：
让 Opus 5.5 自豪地展示最终完成的剪辑作品并完整播放，并以 “Gorden Sun” 的作者身份署名结束。
```

<a id="video-editing-12"></a>
### 156. Playwright＋FFmpeg による時間駆動 HTML 動画パイプライン

作成者 [@xelandre__](https://x.com/xelandre__) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-12#video-editing-12)** · [元の投稿](https://x.com/xelandre__/status/2103473030160687413)

時刻から各フレームを純粋計算し、ヘッドレス Chrome で連番取得して FFmpeg でブラーとコード生成音を重ねます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-12#video-editing-12"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-12.webp" width="560" alt="Playwright＋FFmpeg による時間駆動 HTML 動画パイプライン – Claude Opus 5.5"></a>

**プロンプト:**

```text
Code-driven animation: an HTML/JS page where every frame is calculated from the time, captured frame by frame with headless Chrome (Playwright), then assembled with ffmpeg into an MP4 with motion blur and code-generated sound.
```

<a id="video-editing-14"></a>
### 157. コード生成で振り返る 90 秒の LLM 研究史モンタージュ

作成者 [@calebcterry](https://x.com/calebcterry) · 90 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-14#video-editing-14)** · [元の投稿](https://x.com/calebcterry/status/2103149485023023601)

初期の研究から 2026 年までの大規模言語モデルの歩みを、滑らかなトランジションと音楽に乗せてコードで描きます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-14#video-editing-14"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-14.webp" width="560" alt="コード生成で振り返る 90 秒の LLM 研究史モンタージュ – Claude Opus 5.5"></a>

**プロンプト:**

```text
Create an animation entirely in code featuring a growth montage of the history of LLMs, going back to the beginning of the first LLM research and leading up to the current day as of September 23rd, 2026. Ensure smooth transitions, appropriate emotionally impactful music, and professional quality.
```

<a id="video-editing-15"></a>
### 158. スローフェード禁止、Playwright＋FFmpeg 直行のショーリール

作成者 [@aichrislee](https://x.com/aichrislee) · 19 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-15#video-editing-15)** · [元の投稿](https://x.com/aichrislee/status/2103878567540961335)

毎秒のアクションと大見出し、本物のカメラ移動を単一 HTML に組み、質問なしで MP4 まで一気に出力させます。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-15#video-editing-15"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-15.webp" width="560" alt="スローフェード禁止、Playwright＋FFmpeg 直行のショーリール – Claude Opus 5.5"></a>

**プロンプト:**

```text
Make a dynamic 15-second motion graphics video that shows off everything you can do as a motion designer. Treat it like the showreel for a job you really want. Go all out: something moves every second, big type, bold color, real camera moves, no slow fades.

16:9, 1920x1080, 30 fps. Build it as one HTML file where every frame is a pure function of time, then render every frame with Playwright and stitch them into an MP4 with ffmpeg.

Do not ask me any questions. Just build it and give me the MP4.
```

<a id="video-editing-16"></a>
### 159. コード描画のレトロカートゥーン物語生成

作成者 [@wayofzorro](https://x.com/wayofzorro) · 85 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-16#video-editing-16)** · [元の投稿](https://x.com/wayofzorro/status/2126505611126849543)

1秒約3.5語のテンポで導入からオチまで構成し、背景の細部や脇役のリアクションまでコードで描く85秒縦型動画。

<a href="https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-claude-opus-5.5-video-prompts&utm_content=video-editing-16#video-editing-16"><img src="https://media.apiko.app/prompts/claude-opus-5-5-video-prompts/video-editing-16.webp" width="320" alt="コード描画のレトロカートゥーン物語生成 – Claude Opus 5.5"></a>

**プロンプト:**

```text
or just a topic. If I only give you a topic, pitch me five specific story ideas to choose from.
- How long are we going? Default to 60 to 90 seconds, with the option to make a 10-second test scene.
- What are we doing for voice? I can upload a voiceover, record a script you write, or go captions only.
- Am I uploading reference frames or a sound effects pack?

You decide the era, cast, locations and palette based on the story. If I give you references, study them at full size, then zoom in until you can see how the strokes taper, where the shadows break and what happens around the edges of the color.

2. Give me a story people actually want to finish

Open with one short line, in present tense, right in the middle of the worst or strangest thing that happens. Then tell me who this person is, what they wanted, where things went sideways and what the twist changes. Finish with one line that lands.

Keep the sentences short enough to say out loud. Aim for about 3.5 words per second with very little dead air. That gives you roughly 210 words for a minute. For a true story, check every factual claim and flag anything you couldn't confirm.

Give me three title options built around a specific action or outcome. Use formats like
```

<a id="faq"></a>
## ❓ よくある質問

<details>
<summary><b>Claude Opus 5.5 は動画を作れますか？</b></summary>

Claude Opus 5.5 が書くのは HTML ファイル、Remotion プロジェクト、Blender スクリプトなどのコードです。動画は手元のマシンでブラウザ、Remotion、Blender がレンダリングし、FFmpeg でつなぎます。

</details>

<details>
<summary><b>Claude Opus 5.5 の動画プロンプトを実行するには何をインストールすればよいですか？</b></summary>

カードによって異なります。HTML の手段なら Node と Playwright と FFmpeg、該当するカードでは Remotion か HyperFrames、Blender のカードでは Blender が必要です。モデル自身がツールをインストールできるよう、Claude Code の中で Claude Opus 5.5 を動かした制作者もいます。

</details>

<details>
<summary><b>これらの Claude Opus 5.5 プロンプトは無料で使えますか？結果の権利は誰にありますか？</b></summary>

プロンプトと動画の権利は、各カードに記載した制作者に帰属します。各カードから元の投稿へ移動できます。出発点として使い、再公開する前に制作者の条件を確認してください。

</details>

<details>
<summary><b>Claude Opus 5.5 のプロンプトは何語で書けばよいですか？</b></summary>

ここのプロンプトは制作者の原文のままで、Claude Opus 5.5 は英語と中国語に対応しています。指示は考えやすい言語で書き、画面上の文字は動画に必要な言語にしてください。

</details>

<details>
<summary><b>Claude Opus 5.5 の API でこれを実行するには？</b></summary>

Messages API で claude-opus-5-5 モデルにプロンプトを送り、返ってきたコードを保存します。エンドポイントとヘッダーは API ドキュメントに記載しています。

</details>

<details>
<summary><b>Claude Opus 5.5 の結果が動画と違うのはなぜですか？</b></summary>

モデルは決定的ではなく、制作者が別の effort レベル、ツール、音楽を使ったり、何度も修正したりしている場合があります。たとえば Notion の予告編は33バージョンかかりました。

</details>

<details>
<summary><b>Claude Opus 5.5 ではどの effort レベルを使えばよいですか？</b></summary>

レベルを明かした制作者は max、xhigh、または medium〜high を使っていました。API は low、medium、high、xhigh、max を受け付けます。thinking は max_tokens に含まれるので、コードの分の余裕を残してください。

</details>

<details>
<summary><b>Claude Opus 5.5 ではどのくらいの長さの動画を作れますか？</b></summary>

上限は明記されていません。カードは約8秒から12分超まであります。長さを書かなかった授業は7.6分になったので、プロンプトに長さを書いてください。

</details>

<details>
<summary><b>Claude Opus 5.5 は音楽や声も作りますか？</b></summary>

コードで音を合成するカードもあれば、音声合成、音楽生成ツール、ライセンス曲を取り入れるカードもあります。どれを使ったかは各カードの作り方に書いています。

</details>

<details>
<summary><b>これには Claude Opus 5.5 と Opus 5 のどちらを使うべきですか？</b></summary>

ここの作例は Opus 5.5 によるものです。迷っている場合は、APIKO に2つのモデルの比較記事があります。

</details>


<a id="related"></a>
## 🔗 関連リンク

- [Claude Opus 5.5 動画プロンプト集 · apiko.app](https://apiko.app/ja/claude-opus-5-5-video-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Claude Opus 5.5 のモデルページ](https://apiko.app/ja/models/claude-opus-5-5?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Claude API ドキュメント](https://apiko.app/ja/docs/api-manual/text-series/claude?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Claude Opus 5.5 と Opus 5 の違い](https://apiko.app/ja/blog/claude-opus-5-5-vs-claude-opus-5?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [APIKO チャット](https://apiko.app/ja/chat?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [Seedance 2.5 プロンプト集](https://apiko.app/ja/seedance-2-5-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-claude-opus-5.5-video-prompts)
- [APIKO API コード例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**その他のプロンプト集**

- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ja.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ja.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ja.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ja.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ja.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ja.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ja.md)

<a id="license"></a>
## 📄 ライセンスと出典

プロンプトと動画の権利は、各カードに記載した制作者に帰属します。各カードから元の投稿へ移動できます。 タイトル・解説・翻訳およびビルドスクリプトは [CC BY 4.0](LICENSE) で公開しています。

この一覧が役に立ったら、⭐ を付けてもらえると他の人にも届きやすくなります。
