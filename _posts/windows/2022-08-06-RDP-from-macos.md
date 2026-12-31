---
layout:        post
title:         "MacからWindowsへRDP接続するとキーボードがJISではなくUS配列になるとき"
type:          Troubleshooting
description:   "MacからWindowsへRDP接続時にキーボードがUS配列になる不具合について、レジストリのLayout Fileをkbd106.dllへ変更する対処法を解説。"
tags:          [windows, rdp, macos, registry, troubleshooting]
status:        stable
stale_after:   2027-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2022-08-06T08:49:00Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T07:10:00Z
sources:
  - id:        ref-1
    resource:  https://learn.microsoft.com/ja-jp/archive/blogs/askcorejp/rs4-rdp-keyboardlayout
    title:     "Windows 10 RS4 へのリモート デスクトップ接続時に、UWP アプリへの入力時のみキーボード配列が異なる事象について \\| Microsoft Learn"
  - id:        ref-2
    resource:  https://bitto.jp/posts/%E6%8A%80%E8%A1%93/%E3%83%8A%E3%83%AC%E3%83%83%E3%82%B8/rdp-keyboard/
    title:     "RDPでキーボードがJISではなくUSになってしまう問題 \\| 猫好きが猫以外のことも書く"
date:          2022-08-06
category:      Windows
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

> **注記（2026年12月）**: macOS 版の「Microsoft Remote Desktop」は 2024 年 9 月に **「Windows App」** へ改称されました。JIS / US 配列がずれる場合の Windows 側レジストリ（`kbd106.dll`）の対処法は引き続き有効です。

Macの「Microsoft Remote Desktop」からWindowsにRDP（リモートデスクトップ）接続する際にキーボードがJIS(日本語)ではなくUS(英語)配列になってしまうときは、Windows側のレジストリを編集すると事象が解消されます。

### 対処方法

接続先のWindowsで以下の作業を行います。

1. Win+R で regedit を入力してレジストリエディタを開き、以下のレジストリを開きます。

   **HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Keyboard Layouts\00000411**

2. Layout File を「KBDJPN.DLL」から「**kbd106.dll**」に書き換えます。

3. MacOSからRDP接続し、日本語キーボードとして認識されているか確認します。

以上です。

### 参考文献
- [Windows 10 RS4 へのリモート デスクトップ接続時に、UWP アプリへの入力時のみキーボード配列が異なる事象について \| Microsoft Learn](https://learn.microsoft.com/ja-jp/archive/blogs/askcorejp/rs4-rdp-keyboardlayout)
- [RDPでキーボードがJISではなくUSになってしまう問題 \| 猫好きが猫以外のことも書く](https://bitto.jp/posts/%E6%8A%80%E8%A1%93/%E3%83%8A%E3%83%AC%E3%83%83%E3%82%B8/rdp-keyboard/)
