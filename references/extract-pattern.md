# 参考リールから型を抽出する

ユーザーが「この動画みたいにしたい」と URL やファイルを渡してきたときの手順。
出力は `~/.config/reel/patterns/<id>.md` と `<id>.tsx` の2ファイル。

**記録するのは型であって文言ではない。** 詳細は末尾の「線引き」。

## 1. 取得する

```sh
dapi fetch "<URL>" -o "ref.%(ext)s"          # yt-dlp が要る
dapi fetch "<URL>" -f "bv*+ba/b" -o ref.mp4  # 最高画質を明示するとき
```

YouTube / TikTok / Instagram に対応。ローカルファイルならこの手順は飛ばす。

## 2. 素性を見る

```sh
dapi media probe ref.mp4
```

尺・解像度・fps・音声トラックの有無を控える。以降の判断に効く。

## 3. カット境界を取る

```sh
dapi media grab ref.mp4 --auto
```

2fps でスキャンし、絵が新しい状態に落ち着くたびにフレームを残す。ローカル処理・無料。

**検出が粗いときは等間隔サンプルに切り替える。**
同じ厨房・同じ構図が続くリールでは、カットが変わっても `--auto` が反応しないことがある。

```sh
dapi media grab ref.mp4 -c 12 --per-sheet 12
```

**分解能の限界**: `--auto` は 2fps（約0.5秒）、最大30フレーム。1秒未満の高速カットが
続くリールは取りこぼす。**取りこぼした可能性をユーザーに必ず伝えること。**

## 4. 音を見る

```sh
dapi media waveform ref.mp4
```

無音区間が返る。BGM が全編通しか、カットが拍に乗っているかを判断する。

## 5. 表に起こす

各カットについて、この3つを記録する。

| 時間 | 絵（何が映っているか・寄り引き） | テロップ |
|---|---|---|

そのうえで**テロップの並びを型として読む**。文言そのものは記録しない。

型の例:

```
誇張フック → 商品名 → 感覚 → 訴求 → 感想 → 量感 → 情緒 → CTA
問題提起 → 共感 → 反論 → 根拠 → 結論 → CTA
Before → 手順 → 手順 → After → CTA
```

併せて拾うもの:

- テロップの**画面内位置**（縦何%か）、サイズ感、色、装飾の有無、常時表示か
- 全カットの**尺配分**。特にどこに一番長い尺が割かれているか（＝見せ場）
- 時系列で始まるか、結論から始まるか
- テロップが1文で繋がっているか、独立しているか

## 6. 2ファイルに落とす

### `<id>.md`

```markdown
# <id>

**由来**: <どんな動画か>（尺 / 解像度 / fps）
**向いている題材**: <一般化した表現で>

## 尺の型

| role | 尺 | 必要な絵 |
|---|---|---|

## この型固有のテロップ規則

- 並び: <型の連鎖>
- 語彙の性質: <感覚 / 数字 / 対比 など>
- 締め: <CTAの形>

## レイアウト

- フルブリード or レターボックス
- テロップ: y=<px>、サイズ、色、装飾

## 注意

<他ジャンルへ流用するときの読み替え>
```

### `<id>.tsx`

`SLOTS` の `src` / `sourceIn` / `text` が空の雛形を作る。尺とレイアウトは埋めた状態にする。

```tsx
/* @jsxImportSource @diffusionstudio/jsx */
import { For } from "solid-js";
import type { Time } from "@diffusionstudio/jsx";

const W = 1080;
const H = 1920;
const VIDEO = { x: 0, y: 0, width: W, height: H, objectFit: "cover" as const };
const TEXT_Y = 730;      // 抽出した値
const TEXT_SIZE = 38;    // 抽出した値
const FONT = "Hiragino Sans";  // dapi fonts で確認して決める

type Slot = { role: string; src: string; sourceIn: Time; start: number; end: number; text: string };

const SLOTS: Slot[] = [
  { role: "hook", src: "", sourceIn: 0, start: 0, end: 2.3, text: "" },
  // 抽出した尺配分をそのまま並べる
];

function Caption(props: { text: string; start: number; end: number }) {
  return (
    <text x={0} y={TEXT_Y} width={W} height={120}
      textAlign="center" textBaseline="top"
      fontFamily={FONT} fontSize={TEXT_SIZE} fontWeight={400} fill="#FFFFFF"
      start={props.start} end={props.end}
      animations={[
        { type: "fade", duration: 0.15 },
        { type: "fade", phase: "out", duration: 0.15 },
      ]}>
      {props.text}
    </text>
  );
}

export default function Pattern() {
  return (
    <rect scene="<id>" name="<id>" width={W} height={H} fill="#000000">
      <sequence name="A-roll">
        <For each={SLOTS}>
          {(s) => <video src={s.src} {...VIDEO} start={s.start} end={s.end}
                         sourceIn={s.sourceIn} volume={-6} />}
        </For>
      </sequence>
      <For each={SLOTS}>{(s) => <Caption text={s.text} start={s.start} end={s.end} />}</For>
    </rect>
  );
}
```

## 7. 抽出結果を見せる

型を提示して、ユーザーに確認を取ってから保存する。読み違えている可能性があるため。

## 線引き

真似てよいのは **構成・尺・テンポ・テロップの型** まで。

- 参考リールの映像・音源は使わない
- **文言もそのまま借りない。** 型を写して語は新しく作る
- 抽出した参考動画のファイルは作業後に破棄してよい

型（何秒でどう見せるか）は表現のアイデアであって、複製ではない。
一方で文言や素材の流用は複製にあたる。ここを混ぜない。
