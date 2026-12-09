<div align="center">

<a href="https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-gpt-image-2.5-prompts"><img src="assets/banner.jpg" alt="Awesome GPT Image 2.5 プロンプト集" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-324_cases-111111)](README_ja.md#menu)
[![Try GPT Image 2.5 on APIKO](https://img.shields.io/badge/Try_GPT_Image_2.5-on_APIKO-4F46E5)](https://apiko.app/ja/models/gpt-image-2.5-flare?utm_source=github&utm_medium=badge&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=model_try)
[![GPT Image 2.5 API docs](https://img.shields.io/badge/GPT_Image_2.5-API_docs-111111)](https://apiko.app/ja/docs/api-manual/image-series/gpt-image-2.5-flare/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)
[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5_%E6%97%A5%E6%9C%AC%E8%AA%9E-Current-111111)](README_ja.md)

</div>

# Awesome GPT Image 2.5 プロンプト集

<a id="introduction"></a>
## 🌟 はじめに

**GPT Image 2.5 のプロンプト集。そのままコピーできる作例324件を生成画像付きで掲載。ポートレートやポスターから UI モックアップ、スプライトシート、画像編集まで揃えています。**

実際に良い画像が生成できた GPT Image 2.5 のプロンプトです。コピーするか、プレイグラウンドに送って細部を変えて使えます。

オンラインでの検索・絞り込み： [apiko.app/gpt-image-2-5-prompts](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=intro).

> [!NOTE]
> プロンプトは作成者が投稿した原文のまま掲載しているため、多くは英語です。タイトルと解説は私たちが執筆しました。すべての事例に作成者と元の投稿へのリンクを記載しています。

<a id="quick-start"></a>
## 🚀 クイックスタート

**ブラウザで使う：** 各事例の **APIKO で実行** リンクから [apiko.app](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=browser) の該当ページを開き、**使う** を押すと GPT Image 2.5 プレイグラウンドにプロンプトが入力されます。

**API で使う：** [APIKO API キー](https://apiko.app/ja/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=api_key) を作成し、非同期タスクを作成して画像が完成するまでステータスをポーリングします。

```bash
export APIKO_API_KEY="your_key_here"

TASK_ID=$(curl -s https://api.apiko.app/v1/images/generations \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "gpt-image-2.5-flare",
  "prompt": "A minimalist poster of a paper boat on a calm lake at sunrise, the title \"Morning\" in bold serif type.",
  "size": "16:9",
  "resolution": "1k",
  "quality": "medium",
  "async": true
}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')

# When status is "completed", the image is at data[0].url (kept for 24 hours).
while :; do
  TASK=$(curl -s https://api.apiko.app/v1/tasks/$TASK_ID \
    -H "Authorization: Bearer $APIKO_API_KEY")
  printf '%s\n' "$TASK"
  printf '%s' "$TASK" | grep -qE '"status": *"(completed|failed)"|"error": *\{' && break
  sleep 5
done
```

エンドポイント: `POST https://api.apiko.app/v1/images/generations` (タスク作成) · `GET https://api.apiko.app/v1/tasks/{id}` (ステータスと結果を取得)

<a id="how-to-write"></a>
## ✍️ GPT Image 2.5 プロンプトの書き方

このページのプロンプトに繰り返し出てくる5つの構成です。

- **写真** · `被写体 + 動作 + カメラとレンズ + 光 + 質感` — ポートレートのプロンプトは、レンズ（「50mm」）、撮影距離、光、肌や素材の細部を指定し、過度なレタッチなど避けたいことも書きます。
- **正確な文字** · `引用符で囲んだ文言 + 配置 + 書体` — 画像に入れる文言はすべて引用符で囲み、各行の位置と見た目を書きます。文章が長いときは、正しい綴りで出すよう指示します。
- **編集** · `変更点1つ +「それ以外はすべて維持」` — 編集のプロンプトは変更を1つだけ書き、顔、レイアウト、ライティングなど変えてはいけないものを最後に挙げます。
- **シートやグリッド** · `数 + グリッドの大きさ + 各マスの中身 + 背景` — ステッカーパック、スプライトシート、ポスターグリッドでは、マスの数と並べ方、背景を透過にするか単色にするかを書きます。
- **構造化した仕様** · `title、scene、subject、lighting、composition などのフィールド` — 長いプロンプトは JSON や Markdown のアウトラインで書かれ、使い回せるものには {subject} や [OBJECT] のような、あとで埋めるプレースホルダーを残しています。

**作例からわかること**

- **形をプロンプトに書く。** 多くのプロンプトは 9:16、3:4、1:3 などの比率や 4K などの解像度を本文に入れており、構図を出力サイズに合わせられます。
- **スタイルを実在の画材や時代に結び付ける。** 「昭和の旅行ポスター」「1994年の通販番組」「90年代のセルアニメ」と書けば、数語でルック全体が伝わります。
- **絵文字を素材に変える。** いくつかのプロンプトは絵文字1つをクローム、シルク、毛皮、紙、ビニール風船として描き、統一感のあるアイコンセットをすばやく作っています。
- **画面はコンポーネントで描写する。** UI のプロンプトは「素敵なウェブサイト」と書く代わりに、カラーモード、レイアウト、文字の階層、セクションを列挙しています。
- **アップロード画像に番号を振る。** 参照を使うプロンプトは「2枚目の画像」「image 2」と書き、どの画像が被写体でどの画像が背景かをモデルに伝えます。
- **アニメーションフレームはスケールを固定する。** スプライトのプロンプトはフレーム数、グリッド、キャラクターの大きさを固定し、切り分けたときにフレームがそろうようにしています。

<a id="menu"></a>
## 📑 目次

- [⭐ おすすめ](#featured) (6)
- [📷 ポートレート写真](prompts/portrait-photography_ja.md) (59) — レンズ、光、肌の質感、雰囲気まで、写真家への指示書のように書いた人物やスナップです。
- [🧩 キャラクター・ステッカー](prompts/characters-stickers_ja.md) (43) — キャラクター設定画、ちびキャラ、絵文字パック、ドット絵のスプライトシートを決まったグリッドに並べたものです。
- [🏞️ 風景・イラスト](prompts/scenes-illustration_ja.md) (49) — 画材や時代を指定した街並み、ミニチュア、絵画、シュールな場面です。
- [🪧 ポスター・ブランディング](prompts/poster-branding_ja.md) (69) — 文言を正確に出す必要があるポスター、表紙、ロゴ、カードです。
- [📣 商品・広告](prompts/product-ads_ja.md) (29) — 商品写真、パッケージ、看板、広告コンセプト。絵文字を立体物にしたものも含みます。
- [🖥️ UI・Web デザイン](prompts/ui-web_ja.md) (29) — アプリ画面、ランディングページのセクション、デスクトップ画面をコンポーネント単位で描写します。
- [📊 インフォグラフィック](prompts/infographics_ja.md) (19) — ラベルとレイアウトまで書き込んだ図解、教材、レシピ、スライドです。
- [✏️ 画像編集](prompts/image-editing_ja.md) (27) — アップロードした写真の1か所だけを変え、ほかはそのまま残すプロンプトです。
- [❓ よくある質問](#faq)
- [🔗 関連リンク](#related)

<a id="featured"></a>
## ⭐ おすすめ

<a id="poster-branding-05"></a>
### 156. 昭和の日本の旅行ポスター

作成者 [@Goodmanprotocol](https://x.com/Goodmanprotocol/status/2097542746273726753) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=poster-branding-05#poster-branding-05)** · [元の投稿](https://x.com/Goodmanprotocol/status/2097542746273726753)

<a href="https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=poster-branding-05#poster-branding-05"><img src="https://media.apiko.app/prompts/gpt-image-2-5-prompts/poster-branding-05.webp" width="320" alt="昭和の日本の旅行ポスター – GPT Image 2.5"></a>

**プロンプト:**

```text
Create a premium, ultra-refined Showa-era Japanese vintage travel poster for [LOCATION].

FORMAT: Vertical 3:4 | Collector’s travel poster | Mid-century Japanese railway tourism aesthetic

CORE CONCEPT

Create a beautifully composed, instantly recognizable travel scene representing [LOCATION]. Feature its most iconic landmark, architecture, landscape, streets, transportation, and atmospheric details, selecting elements that naturally define the destination.

Reimagine the scene as an authentic 1960s–1970s Japanese railway tourism poster, inspired by classic Japanese National Railways travel advertising and sophisticated vintage screen-printed graphics.

The result should feel like an originally designed vintage poster, not a modern photograph with a retro filter.

VISUAL STYLE

Use bold geometric forms, simplified architecture, clean perspective lines, strong silhouettes, and elegant flat graphic shapes.

Combine sophisticated mid-century Japanese graphic design with traditional screen-print and lithographic aesthetics. Keep the composition cinematic, balanced, spacious, and visually striking.

People and vehicles should be minimal and stylized rather than photorealistic.

COLOR & PRINT TEXTURE

Use a restrained vintage palette of:
deep navy blue, warm ivory/aged paper, muted mustard yellow, and vermilion red accents.

Use flat printed color fields rather than digital gradients. Add subtle paper grain, authentic ink texture, slight ink wear, and delicate vintage print misregistration for a convincing screen-printed feel.

Avoid neon colors, glossy 3D rendering, excessive photorealism, modern AI-art aesthetics, and overly saturated colors.

TYPOGRAPHY & LAYOUT

Reserve generous negative space at the bottom for elegant vintage typography.

Main title: "[LOCATION]"
Large, bold, geometric sans-serif lettering.

Add a refined, location-appropriate subtitle beneath it with generous letter spacing.

Place 2026 discreetly at the bottom left and No.01 at the bottom right.

Typography should feel authentic to a premium Japanese railway tourism poster: restrained, elegant, highly legible, and perfectly integrated into the artwork.

FINAL RESULT

Create a timeless, sophisticated Japanese Showa-era travel poster that feels like a rare original screen-printed railway advertisement from the 1960s–1970s, while showcasing the unique identity, beauty, and most recognizable visual characteristics of [LOCATION].

IMPORTANT: Make [LOCATION] immediately recognizable. Prioritize iconic local landmarks, authentic architecture, distinctive landscapes, and culturally characteristic details. Do not invent generic scenery that could represent any destination.
```

<a id="scenes-illustration-13"></a>
### 115. LEGO ブロックで作る上海・外灘

作成者 [@LaplaceYoung](https://github.com/LaplaceYoung/awesome-gpt-image-2.5/blob/main/docs/cases/033-imported-.md) · 4:3 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=scenes-illustration-13#scenes-illustration-13)** · [元の投稿](https://github.com/LaplaceYoung/awesome-gpt-image-2.5/blob/main/docs/cases/033-imported-.md)

<a href="https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=scenes-illustration-13#scenes-illustration-13"><img src="https://media.apiko.app/prompts/gpt-image-2-5-prompts/scenes-illustration-13.webp" width="480" alt="LEGO ブロックで作る上海・外灘 – GPT Image 2.5"></a>

**プロンプト:**

```text
创作一幅高度精细且色彩鲜艳的乐高版上海外滩景象。前景是经典的外滩历史建筑群，用乐高砖块精致还原西式与新古典主义立面，包括钟楼、穹顶与柱廊；乐高小人们沿江漫步、拍照、观光，街道旁停着经典样式的乐高汽车。中景是蓝色半透明乐高砖拼出的黄浦江，江上有乐高渡轮与游览船。对岸陆家嘴高楼林立：东方明珠塔、上海中心、金茂大厦等超现代乐高摩天楼色彩丰富、造型逼真。天空为乐高明亮蓝色，点缀白色积木云朵，午后阳光，等距俯视全景。
```

<a id="characters-stickers-03"></a>
### 62. 透過背景の 3D 絵文字ステッカー9個

作成者 [@BAXSCTO](https://x.com/BAXSCTO/status/2097554076494102704) · 1:1 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=characters-stickers-03#characters-stickers-03)** · [元の投稿](https://x.com/BAXSCTO/status/2097554076494102704)

<a href="https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=characters-stickers-03#characters-stickers-03"><img src="https://media.apiko.app/prompts/gpt-image-2-5-prompts/characters-stickers-03.webp" width="480" alt="透過背景の 3D 絵文字ステッカー9個 – GPT Image 2.5"></a>

**プロンプト:**

```text
基于我上传的图片，
设计一套  3D 表情包 1:1 透明贴纸页，
包含 9 个各不相同的贴纸，
按 3X3 网格排列每个贴纸呈现不同的表情、姿势或反应。贴纸之间留出较宽且完全透明的间隔。
无背景、阴影或重叠元素，融入🚀🎉🥳🤟
```

<a id="portrait-photography-01"></a>
### 1. 漁船で網を繕う年季の入った船乗り

作成者 [@OpenAI](https://developers.openai.com/api/docs/guides/image-prompting#control-style-and-lighting) · 2:3 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=portrait-photography-01#portrait-photography-01)** · [元の投稿](https://developers.openai.com/api/docs/guides/image-prompting#control-style-and-lighting)

<a href="https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=portrait-photography-01#portrait-photography-01"><img src="https://media.apiko.app/prompts/gpt-image-2-5-prompts/portrait-photography-01.webp" width="320" alt="漁船で網を繕う年季の入った船乗り – GPT Image 2.5"></a>

**プロンプト:**

```text
Create a photorealistic candid photograph of an elderly sailor standing on a small fishing boat.
He has weathered skin with visible wrinkles, pores, and sun texture, and a few faded traditional sailor tattoos on his arms.
He is calmly adjusting a net while his dog sits nearby on the deck. Shot like a 35mm film photograph, medium close-up at eye level, using a 50mm lens.
Soft coastal daylight, shallow depth of field, subtle film grain, natural color balance.
The image should feel honest and unposed, with real skin texture, worn materials, and everyday detail. No glamorization, no heavy retouching.
```

<a id="poster-branding-08"></a>
### 159. ミッドセンチュリー風 3 x 3 ポスターグリッド

作成者 [@LaplaceYoung](https://github.com/LaplaceYoung/awesome-gpt-image-2.5/blob/main/docs/cases/06-mid-century-modern-posters.md) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=poster-branding-08#poster-branding-08)** · [元の投稿](https://github.com/LaplaceYoung/awesome-gpt-image-2.5/blob/main/docs/cases/06-mid-century-modern-posters.md)

<a href="https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=poster-branding-08#poster-branding-08"><img src="https://media.apiko.app/prompts/gpt-image-2-5-prompts/poster-branding-08.webp" width="320" alt="ミッドセンチュリー風 3 x 3 ポスターグリッド – GPT Image 2.5"></a>

**プロンプト:**

```text
Create a perfectly aligned 3 x 3 grid of nine mid-century modern motivational posters sharing one limited palette.
Exact headlines: Travel Farther, CREATE, GROW TOGETHER, LISTEN MORE, FIND YOUR BALANCE, DRINK MORE WATER, LEARN SOMETHING NEW, SEE THE BEAUTY, CHOOSE KINDNESS.
Flat printed poster aesthetic, equal gutters, no mockup frames.
```

<a id="scenes-illustration-04"></a>
### 106. 印象派風ガッシュの街並み

作成者 [@LaplaceYoung](https://github.com/LaplaceYoung/awesome-gpt-image-2.5/blob/main/docs/cases/11-impressionist-cityscape.md) · 3:4 · **[▶ APIKO で実行](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=scenes-illustration-04#scenes-illustration-04)** · [元の投稿](https://github.com/LaplaceYoung/awesome-gpt-image-2.5/blob/main/docs/cases/11-impressionist-cityscape.md)

<a href="https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-gpt-image-2.5-prompts&utm_content=scenes-illustration-04#scenes-illustration-04"><img src="https://media.apiko.app/prompts/gpt-image-2-5-prompts/scenes-illustration-04.webp" width="320" alt="印象派風ガッシュの街並み – GPT Image 2.5"></a>

**プロンプト:**

```text
A vertical impressionist gouache and thick-oil painting of San Francisco on a bright clear day.
View downhill along a steep residential street toward San Francisco Bay. Pastel-colored houses and dense rounded trees frame both sides of the descending street.
In the distance, the Golden Gate Bridge stretches horizontally across brilliant blue water, painted in vivid vermilion red. Coit Tower appears on the right hillside.
Joyful saturated palette, loose confident brushwork, visible thick paint texture, palette-knife marks.
Mid-century California plein-air painting feeling. 3:4. No text. No photographic rendering.
```

- **[📷 「ポートレート写真」の全 59 件を見る](prompts/portrait-photography_ja.md)**
- **[🧩 「キャラクター・ステッカー」の全 43 件を見る](prompts/characters-stickers_ja.md)**
- **[🏞️ 「風景・イラスト」の全 49 件を見る](prompts/scenes-illustration_ja.md)**
- **[🪧 「ポスター・ブランディング」の全 69 件を見る](prompts/poster-branding_ja.md)**
- **[📣 「商品・広告」の全 29 件を見る](prompts/product-ads_ja.md)**
- **[🖥️ 「UI・Web デザイン」の全 29 件を見る](prompts/ui-web_ja.md)**
- **[📊 「インフォグラフィック」の全 19 件を見る](prompts/infographics_ja.md)**
- **[✏️ 「画像編集」の全 27 件を見る](prompts/image-editing_ja.md)**

<a id="faq"></a>
## ❓ よくある質問

<details>
<summary><b>これらの GPT Image 2.5 プロンプトは無料で使えますか？</b></summary>

どのプロンプトもコピー・編集・実行できます。プロンプトと生成画像の権利は各カードに記載した制作者にあるため、生成画像を商用で再利用する前に元の投稿を確認してください。

</details>

<details>
<summary><b>GPT Image 2.5 のプロンプトは何語で書けばよいですか？</b></summary>

英語でも中国語でも使えます。ここのプロンプトは制作者の原文のまま掲載しており、翻訳していないので、そのままコピーしてください。

</details>

<details>
<summary><b>API で GPT Image 2.5 のプロンプトを実行するには？</b></summary>

モデル gpt-image-2.5-flare または gpt-image-2.5-sunburst で、画像生成エンドポイントにプロンプトを送ります。prompt は必須で、n は1にする必要があります。ドキュメントでは "async": true を指定し、GET /v1/tasks/:task_id を5〜10秒ごとにポーリングする方法を推奨しています。完了した結果は24時間保存されます。

</details>

<details>
<summary><b>GPT Image 2.5 はどのサイズに対応していますか？</b></summary>

解像度は 1k、2k、4k で、size には 3:1、21:9、16:9、3:2、4:3、1:1、3:4、2:3、9:16、1:3 の10種類のアスペクト比のいずれかを指定します。比率ごとに各段階の固定ピクセルサイズが決まっており、API ページに一覧があります。

</details>

<details>
<summary><b>GPT Image 2.5 で参照画像を使って写真を編集できますか？</b></summary>

はい。API は0〜16枚の参照画像とマスクを受け付け、このページの編集カードもその仕組みを使っています。マスクを使うと変更範囲を限定できます。

</details>

<details>
<summary><b>GPT Image 2.5 の料金はどう計算されますか？</b></summary>

画像1枚ごとではなく、各結果が使ったトークン数で課金されます。品質は low、medium、high、xhigh、max、auto から選べ、品質が高いほど出力トークンが増えます。現在の料金はモデルページで確認できます。

</details>

<details>
<summary><b>gpt-image-2.5-flare と gpt-image-2.5-sunburst の違いは何ですか？</b></summary>

APIKO のドキュメントでは、どちらもパラメーター、サイズ、参照の上限、トークン課金が同じで、それ以外の違いは記載されていません。このページのプロンプトはどちらの ID でも実行できます。

</details>

<details>
<summary><b>GPT Image 2.5 の結果がカードと違って見えるのはなぜですか？</b></summary>

画像モデルは決定的ではないため、同じプロンプトでも実行ごとに結果が変わります。制作者が別の設定やツールを使ったり、出力を後から編集したりしている場合もあります。

</details>

<details>
<summary><b>GPT Image 2.5 の画像に正確な文字を入れるには？</b></summary>

文言を引用符で囲み、各行の位置と文字の見た目を書き、文章は短くします。上の「ポスター・ブランディング」のカードがその型を示しています。使う前に、結果の綴りを必ず確認してください。

</details>


<a id="related"></a>
## 🔗 関連リンク

- [GPT Image 2.5 プロンプト集 · apiko.app](https://apiko.app/ja/gpt-image-2-5-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.5-prompts)
- [GPT Image 2.5 Flare](https://apiko.app/ja/models/gpt-image-2.5-flare?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.5-prompts)
- [GPT Image 2.5 Sunburst](https://apiko.app/ja/models/gpt-image-2.5-sunburst?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.5-prompts)
- [GPT Image 2](https://apiko.app/ja/models/gpt-image-2?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.5-prompts)
- [GPT Image 2 プロンプト集](https://apiko.app/ja/gpt-image-2-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.5-prompts)
- [AI 画像生成](https://apiko.app/ja/image-generator?utm_source=github&utm_medium=related&utm_campaign=awesome-gpt-image-2.5-prompts)
- [APIKO API コード例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**その他のプロンプト集**

- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ja.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ja.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ja.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ja.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ja.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ja.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ja.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ja.md)

<a id="license"></a>
## 📄 ライセンスと出典

プロンプトと生成画像の権利は、各カードに記載した制作者に帰属します。各カードから元の投稿へ移動できます。 タイトル・解説・翻訳およびビルドスクリプトは [CC BY 4.0](LICENSE) で公開しています。出典リポジトリのライセンスは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) をご覧ください。

この一覧が役に立ったら、⭐ を付けてもらえると他の人にも届きやすくなります。
