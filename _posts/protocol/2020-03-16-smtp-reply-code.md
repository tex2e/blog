---
layout:        post
title:         "SMTPの応答コードの一覧"
type:          Reference
description:   "RFC 5321で定義されているSMTPの3桁の応答コード一覧と、2桁目の数字が示す応答カテゴリ（構文・情報・接続・メールシステム）の意味をまとめています。"
tags:          [protocol, smtp, rfc5321, email]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2020-03-16T07:25:18Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T08:05:00Z
sources:
  - id:        ref-1
    resource:  https://tools.ietf.org/html/rfc821
    title:     "RFC 821"
  - id:        ref-2
    resource:  https://tools.ietf.org/html/rfc2821
    title:     "RFC 2821"
  - id:        ref-3
    resource:  https://tools.ietf.org/html/rfc5321
    title:     "RFC 5321"
  - id:        ref-4
    resource:  "https://tools.ietf.org/html/rfc5321#section-4.2.3"
    title:     "RFC 5321 -- 4.2.3. 応答コード"
date:          2020-03-16
category:      Protocol
cover:         /assets/cover5.jpg
redirect_from: /linux/smtp-reply-code
comments:      true
published:     true
# sitemap: false
# draft:   true
---

SMTP (Simple Mail Transfer Protocol) は1982年に[RFC 821](https://tools.ietf.org/html/rfc821)として標準化され、2001年に[RFC 2821](https://tools.ietf.org/html/rfc2821)、2008年に[RFC 5321](https://tools.ietf.org/html/rfc5321)に改定されました。
ここでは[RFC 5321 -- 4.2.3. 応答コード](https://tools.ietf.org/html/rfc5321#section-4.2.3)に書かれているSMTPの応答コードの一覧を示します。

### 応答コード

x, y, z は 0〜9 の数字が入ります。

| 応答コード | 意味
|---|---|
| **2yz** | **成功応答**
| 211 | システムの状態やシステムヘルプの応答
| 214 | ヘルプメッセージ（使用方法や非標準コマンドについての情報）
| 220 | 準備完了
| 221 | 通信チャネルは閉じている
| 250 | 要求されたメール処理が完了した
| 251 | 受信者が存在しないため \<forward-path> に転送する
| 252 | 受信者を確認できないがメッセージを受信し配送を試みる
| **3yz** | **成功中間応答**
| 354 | メールの入力を開始せよ; \<改行>.\<改行> で終了する
| **4yz** | **一時的な失敗応答**
| 421 | サービスは利用不可
| 450 | メールボックス利用不可
| 451 | 処理中に内部エラーが発生
| 452 | システム容量が不十分
| 455 | 未対応のパラメーター
| **5yz** | **恒久的な失敗応答**
| 500 | 文法エラー、不正なコマンド
| 501 | パラメーターの文法エラー
| 502 | コマンド未実装
| 503 | 不正なコマンド順序
| 504 | コマンドパラメーター未実装
| 550 | メールボックス利用不可
| 551 | 受信者が存在しない
| 552 | メールボックスの容量超過
| 553 | メールボックスの名前が不適切
| 554 | トランザクションの失敗
| 555 | MAIL FROM/RCPT TO パラメータが不正・未実装

### 応答コードの2桁目の数字

| 応答コード | ステータス | 意味
|---|---|---|
| x0z | 文法 | 文法エラーや未実装・不正なコマンドについての応答
| x1z | 情報 | ステータスやヘルプ要求への応答
| x2z | 接続 | 通信チャネルに関する応答
| x5z | メールシステム | 受信側メールシステムの問題
