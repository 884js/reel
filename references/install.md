# 前提ツールの導入

このスキルは Diffusion Studio の `dapi` CLI を使う。無ければ何も実行できない。

## 確認

```sh
command -v dapi && dapi --version
```

見つからない場合は下のいずれかで導入する。**ユーザーに手順を提示し、実行の可否を確認すること。**

## dapi

`dapi` はデスクトップアプリに同梱されている。npm では配布されていない。

**アプリは入っているが PATH に無い場合**（最も多い）

```sh
ls "/Applications/Diffusion Studio.app"
sudo ln -sf "/Applications/Diffusion Studio.app/Contents/Resources/cli/bin/dapi" /usr/local/bin/dapi
```

アプリメニューの **Diffusion Studio > Install dapi Command Line Tool** でも同じことができる。

**何も入っていない場合**（macOS 11+ / Apple silicon）

```sh
brew install --cask diffusionstudio/tap/editor
```

**非 macOS / ソースから**

```sh
git clone https://github.com/diffusionstudio/editor.git && cd editor
npm install && cp apps/web/.env.example apps/web/.env
npm run dev:desktop
npm run symlink:create --workspace=@diffusionstudio/cli
```

Node 20+ が要る。

## アプリの起動

`open` / `fonts` / `fetch` 以外のコマンドは、起動中のアプリと通信する。

```sh
dapi open -b     # ヘッドレス起動。編集UIが不要な作業はこれでよい
```

## アカウント

```sh
dapi whoami
```

`null` ならサインインしていない。ただし**このスキルが使う操作はすべて無料でアカウント不要**
（`probe` / `grab` / `filmstrip` / `waveform` / `mount` / `capture` / `render`）。
サインインが要るのは `transcribe` / `listen` / 生成AI だけ。

## editor スキル（推奨）

JSX の詳細な API リファレンスは diffusionstudio の `editor` スキルが持っている。
このスキルの雛形を超えた表現（3D、シェーダー、HTML オーバーレイ、生成AI）を使うなら入れる。

```sh
npx skills add diffusionstudio/skills -s editor -g
```

## yt-dlp（パターン抽出に必要なときだけ）

参考リールを URL から取得する場合のみ。ローカルファイルを渡されるなら不要。

```sh
brew install yt-dlp
```
