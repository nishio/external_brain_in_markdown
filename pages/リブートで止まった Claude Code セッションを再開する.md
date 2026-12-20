---
title: "リブートで止まった Claude Code セッションを再開する"
---

作業が完了してないClaude CodeがいたはずなのにSecurity Updateなどでマシンが再起動されてプロセスがいなくなってしまった時
- セッションの情報はローカルのファイルシステムにあるので再開できる
    - 1つ1つ調べて再開するのは手間だよね？
    - 再起動前に殺されたセッションだけ特定して復帰できる
    - 前の話: [[VSCode Remote ターミナル永続化]]

[リブートで止まった Claude Code セッションを、VS Code の「+」で attach できる tmux に再開する手順](https://gist.github.com/nishio/e1d43d4aeb9012e6669cc51ab6d58065)
