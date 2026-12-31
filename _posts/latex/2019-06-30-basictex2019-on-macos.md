---
layout:        post
title:         "BasicTex2019 on MacOS"
type:          How-To
description:   "macOSでHomebrewとtlmgrを使ってBasicTeX 2019へアップデートし日本語環境やヒラギノフォント等を設定する手順。"
tags:          [latex, basictex, macos, tlmgr]
status:        deprecated
generated:
  by:          human:tex2e
  at:          2019-06-30T07:08:05Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:45:00Z
sources:
  - id:        ref-1
    resource:  https://doratex.hatenablog.jp/entry/20190502/1556775026
    title:     "MacTeX 2019 のインストール＆日本語環境構築法 - TeX Alchemist Online"
date:          2019-06-30
category:      LaTeX
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
---

> **追記（2026年12月）**: BasicTeX 2019 は古いリリースであり、現在の Homebrew では `brew cask` サブコマンドも廃止されています。macOS で導入する場合は `brew install --cask basictex`（または `brew install --cask mactex`）を利用してください。以下は 2019 年当時の記録です。

BasicTex2018 から BasicTex2019 にアップデートしたので、その方法についてメモします。
MacOS で BasicTex2019 へのアップデート手順は以下の通りです。
LaTeXのパッケージは必要に応じてインストールしてください。

```bash
brew cask reinstall basictex
brew upgrade ghostscript

# 全パッケージをアップデート
sudo tlmgr update --self --all
# デフォルトの用紙サイズをA4
sudo tlmgr paper a4

# 日本語対応
sudo tlmgr install collection-langjapanese
# 図の位置指定
sudo tlmgr install here
# newtxフォント
sudo tlmgr install newtx txfonts fontaxes helvetic boondox kastrup tex-gyre
# プレゼン作成
sudo tlmgr install beamer bxdpx-beamer
# TeXを画像にする用
sudo tlmgr install standalone
# 参照チェック
sudo tlmgr install refcheck
# 自動コンパイル
sudo tlmgr install latexmk

# MacOS ヒラギノ
sudo tlmgr repository add http://contrib.texlive.info/current tlcontrib
sudo tlmgr pinning add tlcontrib '*'
sudo tlmgr install japanese-otf-nonfree japanese-otf-uptex-nonfree ptex-fontmaps-macos cjk-gs-integrate-macos
sudo cjk-gs-integrate --link-texmf --cleanup
sudo cjk-gs-integrate-macos --link-texmf
sudo mktexlsr
sudo kanji-config-updmap-sys --jis2004 hiragino-highsierra-pron
# フォント確認
kanji-config-updmap-sys status
```

以上です。

-----

### 参照

- [\[Mac\] HomebrewとVSCodeで快適LaTeX環境構築 (2019)](https://qiita.com/skyloken/items/bb602494317ba0daa11f)
- [MacTeX 2019 のインストール＆日本語環境構築法 - TeX Alchemist Online](https://doratex.hatenablog.jp/entry/20190502/1556775026)
