---
layout:        post
title:         "GitHubへTCP/443番ポートでssh接続を行う"
type:          Troubleshooting
description:   "TCP/22番ポートが遮断された環境でssh.github.comの443番ポート経由でGitHubへSSH接続するための~/.ssh/config設定。"
tags:          [git, github, ssh, network]
status:        stable
stale_after:   2027-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2023-10-14T04:14:48Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:20:00Z
sources:
  - id:        ref-1
    resource:  https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port
    title:     "Using SSH over the HTTPS port - GitHub Docs"
  - id:        ref-2
    resource:  https://qiita.com/yuikoito/items/672cd9e2c62a5d897b72
    title:     "githubでssh: connect to host github.com port 22エラーが発生した - Qiita"
date:          2023-10-14
category:      Git
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
latex:         false
photoswipe:    false
# sitemap: false
# feed:    false
---

インターネットへのTCP/22ポートの通信が拒否されているときに、GitHubとSSHでgit pullやgit pushしたいときの対処法について説明します。

TCP/22ポートでSSH接続ができるときは、22番ポートに接続するとSSHのバージョン情報が返ってきます。逆に接続できないときは何も表示されません。
```bash
$ telnet github.com 22
SSH-2.0-babeld-dd067d10
```

GitHubでは22番ポートの代わりに443番ポートでもSSH接続することができます。
接続先を「ssh.github.com」、ポート番号を443にして接続できるかは以下のコマンドで確認できます。
```bash
ssh -T -p 443 git@ssh.github.com
```

接続できることを確認したら「~/.ssh/config」に以下の設定を追加します（IdentityFileはGitHubのSSH公開鍵認証で使用している秘密鍵を指定してください）。
以下の設定を追加することで、github.com への通信が ssh.github.com に自動的に切り替わります。

```config
Host github.com
    HostName ssh.github.com
    Port 443
    IdentityFile ~/.ssh/id_ed25519
    User git
```

Linux / macOS で設定ファイルを新規作成した場合は、パーミッションを `chmod 600 ~/.ssh/config` にしておきます（権限が広すぎると SSH が設定の読み込みを拒否します）。

最後に、接続先を「github.com」にして通常通りSSH接続できればOKです。
```bash
ssh -T git@github.com
```

以上です。

### 参考資料

- [Using SSH over the HTTPS port - GitHub Docs](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port)
- [githubでssh: connect to host github.com port 22エラーが発生した - Qiita](https://qiita.com/yuikoito/items/672cd9e2c62a5d897b72)
