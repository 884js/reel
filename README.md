# reel

縦型ショート動画（Instagram Reels / TikTok / YouTube Shorts）を、手持ちの素材から作る
エージェントスキル。[Diffusion Studio](https://diffusion.studio/) の `dapi` CLI を使う。

Claude Code / Codex / Cursor などで動く。

## 何をするか

**お手本にしたいリールを渡すと、その構成を型として抽出する。** 型は手元に貯まり、
以降は自分の素材を流し込むだけで同じ骨格の動画が作れる。

型は同梱していない。求める形式は人によって違うので、各自が育てる前提。

もうひとつの特徴として、**組み始める前に必ず構成案とテロップ全文を提示して止まる。**
テロップの文言は商材や言い回しに依存し、それは作る本人しか正解を持たないため。

## 前提

Diffusion Studio の `dapi` CLI が必要。

```sh
command -v dapi
```

見つからない場合:

```sh
# macOS 11+ / Apple silicon
brew install --cask diffusionstudio/tap/editor

# アプリは入っているが PATH に無い場合
sudo ln -sf "/Applications/Diffusion Studio.app/Contents/Resources/cli/bin/dapi" /usr/local/bin/dapi
```

非 macOS やソースからの導入は [references/install.md](references/install.md) を参照。

お手本を URL から取得する場合のみ `yt-dlp` も要る（`brew install yt-dlp`）。

## 導入

```sh
npx skills add <owner>/reel -g
```

`-g` でユーザー全体に入る。特定のエージェントだけなら `-a codex` のように指定する。

## 使い方

エージェントに話しかけるだけ。

```
このリールみたいなのを作りたい https://...
```
→ お手本から型を抽出して保存し、その型で組む

```
~/Desktop/素材 でリール作って
```
→ 保存済みの型から選ぶ。無ければ汎用の骨格で組む

いずれの場合も、**構成表とテロップ全文を提示したところで一度止まる。**
承認してから組み立てに進む。

## 手元に貯まるもの

```
~/.config/reel/
  patterns/          型 — どう見せるか
    <id>.md          仕様（尺配分・必要な絵・テロップ規則）
    <id>.tsx         雛形
  brands/            事実 — 何を言えるか
    <id>.md          商品の事実・使ってよい表現・NG表現・CTA
```

スキルの外にあるので、スキルを更新しても消えない。公開もされない。

**ブランド情報は使いながら貯まる。** 構成案の提示時に「これは確認が必要」と出した項目に
答えると、その内容が `brands/` に追記される。次回から同じことを聞かれなくなる。

## 費用

`probe` / `grab` / `filmstrip` / `waveform` / `fetch` / `mount` / `capture` / `render` は
すべて**無料のローカル処理**。アカウントも不要。

`transcribe`（文字起こし）/ `listen`（映像・音声への質問）/ 生成AI のみ
Diffusion Studio のクレジットを消費する。このスキルは使う前に必ず確認する。

構成の把握は無料の手段だけで足りることが多い。

## できないこと

- **再生速度を変えられない。** 早送りは不可。要所をジャンプカットで繋ぐ
- **色味のマッチングがない。** 別日・別照明の素材を繋ぐと継ぎ接ぎに見える
- 自動字幕は音声の文字起こしベース。ナレーションのない素材では機能しない
- お手本のカット検出は 2fps・最大30フレーム。1秒未満の高速カットは取りこぼす

## 真似てよい範囲

構成・尺・テンポ・テロップの型まで。

お手本の映像・音源は使わない。**文言もそのまま借りない**（型を写して語は新しく作る）。
型は表現のアイデアであって複製ではないが、文言や素材の流用は複製にあたる。

## 関連

- [diffusionstudio/skills](https://github.com/diffusionstudio/skills) —
  `editor` スキル。JSX の詳細な API リファレンスを持つ。表現を広げるなら併用推奨
- [diffusionstudio/editor](https://github.com/diffusionstudio/editor) — 本体（MPL-2.0）
