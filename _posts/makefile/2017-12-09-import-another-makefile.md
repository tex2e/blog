---
layout:        post
title:         "Makefileから別のMakefileをimportする・実行する"
type:          How-To
description:   "Makefileからincludeディレクティブで別ファイルを読み込む方法と、サブディレクトリへ移動してmakeを実行する際の$(PWD)指定法を説明します。"
tags:          [makefile, gnu-make]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2017-12-09T03:41:08Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T07:10:00Z
date:          2017-12-09
category:      Makefile
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
---

Makefileから別のMakefileをimportしたり、実行したりする方法について。
ディレクトリ構造は以下のようなのを想定しています。

```
.
├── Makefile      <= 実行するMakefile
└── sub/
    └── Makefile  <= 呼び出されるMakefile
```

include
----------

別のMakefileをimportするには、`include`を使います。

#### プログラム

```
# ./Makefile

include sub/Makefile
```

```
# ./sub/Makefile

subprocess:
	@echo "This is a subprocess."
```

#### 実行結果

```
$ make subprocess
This is a subprocess.
```


cd sub && make
----------------

下のディレクトリに移動してから実行したい場合もあります。
その時は `cd sub && make` とするのですが、実行してみると
「/bin/sh: line 0: cd: sub: No such file or directory」
と怒られてしまいます。
どうやら Makefile 内で実行する /bin/sh は相対パスで cd できない様なので、代わりに
`cd "$(PWD)/sub" && make`
と書きます。

#### プログラム

```
# ./Makefile

subprocess:
	cd "$(PWD)/sub" && make subprocess
```

> **補足（2026年12月）**: GNU Make でサブディレクトリの Makefile を呼び出す場合は、`$(MAKE) -C sub subprocess` と書く方が推奨されます。`-j`（並列実行）やコマンドライン変数・オプションが正しく引き継がれ、`PWD` に依存せずに動作します。

```
# ./sub/Makefile

subprocess:
	@echo "This is a subprocess."
```

#### 実行結果

```
$ make subprocess
cd "path/to/sub" && make subprocess
This is a subprocess.
```

以上です。
