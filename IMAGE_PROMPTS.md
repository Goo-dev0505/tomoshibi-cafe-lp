# 画像・動画 生成プロンプト一式 ｜ 地下喫茶ともしび LP

LP内のプレースホルダー枠（`IMG-01`〜`IMG-08` / `MAP`）に差し込むための生成プロンプト集。
Pollo AI・Midjourney・各種画像/動画生成ツールで使える形式でまとめた。

**共通トーン**：地下にある自家焙煎の喫茶店。暗くて暖かい。煉瓦壁、低い天井、琥珀色（アンバー）のランプ、湯気、コクのある深煎り珈琲。レトロで静か。落ち着いた“隠れ家”の空気。
**共通の色設計**：ダークブラウン〜エスプレッソの背景、暖色のランプ光、クリーム色のハイライト。彩度は控えめ、コントラスト弱め、フィルム調。

> 使い方：英語プロンプトをそのままツールに貼り付け。`--ar` はMidjourney用のアスペクト比。Pollo AI等では各ツールの比率設定に置き換える。最後の Negative はノイズ除去用。

---

## IMG-01 ｜ ファーストビュー（ヒーロー背景）
- **役割**：トップの主役。横長・暗め・右側に光が抜ける構図（左に文字を載せるため左側は暗め）。
- **比率**：16:9（横長）`--ar 16:9`

**日本語**：地下の喫茶店の店内。低い天井と煉瓦の壁、奥のカウンターに琥珀色のランプがいくつも灯る。手前は暗く、奥に向かって暖かい光。湯気の立つ珈琲。誰もいない静かな夜の雰囲気。フィルム写真調。

**English (positive)**：
```
Interior of a cozy underground (basement) coffee shop at night, low ceiling, exposed brick walls, warm amber pendant lamps glowing in the back near a wooden counter, foreground in shadow, steam rising from a cup of coffee, intimate and quiet atmosphere, no people, cinematic film photography, soft warm lighting, shallow depth of field, muted warm tones, 35mm, grainy analog look --ar 16:9
```
**Negative**：`bright daylight, windows with sky, neon signs, text, watermark, oversaturated, modern minimalist white, people faces`

---

## IMG-02 ｜ ネルドリップで淹れる手元（コンセプト左）
- **役割**：コンセプト節の縦長ビジュアル。手仕事感・湯気。
- **比率**：4:5（縦）`--ar 4:5`

**日本語**：ネルドリップ（布フィルター）で深煎り珈琲を一杯ずつ落とす手元のクローズアップ。湯気が立ち、琥珀色の照明。背景はぼけた地下の店内。落ち着いた職人の所作。

**English**：
```
Close-up of hands brewing coffee with a nel drip cloth filter, pouring hot water from a gooseneck kettle, steam rising, dark roasted coffee dripping, warm amber light, blurred cozy basement cafe background, artisanal and calm mood, cinematic, shallow depth of field, film grain, warm muted tones --ar 4:5
```
**Negative**：`bright, clinical, plastic, text, watermark, extra fingers, deformed hands`

---

## IMG-03 ｜ カウンター席（ギャラリー・縦長大）
- **比率**：3:4（縦）`--ar 3:4`

**日本語**：地下喫茶のカウンター席。木のカウンター、真鍮のスツール、棚に並ぶ珈琲器具とカップ。琥珀色のスポット照明。温かく親密な空気。人物なし。

**English**：
```
Counter seating in an underground retro coffee shop, polished dark wood counter, brass bar stools, shelves with coffee equipment and cups behind, warm amber spotlights, intimate and warm, no people, cinematic interior photography, soft shadows, muted warm palette, film look --ar 3:4
```
**Negative**：`daylight, windows, modern white, neon, text, watermark, crowd`

---

## IMG-04 ｜ 奥のソファ席（ギャラリー・横長大）
- **比率**：16:9（横長）`--ar 16:9`

**日本語**：地下の奥にある古い革のソファ席。低いテーブル、暖色のテーブルランプ、煉瓦壁、観葉植物の影。落ち着いて長居したくなる空間。人物なし。

**English**：
```
Cozy corner with worn vintage leather sofa in a basement cafe, low wooden table, warm table lamp, exposed brick wall, soft plant shadows, inviting place to linger, no people, cinematic, warm low-key lighting, muted tones, film grain --ar 16:9
```
**Negative**：`bright, sterile, modern minimalist, text, watermark`

---

## IMG-05 ｜ 珈琲とプリン（ギャラリー・正方）
- **比率**：1:1 `--ar 1:1`

**日本語**：木のテーブルに置かれた、深煎り珈琲のカップと昔ながらの固いプリン（カラメル）。湯気。琥珀色の光。レトロな器。おいしそうな質感。

**English**：
```
A cup of dark roast coffee next to an old-fashioned firm custard pudding with caramel on a wooden table, steam rising, warm amber light, retro ceramic ware, appetizing texture, top-down-ish angle, cinematic food photography, muted warm tones, shallow depth of field --ar 1:1
```
**Negative**：`bright white plate, modern plating, text, watermark, plastic look`

---

## IMG-06 ｜ 階段とドア（ギャラリー・正方）
- **役割**：「地下へ続く階段」を象徴するカット。LPの世界観の核。
- **比率**：1:1 `--ar 1:1`

**日本語**：地上の路地から地下へ続く狭い階段。一番下に、小さな木の扉と「ともしび」のような暖色の看板灯がぼんやり灯る。夜、しっとりした石段。隠れ家の入口。

**English**：
```
Narrow staircase leading down from a back alley to a basement, a small wooden door at the bottom with a warm glowing lantern sign, night, damp stone steps, mysterious hidden-entrance mood, cinematic, warm amber glow against dark blue night, film photography, atmospheric --ar 1:1
```
**Negative**：`bright daylight, modern building, crowd, readable text, watermark`

---

## IMG-07 ｜ 15秒 店内紹介ムービー（動画）
- **役割**：LP中央の動画ストリップ。記事で言う「LPの上に置く15秒動画」。
- **比率**：16:7 前後の横長（ツールが対応する近い比率でOK）／長さ 10〜15秒

**日本語（絵コンテ）**：①地下へ続く階段をゆっくり降りるPOV → ②木の扉が開く → ③店内の琥珀色のランプ → ④ネルドリップで珈琲が落ちる → ⑤湯気の立つカップが置かれる。全体に暖色・スローテンポ・静かなジャズ想定。

**English (text-to-video / image-to-video)**：
```
Slow cinematic walkthrough of an underground retro coffee shop: descending a dim staircase, a wooden door opening, warm amber pendant lamps, hands brewing coffee with a nel drip filter, steam rising, a cup of dark coffee placed on a wooden counter. Cozy intimate mood, warm low-key lighting, gentle slow camera movement, film grain, shallow depth of field. 15 seconds.
```
**ヒント**：image-to-video が使えるツールなら、まず IMG-01 / IMG-06 を静止画で作り、それを起点に動かすと世界観が安定する。
**Negative / 注意**：`fast cuts, flashing, text overlays, distorted faces, jittery motion`

---

## IMG-08 ｜ レコードと棚（ギャラリー・横長大）
- **比率**：16:9（横長）`--ar 16:9`

**日本語**：店の棚に並ぶレコードと、ターンテーブル。脇に珈琲缶や古い本。琥珀色の間接照明。アナログで懐かしい質感。人物なし。

**English**：
```
Vinyl records lined up on a shelf next to a turntable in a cozy basement cafe, coffee tins and old books beside them, warm indirect amber lighting, analog nostalgic texture, no people, cinematic still life, muted warm tones, film grain --ar 16:9
```
**Negative**：`bright, modern, digital screens, text, watermark`

---

## MAP ｜ アクセス（地図 / 入口）
- **役割**：アクセス節。実装時は Google マップ埋め込みに差し替えてもよい枠。画像で雰囲気を出す場合は下記。
- **比率**：4:3 `--ar 4:3`

**日本語**：夜の路地と、花屋の角を曲がった先にある地下への階段の入口。暖色の看板灯。「ここを下りる」と分かる構図。イラスト調でも写真調でもよい。

**English**：
```
A quiet night alley with a small flower shop on the corner, leading to a basement staircase entrance with a warm glowing sign, illustrative map-like mood, cozy and inviting, warm amber accents against dark tones --ar 4:3
```
**実装メモ**：本番では `<iframe>` の Google マップ埋め込みに置き換えるのが実用的。

---

## 差し替え手順（メモ）
1. 各プロンプトで画像を生成（IMG-07は動画）。
2. 生成物を `tomoshibi-cafe/img/` に保存（例：`img-01.jpg`）。
3. `index.html` の対応する `<div class="ph">…</div>` を `<img src="img/img-01.jpg" alt="...">`（または動画は `<video>`）に置き換える。
4. ヒーローは背景なので、`.hero-bg .ph` を `<img>` に差し替え、`object-fit:cover; width:100%; height:100%` を付ける。

> 注意（記事の趣旨どおり）：実在店舗の写真・ロゴを無断で使わないこと。これはあくまで架空店舗のデモ用素材。
