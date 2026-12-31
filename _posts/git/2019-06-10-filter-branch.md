---
layout:        post
title:         "Gitの履歴からファイルを完全に削除する"
type:          How-To
description:   "git filter-repo（推奨）および旧git filter-branchを使い、指定したファイルを過去の全コミット履歴から完全に削除する方法。"
tags:          [git, filter-repo, filter-branch, history]
status:        stable
stale_after:   2029-12-31T00:00:00Z
generated:
  by:          human:tex2e
  at:          2019-06-10T10:13:06Z
verified:
  - by:        antigravity/gemini
    at:        2026-12-31T04:20:00Z
sources:
  - id:        git-filter-repo
    resource:  https://github.com/newren/git-filter-repo
    title:     "newren/git-filter-repo"
  - id:        git-filter-branch-docs
    resource:  https://git-scm.com/docs/git-filter-branch
    title:     "Git - git-filter-branch Documentation"
  - id:        github-removing-sensitive-data
    resource:  https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
    title:     "Removing sensitive data from a repository - GitHub Docs"
date:          2019-06-10
category:      Git
author:        tex2e
cover:         /assets/cover14.jpg
redirect_from:
comments:      true
published:     true
---

Gitで追加したファイルについて、過去のコミット履歴から完全に削除する方法について説明します。

### 推奨方法：`git filter-repo` を使う（現行）

現在 Git 公式および GitHub ドキュメントでは、`git filter-branch` は非推奨とされており、後継ツールの **`git filter-repo`** の利用が推奨されています。

誤操作によるデータ損失を防ぐため、作業用のミラークローンを新しく作成してから実行します。

```bash
# 1. バックアップを兼ねてミラークローンを作成
git clone --mirror https://github.com/<USER>/<REPO>.git
cd <REPO>.git

# 2. 指定したファイルを全履歴から削除（複数ある場合は --path を並べる）
git filter-repo --invert-paths --path filename

# 3. すべてのブランチとタグを強制プッシュ
git push origin --force --all
git push origin --force --tags
```

- `--path filename` と `--invert-paths` を組み合わせることで、「指定したファイル以外を残す＝指定ファイルを全履歴から削除する」動作になります。
- パスワードや API キーなどの機密情報を誤ってコミットした場合は、履歴削除だけで終わらせず、**必ず該当の認証情報を無効化・再発行（ローテーション）**してください。
- 共有リポジトリで履歴を書き換えた後は、他のメンバーにリポジトリの再クローンを依頼してください。

-----

### 旧手順：`git filter-branch` を使う（非推奨）

参考として、従来の `git filter-branch` を使う手順も残します。Git 公式ドキュメントで非推奨となっているため、新規の作業では上記の `git filter-repo` を使用してください。

```command
git filter-branch --index-filter 'git rm --cached --ignore-unmatch filename' HEAD
```

上の `filename` のところに、消したいファイル名を入れます。
実行すると全コミットに対して、対象のファイルがインデックスに存在する場合は、そのファイルを削除します。

以下オプションの説明です。

#### git filter-branch のオプション

- `--index-filter <cmd>`

    インデックス（コミットするファイルの一覧）を書き換えるためのフィルタを実行します

#### git rm のオプション

- `--cached`

    インデックスに登録されたファイルに対して、削除を行います

- `--ignore-unmatch`

    削除したいファイルが存在しない場合でも、0 (成功) を返します

-----

### 参考資料

- [newren/git-filter-repo](https://github.com/newren/git-filter-repo)
- [Git - git-filter-branch Documentation](https://git-scm.com/docs/git-filter-branch)
- [Removing sensitive data from a repository - GitHub Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
