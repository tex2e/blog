---
layout:        post
title:         "Windows共有フォルダにGitベアリポジトリを作る"
type:          How-To
description:   "新規サーバを立てずにWindowsのファイル共有フォルダ上にGitベアリポジトリを作成し、社内LANで共有運用する設定手順。"
tags:          [git, windows, samba, bare-repository]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2020-12-09T12:00:42Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:20:00Z
sources:
  - id:        git-config-docs
    resource:  https://git-scm.com/docs/git-config
    title:     "Git - git-config Documentation"
date:          2020-12-04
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

社内LANで共有のGitレポジトリを作りたいけど新しくサーバを立てたくない、という場合は、共有フォルダ上にGitレポジトリを作って、これをローカルリポジトリとして運用する方法があります。
その設定方法について説明します。

まず、必要な環境は次の通りです。

- サーバー：Windowsファイル共有（samba）がある
- ローカル：Git for Windows がインストール済み

共有のGitベアレポジトリを作るには、まず共有フォルダにエクスプローラーで入って、レポジトリを作りたいフォルダで右クリックから「Git Bash Here」をします。
プロンプトが起動したら、次のコマンドを入力してリモートレポジトリを作ります。

```bash
$ git init --bare --shared
Initialized empty shared Git repository in //192.168.XX.XX/path/to/gitrepo
```

この共有フォルダにアクセスできる人は全員このリモートレポジトリからclone, pullでき、同様にpushもできます。

次のコマンドを入力してローカルレポジトリにcloneしてみましょう。

```bash
$ git clone //192.168.XX.XX/path/to/gitrepo
Cloning into 'gitrepo'...
warning: You appear to have cloned an empty repository.
done.
```

リモートの接続先は共有フォルダのパスになります。

```bash
$ git remote -v
origin  //192.168.XX.XX/path/to/gitrepo (fetch)
origin  //192.168.XX.XX/path/to/gitrepo (push)
```

共有フォルダにアクセスできる人ならpush時のパスワードは不要です。

```bash
$ git push origin master

To //192.168.XX.XX/path/to/gitrepo
 * [new branch]      master -> master
```

GitHubやGitLabのようにブラウザで閲覧しながらMergeRequestを出すとかはできませんが、バージョン管理のバックアップ的な意味で作るのはありかもしれません。

### 補足（Git 2.35.2 以降・デフォルトブランチ）

- **所有者の不一致エラー（`detected dubious ownership`）**: Git 2.35.2 以降のセキュリティ強化により、Windows 共有フォルダ（SMB）上のリポジトリで `git` コマンドがエラーになることがあります。信頼できる社内共有リポジトリに限り、以下のコマンドで `safe.directory` に追加してください。
  ```bash
  git config --global --add safe.directory '//192.168.XX.XX/path/to/gitrepo'
  ```
- **デフォルトブランチ名**: 現在の Git の設定によっては初期ブランチが `main` になるため、`git push origin master` の部分は利用中のブランチ名（`main` または `master`）に読み替えてください。

以上です。

### 参考資料

- [Git - git-config Documentation](https://git-scm.com/docs/git-config)
