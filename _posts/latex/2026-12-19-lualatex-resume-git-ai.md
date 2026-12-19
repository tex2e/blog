---
layout:        post
type:          How-To
title:         "履歴書・職務経歴書をLuaLaTeXとGitで管理する"
description:   "Microsoft 365未契約のmacOS環境で、履歴書・職務経歴書をLuaLaTeXとGitで管理し、4ページから2ページへのAI添削も安心して進められた運用手順と構成を解説します。"
tags:          [latex, lualatex, git, ai, resume]
status:        stable
stale_after:   2027-12-19T00:00:00Z
generated:
  by:          antigravity/gemini
  at:          2026-12-19T04:30:00Z
sources:
  - id:        tamacom-rireki
    resource:  https://www.tamacom.com/rireki-j.html
    title:     "多摩通信社 履歴書スタイル (rireki.sty)"
  - id:        cloudlatex-resume
    resource:  https://cloudlatex.io/templates/192
    title:     "Cloud LaTeX 職務経歴書テンプレート"
  - id:        hellowork-resume-guide
    resource:  https://jsite.mhlw.go.jp/niigata-hellowork/content/contents/000229362.pdf
    title:     "ハローワーク 職務経歴書の書き方"
date:          2026-12-19
category:      LaTeX
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

この記事では、履歴書と職務経歴書を LuaLaTeX と Git で管理し、AI による添削と組み合わせる運用方法を紹介します。
具体的なディレクトリ構成、ビルド設定、組版時のポイントに加え、実際に転職活動で使ってみて良かった点と注意点をまとめます。

結論から言うと、一番大きなメリットは Git で差分管理できることです。
特に、書きたいことをすべて詰め込んで 4 ページほどに膨らんだ職務経歴書を、AI に添削してもらいながら 2 ページに収めるような大幅な修正を、心理的な抵抗なく思い切って実行できた点が非常に快適でした。

### LuaLaTeX を選んだ理由

私は普段 iMac（macOS）を使っており、Microsoft 365 などの Office サブスクリプションは契約していません。
そのため、数年前に転職活動をしたときは Google ドライブ上の Google ドキュメント（Word 相当の機能）で履歴書と職務経歴書を作成していました。

しかし、Google ドキュメントでの管理は次のような点でかなり大変でした。

- **レイアウト調整のストレス**: 表の幅や余白、改ページ位置が少しずれるたびに手作業で微調整する必要がある。
- **ファイルが増殖しがち**: 「どこまで戻れるか分からない」という不安から、`職務経歴書_v2` や `職務経歴書_最終_修正版` のようなコピーが増えてしまう。
- **変更箇所を追いにくい**: 数年後に改めて経歴を書き換えるとき、「前回どんな表現でまとめたか」「何を削って何を残したか」を振り返りにくい。

そこで今回は、文章と体裁をプレーンテキストで分離でき、Git と自然に組み合わせられる LuaLaTeX で履歴書・職務経歴書を管理することにしました。

### Git 管理と AI 添削のメリット

実際に LuaLaTeX + Git で運用してみると、単に「PDF がきれいに組める」こと以上に、**編集や添削がとても楽になった**と感じています。

#### 差分による変更履歴の追跡

`.tex` ファイルや下書きの Markdown はすべてテキストなので、`git diff` や `git log` で変更内容を正確に追えます。
前回と今回でどの実績を追加したか、表現をどう言い換えたか、応募先に合わせてどの強調ポイントを変えたかが一目で分かります。
数年後にまた書類を更新することになっても、履歴を辿れば当時の考え方や書き方をすぐに取り戻せます。

#### 4 ページから 2 ページへの大幅な削減

今回の転職活動では、最初から簡潔に書こうとするのではなく、まずは書きたいことや実績をすべて書き出してみました。
その結果、職務経歴書はいったん 4 ページほどまで膨らみました。

そこから読みやすさを優先して AI に添削してもらい、最終的に 2 ページに収める構成へ大幅に絞り込みました。
Word や Google ドキュメントで同じことをしようとすると、「大きく削ったら元の文章に戻せないかもしれない」「どこを消したか見失うかもしれない」という不安から、どうしても思い切って削りにくくなります。

一方、Git で管理していれば、添削前の状態をコミットしておくだけでいつでも復元できます。
どの段落が削られ、どこが圧縮されたのかも差分で明確に確認できるため、AI による大胆な構成変更や削ぎ落としをためらわずに実行できました。

#### コメントによる面接用メモの保持

2 ページに収めるために泣く泣く削った詳細なエピソードや、聞かれたら補足したい技術的背景は、LaTeX のコメントとして `.tex` ファイル内にそのまま残しておきました。

```latex
% メモ（聞かれたら答える内容）：
% - 方式選定の背景や、別案と比較して採用した理由
% - 数値改善のために計測したボトルネックの詳細
```

コメント行は PDF には一切出力されませんが、ソースファイル上には文脈が残ります。
書類の見た目（2 ページにすっきり収めること）と、自分の記憶・面接対策の材料を 1 つのリポジトリに共存させられるのは、テキスト形式ならではの強みです。

### ディレクトリ構成とビルド環境

この記事で紹介する構成は、以下の環境で動作を確認しています。

- OS: macOS
- TeX 環境: TeX Live 2026（`LuaHBTeX, Version 1.24.0`）

リポジトリ内の構成は次のとおりです。

```text
resume/
├── .agents/
│   └── skills/
│       └── resume-review/
│           └── SKILL.md           # AI添削の手順・チェック観点
├── .gitignore
├── Makefile
├── photo.jpg                      # 証明写真（JPEG/PNG）
├── rireki.sty                     # 履歴書スタイルファイル
├── rireki.tex                     # 履歴書ソース（B5判2ページ）
├── shokumukeirekisho_draft.md     # 添削・壁打ち用のMarkdown下書き
└── shokumukeirekisho.tex          # 職務経歴書ソース（A4判2ページ）
```

#### .gitignore の設定

ビルドで生成される中間ファイルや PDF は管理対象から外し、テキストのソースとスタイルファイルだけを Git で追跡します。

```gitignore
*.aux
*.dvi
*.log
*.out
*.pdf
```

#### Makefile の設定

`lualatex` を直接呼び出して、履歴書と職務経歴書の両方をまとめてビルドできるようにしています。

```makefile
TARGETS = rireki.pdf shokumukeirekisho.pdf
LATEX = lualatex

all: $(TARGETS)

rireki.pdf: rireki.tex rireki.sty
	$(LATEX) -interaction=nonstopmode -halt-on-error rireki.tex

shokumukeirekisho.pdf: shokumukeirekisho.tex
	$(LATEX) -interaction=nonstopmode -halt-on-error shokumukeirekisho.tex

view: $(TARGETS)
	open $(TARGETS)

clean:
	rm -f $(TARGETS) *.dvi *.aux *.log *.out
```

`make` を実行すれば `rireki.pdf` と `shokumukeirekisho.pdf` が生成され、`make view` で macOS のプレビュー等からすぐに開けます。
相互参照や PDF アウトラインを確定させたい場合は、必要に応じて `lualatex` を 2 回実行します。

### LuaLaTeX での組版ポイント

#### 履歴書（B5 判 2 ページ）

履歴書は [多摩通信社の履歴書スタイル（`rireki.sty`）](https://www.tamacom.com/rireki-j.html) をベースにしています。
`rireki.tex` の冒頭で実行エンジンを判定し、LuaLaTeX でコンパイルしたときに `ltjsarticle` と `luatexja-preset` を使う構成にしています。

```latex
\newif\iflualatex
\ifdefined\directlua
  \lualatextrue
\fi

\iflualatex
\documentclass[b5j]{ltjsarticle}
\usepackage[deluxe,nfssonly]{luatexja-preset}
\usepackage{graphicx}
\else
\documentclass[uplatex,b5j]{jsarticle}
\usepackage[dvipdfmx]{graphicx}
\fi
\usepackage{rireki}
```

従来の upLaTeX + `dvipdfmx` ではなく LuaLaTeX を使うことで、JPEG や PNG 形式の証明写真を EPS に変換せずそのまま埋め込めて、直接 PDF を出力できます。
また、`rireki.tex` の日付欄に `\現在日付{\the\year 年\the\month 月\the\day 日}` と書いておけば、提出前にビルドし直すだけで作成日が自動で当日になります。

```latex
\姓{\LARGE 山田}
\名{\LARGE 太郎}
\現在日付{\the\year 年\the\month 月\the\day 日}
\顔写真{photo.jpg}
\連絡先{\texttt{example@example.com}}
```

#### 職務経歴書（A4 判 2 ページ）

職務経歴書は [Cloud LaTeX の職務経歴書テンプレート](https://cloudlatex.io/templates/192) や [ハローワークの案内資料](https://jsite.mhlw.go.jp/niigata-hellowork/content/contents/000229362.pdf) を参考に、装飾や色は使わず、明朝体の本文とゴシック体太字の見出しだけでシンプルに組んでいます。

プリアンブルで工夫したのは次の 3 点です。

1. **不要なビルド情報の埋め込みを抑える**: `\pdfvariable suppressoptionalinfo` を指定し、ローカルのファイルパスや TeX のバナー情報などを PDF に含めないようにしつつ、`\hypersetup` で作成者やタイトルを明示します。
2. **余白と行間を数値で管理する**: `geometry`・`\baselinestretch`・`enumitem` で余白や箇条書き間隔を細かく制御することで、2 ページに収める調整が再現性高く行えます。
3. **孤立行（Orphan）を防ぐ**: ページ末尾に見出しや箇条書きの太字タイトルだけが取り残されないよう、`needspace` パッケージ（`\Needspace{...}`）と `\nopagebreak` を併用します。

最小限のプリアンブル例は次のとおりです。

```latex
\pdfvariable suppressoptionalinfo \numexpr
    0
    + 1 % PTEX.FullBanner
    + 2 % PTEX.FileName
    + 4 % PTEX.PageNumber
    + 8 % PTEX.InfoDict
\relax

\documentclass[10pt,a4paper]{ltjsarticle}
\usepackage[haranoaji,deluxe]{luatexja-preset}
\usepackage[top=20mm,bottom=20mm,left=22mm,right=22mm]{geometry}
\usepackage{enumitem}
\usepackage{needspace}
\usepackage[unicode,hidelinks]{hyperref}

\renewcommand{\baselinestretch}{0.97}
\setlength{\parindent}{1\zw}
\setlength{\parskip}{0pt}
\setlist[itemize]{leftmargin=1.5\zw,nosep,topsep=1pt}
\setcounter{secnumdepth}{0}
\pagestyle{plain}
\raggedbottom

\renewcommand{\today}{\the\year 年\the\month 月\the\day 日}
\hypersetup{
  pdfauthor={山田 太郎},
  pdftitle={山田 太郎 — 職務経歴書},
  pdfsubject={職務経歴書}
}
```

### AI 添削ワークフロー

今回の運用では、いきなり `.tex` ファイルを AI に書き換えさせるのではなく、次のようなステップを踏みました。

1. **まずは Markdown で全部書き出す**: `shokumukeirekisho_draft.md` に書きたい実績やエピソードを自分の言葉で書き出し、AI から面接官視点での深掘り質問や削減候補を出してもらいます。
2. **書面に載せる内容とコメントに残す内容を仕分ける**: 2 ページに収めるために優先度の高い内容だけを本文に残し、細かすぎる補足はコメントとして退避します。
3. **確定した内容を `.tex` に反映してビルドする**: `shokumukeirekisho.tex` へ同期し、`lualatex` で PDF を生成します。
4. **PDF の見た目を確認して微調整する**: 最終ページに数行だけ溢れていないか、ページ末尾に太字タイトルだけが取り残されていないかを目視で確認し、必要なら `\Needspace` や文章量を調整します。

こうした添削の観点やチェック手順は、`.agents/skills/` にスキルとしてまとめておくと、同じ基準で繰り返しレビューできて便利です。
複数ツールでスキルを共有する構成については、[Claude Code・Codex・Antigravityでリポジトリのスキルを共有する](../misc/share-agent-skills) で詳しく紹介しています。

### 運用上の注意点

メリットの大きい運用ですが、いくつか気をつけておくべき点もあります。

- **リポジトリの公開範囲に注意する**: 履歴書や職務経歴書には氏名・住所・連絡先・職歴・証明写真などの機微な個人情報が含まれます。リモートに置く場合は必ず **Private リポジトリ**にするか、ローカル Git のみで管理し、誤って公開しないようにしてください。
- **初期セットアップのコスト**: すでに LaTeX 環境があり、テキストエディタと Git に慣れている人にはとても相性が良い一方、ゼロから環境を作る場合は TeX Live や BasicTeX の導入・日本語フォント設定に少し手間がかかります。

### まとめ

iMac を使っていて Microsoft 365 を契約していない環境でも、**LuaLaTeX × Git × AI** の組み合わせにすることで、Google ドキュメント時代に大変だったレイアウト調整やファイル管理がずっと楽になりました。

とくに「まずは書きたいことを全部書いて 4 ページにし、Git で履歴を残しながら AI と一緒に 2 ページへ絞り込む」という進め方は、情報の網羅性と読みやすさを両立しやすく、非常に相性が良いと感じています。
普段から Git や LaTeX を使っている方の参考になれば幸いです。

### 参考資料

- [多摩通信社: 履歴書スタイル (rireki.sty)](https://www.tamacom.com/rireki-j.html)
- [Cloud LaTeX: 職務経歴書テンプレート](https://cloudlatex.io/templates/192)
- [ハローワーク: 職務経歴書の書き方（PDF）](https://jsite.mhlw.go.jp/niigata-hellowork/content/contents/000229362.pdf)
- [Claude Code・Codex・Antigravityでリポジトリのスキルを共有する](../misc/share-agent-skills)
