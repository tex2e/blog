---
layout:        post
title:         "AutoHotkeyで3キー同時押し"
type:          How-To
description:   "AutoHotkeyでF13などのカスタム修飾キーを含む3キー同時押しのショートカットをGetKeyState関数で判定し実装する方法。"
tags:          [keyboard, autohotkey, windows]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2020-07-11T11:05:54Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:45:00Z
sources:
  - id:        ref-1
    resource:  https://www.autohotkey.com/docs/commands/GetKeyState.htm
    title:     "GetKeyState - Syntax & Usage \\| AutoHotkey"
date:          2020-07-11
category:      Keyboard
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

> **注記（2026年12月）**: この記事は **AutoHotkey v1.1** の構文を対象としています。現在の **AutoHotkey v2**（[公式ドキュメント](https://www.autohotkey.com/docs/v2/)）では構文に非互換な変更があるため、v2 環境では適宜読み替えてください。

3つのキーを同時入力するとき、例えば Ctrl + Shift + N は `^+n` ですが、CapsLock を Ctrl キーとしてF13に割り当てて使うとき `F13 & +n` と書くとコンパイルエラーになるので、これを回避する方法について説明します。

3キー同時押しを取得するには GetKeyState 関数を使います。
GetKeyState は任意のキーボードの状態を取得する関数で、第1引数でキーの名前、第2引数でキーのモード（省略時は論理キーの状態、"P"は物理キーの状態、"T"はOn/Offが切り替わったかを取得）を選択できます。

```code
F13 & n::
  if GetKeyState("Shift") {
    Send ^+n
    return
  }
  Send ^n
  return
```

上の例では、CapsLock(F13) + Shift + N を押したときは Ctrl + Shift + N が入力され、
CapsLock(F13) + N を押したときは Ctrl + N が入力されます。


### 参考

- [GetKeyState - Syntax & Usage \| AutoHotkey](https://www.autohotkey.com/docs/commands/GetKeyState.htm)
- [WindowsでCapsLockをF13に変更する](./win-keymap-caps-to-ctrl)
