---
title: "pstack"
---

[[Cursor]]の poteto（Lauren Tan）が公開しているエージェント用のスキル集
- [cursor/plugins](https://github.com/cursor/plugins) の pstack、MIT ライセンス
- [[Claude Code]]でも `/plugin marketplace add cursor/plugins` → `/plugin install pstack@cursor-plugins` で入る
- 解説: [[Coji Mizoguchi]]「pstack のアーキテクチャ解説と日本語リファレンス」 [https://llyql57e4w.artifactshare.link/](https://llyql57e4w.artifactshare.link/)

<img src='https://scrapbox.io/api/pages/nishio/Claude/icon' alt='Claude.icon' height="19.5"/> 構造
- 4層: mode（112行の振り分け役）→ playbook 22 → principle 24 → ツールスキル 34
- 二段階読み込み：まず「いつ使うか」1行ずつの索引を読み、当たったものだけ本文を読む
    - 1回の判断で読む量が 339行 → 37行 に減る
- 原則を名乗るなら、その回に本文を読み、変わった判断と組にして書く
- サブエージェントへの prompt の1行目で worker.md を読ませ、孫にも同じ指示を入れさせる
- 書いた本人に検証させない：書いていないエージェントの判定だけを数える
- 同じ失敗が2回起きたら lint かテストにする。スキルの変更はブラインド評価で採否を決める

<img src='https://scrapbox.io/api/pages/nishio/Claude/icon' alt='Claude.icon' height="19.5"/> [[KarpathyのLLM Wiki]]との比較
- 同じところ
    - どちらも Markdown のファイル群でできたハーネスで、常に読むのは短い1枚、本文は名前で引きに行く
        - pstack の mode と、LLM Wiki の CLAUDE.md の操作表（1行の定義＋「詳細（実行前に読む）」）は同じ形
    - 会話から教訓を戻す reflect と[[file back]]は同じ操作。戻す先が手順か知識ページかが違う
    - 書いた本人に合否を決めさせない。LLM Wiki 側では弱いモデルで書いて強いモデルで監査する
    - 判断ログは追記だけ
- 違い1：範囲
    - [[KarpathyのLLM Wiki勉強会]]の Coding Agent 史でいうと
        - 第5段階：手続き的知識（how）を Markdown の索引と[[Agentic Retrieval]]で引く。代表は[[Claude: Agent Skills]]
        - 第6段階：同じ仕組みを what・why に水平に広げたもの。これが LLM Wiki
    - pstack は第5段階を突き詰めた形
    - 分野の知識をためる層が無いので、/how /why /recall は呼ばれるたびにコードとコミット履歴と会話記録から組み立て直す
        - 手順は版を重ねて磨かれるのに、そのプロジェクトについて分かったことはどこにも残らない
- 違い2：何を残すかの基準が逆
    - pstack：読むと行動が変わる文だけ残す。迷ったら消す。今の版だけが正しく、古いルールは消す
    - LLM Wiki：知る価値があれば残す。上書きせず Updates に足す。履歴を残す
    - 逆を向くのはためるものが違うから
        - 手順は実行のたびに全部が効く。役に立たない行は他の行を薄め、行動を誤らせる → 削るのが正しい
        - 知識はいつ役立つかが前もって分からない → 残すのが正しい
    - pstack の基準で wiki を剪定すると知識が痩せる。wiki の基準で手順をためると、手順は膨らんで効かなくなる
- ここから分かれるもの
    - 索引の1行：pstack は「いつ使うか」、LLM Wiki は「何が書いてあるか」
    - 読んだ証拠：pstack は求める、LLM Wiki は出典の明記だけ
    - 検証の相手：pstack は実物（コードを動かす）、LLM Wiki は原典（raw と突き合わせる）
- LLM Wiki が借りられるもの
    - 索引に「いつ引くか」を書く。ただし索引は古くなりやすいので、本文の description と1行を一致させる仕組みも一緒に
    - 読んでから名前を出す決まり。読み込みが記録に残るようになる
    - サブエージェントへの規範を worker.md 式に1か所にまとめる
- 逆に、pstack に無い第6段階の層（what・why をためる場所）を LLM Wiki が担える
- 最初は「pstack は how、LLM Wiki は what」と対比したが、LLM Wiki は how も含むので粗かった。範囲の違いは第5段階と第6段階、主題は採否基準の違い
- 詳しくは llm-wiki の analyses「pstackとLLM Wikiは同じ仕組みを逆の採否基準で育てる」