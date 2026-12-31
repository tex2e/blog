---
layout:        post
title:         "sedでBOM付きUTF-8からBOMを削除する"
type:          How-To
description:   "sedコマンドで先頭のバイト列xEFxBBxBFを置換し、複数テキストファイルからUTF-8のBOMを一括削除する方法。"
tags:          [shell, bash, sed, utf8, bom]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2023-04-09T10:12:37Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:20:00Z
date:          2023-04-09
category:      Shell
cover:         /assets/cover14.jpg
redirect_from: /shell/remove-utf8-dom
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

LinuxのBashでファイルからUTF-8のBOM（Byte Order Mark）情報を削除する方法について説明します。
テキストファイルからUTF-8のBOM情報を削除するには、sedコマンドを使用します。

```bash
sed -i '1s/^\xEF\xBB\xBF//' ファイル名
```

<br>

### UTF-8のBOM情報を削除する

複数のファイルからまとめてUTF-8のBOM情報を削除するには、以下のシェルスクリプトを実行します。

```bash
for filename in *.txt; do
  sed -i '1s/^\xEF\xBB\xBF//' "$filename"
done
```

sed でマッチした場合のみ置換されます。そのため、BOMが付いていないテキストファイルは、そのまま変わりません。

> 注意: 上記の手順は **GNU sed** を前提としています。macOS 標準の BSD sed では `-i ''` と空文字のバックアップ拡張子指定が必要になり、`\xEF\xBB\xBF` の16進エスケープもそのまま解釈されないため、Homebrew で入れた `gsed` を使うか、`LC_ALL=C sed -i '' "1s/^$(printf '\xEF\xBB\xBF')//"` のようにバイト列を展開して指定してください。

以上です。
