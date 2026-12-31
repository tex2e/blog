---
layout:        post
title:         "Gitの履歴内のコミットしたユーザ名を全て変更する"
type:          How-To
description:   "git filter-repoの--mailmap（推奨）および旧git filter-branchを使い、過去すべてのコミットに含まれるAuthorとCommitterの情報を一括変更する方法。"
tags:          [git, filter-repo, filter-branch, history]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2019-06-23T08:39:03Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:20:00Z
sources:
  - id:        git-filter-repo
    resource:  https://github.com/newren/git-filter-repo
    title:     "newren/git-filter-repo"
  - id:        ref-1
    resource:  https://git-scm.com/docs/git-filter-branch
    title:     "Git - git-filter-branch Documentation"
  - id:        ref-2
    resource:  https://stackoverflow.com/questions/750172/how-to-change-the-author-and-committer-name-and-e-mail-of-multiple-commits-in-gi
    title:     "How to change the author and committer name and e-mail of multiple commits in Git?"
date:          2019-06-22
category:      Git
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
---

Gitの履歴にあるコミットしたユーザ名やメールアドレスを過去に遡って全て変更する方法について説明します。
全てのコミットには必ず **Author** (プログラムの作成者) と **Committer** (コミットした人) の情報が記録されています。

### 推奨方法：`git filter-repo --mailmap` を使う（現行）

現在 Git 公式では `git filter-branch` は非推奨となっており、後継ツールの **`git filter-repo`** と `--mailmap` オプションを使う方法が推奨されています。

まず、変更前後の対応を書いた `.mailmap` ファイルを用意します。

```text
Correct Name <correct@example.com> <old@example.com>
```

次に、バックアップを取ったリポジトリ（または新規の `--mirror` クローン）で実行します。

```bash
git filter-repo --mailmap .mailmap
```

- `--mailmap` は Author・Committer・Tagger の名前とメールアドレスを一括で書き換えます。
- 共有リポジトリに反映する場合は、`git push origin --force --all` および `git push origin --force --tags` で強制プッシュし、他のメンバーに再クローンを依頼してください。

-----

### 旧手順：`git filter-branch --env-filter` を使う（非推奨）

参考として、従来の `git filter-branch` を使う手順も残します。Git 公式ドキュメントで非推奨となっているため、新規の作業では上記の `git filter-repo` を使用してください。

コミット時に Author と Committer の名前は環境変数を使っているため、環境変数を変更するためのフィルタオプション `--env-filter` を使って次のように書きます。

```bash
git filter-branch --env-filter '
OLD_EMAIL="以前使用していたメールアドレス"
CORRECT_NAME="正しい名前"
CORRECT_EMAIL="正しいメールアドレス"
if [ "$GIT_COMMITTER_EMAIL" = "$OLD_EMAIL" ]
then
    export GIT_COMMITTER_NAME="$CORRECT_NAME"
    export GIT_COMMITTER_EMAIL="$CORRECT_EMAIL"
fi
if [ "$GIT_AUTHOR_EMAIL" = "$OLD_EMAIL" ]
then
    export GIT_AUTHOR_NAME="$CORRECT_NAME"
    export GIT_AUTHOR_EMAIL="$CORRECT_EMAIL"
fi
' --tag-name-filter cat -- --branches --tags
```

このように書くことで、全てのブランチとタグに書かれてある Author と Committer を修正することができます。

もし、レポジトリを自分一人でしか使っていない場合は、次のように書くこともできます（ただし、この操作を共用レポジトリでやると、**他人のコミットを自分のコミットに書き換えてしまう**ので注意してください）。

```bash
git filter-branch --env-filter '
CORRECT_NAME="正しい名前"
CORRECT_EMAIL="正しいメールアドレス"

export GIT_COMMITTER_NAME="$CORRECT_NAME"
export GIT_COMMITTER_EMAIL="$CORRECT_EMAIL"
export GIT_AUTHOR_NAME="$CORRECT_NAME"
export GIT_AUTHOR_EMAIL="$CORRECT_EMAIL"
' --tag-name-filter cat -- --branches --tags
```

以上です。


-----

### 参考文献

- [newren/git-filter-repo](https://github.com/newren/git-filter-repo)
- [Git - git-filter-branch Documentation](https://git-scm.com/docs/git-filter-branch)
- [How to change the author and committer name and e-mail of multiple commits in Git?](https://stackoverflow.com/questions/750172/how-to-change-the-author-and-committer-name-and-e-mail-of-multiple-commits-in-gi)
