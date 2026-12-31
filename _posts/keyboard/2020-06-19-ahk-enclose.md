---
layout:        post
title:         "AutoHotKeyで選択文字をダブルクオーテーションや丸括弧で囲む"
type:          How-To
description:   "クリップボード退避を利用して選択中のテキストをダブルクオーテーションや丸括弧で囲むAutoHotkeyマクロの実装方法。"
tags:          [keyboard, autohotkey, windows]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2020-06-18T13:00:25Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:45:00Z
sources:
  - id:        ref-1
    resource:  https://stackoverflow.com/questions/9909713/autohotkey-to-put-the-selected-text-in-smart-quotes
    title:     "Autohotkey to put the selected text in smart quotes - Stack Overflow"
  - id:        ref-2
    resource:  https://gist.github.com/davebrny/088c48d6678617876b34f53571e92ee6
    title:     "📇 (autohotkey) - wrap selected text in *symbols*"
date:          2020-06-19
category:      Keyboard
cover:         /assets/cover14.jpg
redirect_from: /misc/ahk-enclose
comments:      true
published:     true
latex:         false
# sitemap: false
# feed:    false
---

> **注記（2026年12月）**: この記事は **AutoHotkey v1.1** の構文を対象としています。現在の **AutoHotkey v2**（[公式ドキュメント](https://www.autohotkey.com/docs/v2/)）では構文に非互換な変更があるため、v2 環境では適宜読み替えてください。

最近のエディタなら範囲選択して「"」を押すとダブルクオーテーションで囲まれたり、「(」を押すと丸括弧で囲まれたりしますが、古いエディタやIDEにはこのような機能がないので、AutoHotKeyでこの機能を作ります。

作成するAutoHotKeyは次の通りです。
F13 + (Shift + ) 2 でダブルクオート、F13 + (Shift + ) 8 で丸括弧で囲む処理が発動します（私の環境では CapsLock を F13 に割り当てています）。


```code
; 選択文字を「"」「'」「()」で囲む処理

F13 & ':: Enclose("'", "'")
F13 & ":: Enclose("""", """")
F13 & (:: Enclose("(", ")")
F13 & ):: Enclose("(", ")")

Enclose(begin, end) {
  oldClipboard = %Clipboard%
  Clipboard =
  Send, ^c
  ClipWait
  If (!ErrorLevel) {
    StringRight, LastChar, Clipboard, 1
    If (LastChar != "`n") {
      WinGetTitle, CurrentWinTitle
      Clipboard = %begin%%Clipboard%%end%
      ClipWait
      WinActivate, %CurrentWinTitle%
      Send, ^v
      Sleep 150
    }
    Clipboard = %oldClipboard%
  }
  Return
}
```

選択範囲を文字で囲む処理の流れを説明すると、

1. クリップボードを使うため、すでにクリップボードにある内容を退避させます。
2. 選択範囲をコピーします（Send ^c）
3. クリップボードにデータが格納されるのを待ちます（ClipWait）
4. クリップボードにデータがないとき（ErrorLevel != 0）、処理を中断します。
5. データの最後の1文字が改行のとき、処理を中断します。
6. データの前後に囲む文字を置いてクリップボードに格納します。
7. ペーストします（Send ^v）
8. 退避させた内容をクリップボードに戻します。

WinGetTitle と WinActivate のところは、アクティブなウィンドが処理中に変更しないことを保証するためのものです。


### 参考

- [Autohotkey to put the selected text in smart quotes - Stack Overflow](https://stackoverflow.com/questions/9909713/autohotkey-to-put-the-selected-text-in-smart-quotes)
- [📇 (autohotkey) - wrap selected text in *symbols*](https://gist.github.com/davebrny/088c48d6678617876b34f53571e92ee6)
- [WindowsでCapsLockをF13に変更する](/blog/keyboard/win-keymap-caps-to-ctrl)
