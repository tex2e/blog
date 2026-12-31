---
layout:        post
title:         "useradd, usermod によるLinuxグループへの追加"
type:          How-To
description:   "useradd -Gによる新規ユーザ作成時のグループ割り当てやusermod -aGによる既存ユーザへの追加方法と注意点を説明します。"
tags:          [linux, user-management, useradd, usermod]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2021-05-23T13:39:25Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:45:00Z
date:          2021-05-22
category:      Linux
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

### useradd -G (新規ユーザ作成時にグループ追加)
useradd コマンドを使うことで、ユーザを追加することができます。
```bash
sudo useradd user1
```

ユーザ追加時にグループにも追加するには -G オプションを使います。

```bash
sudo useradd user1 -G docker
```

`cat /etc/passwd` で正しくユーザ追加できたか確認できます。

### usermod -aG (既存ユーザをグループに追加)

ユーザが所属するサブグループに追加します。
`-a` を付け忘れると追加ではなく上書きになってしまうので注意。
特に sudoersのユーザはグループ追加に失敗するとsudoする権限がなくなるので要注意 (sudoというグループに所属するユーザはsudoが実行できるため。/etc/sudoers 参照)

```bash
sudo usermod -aG docker user1
```

`cat /etc/group` で正しくユーザをグループに追加できたか確認できます。
変更したグループ所属は、既存セッションには即座に反映されないため、再ログインするか `newgrp docker` 等を実行して反映させます。


### グループ所属確認

ユーザの追加と所属が正しくできたかは `id` コマンドで確認できます。

```bash
$ id user1
uid=1002(user1) gid=1002(user1) groups=1002(user1),998(docker)
```

以上です。
