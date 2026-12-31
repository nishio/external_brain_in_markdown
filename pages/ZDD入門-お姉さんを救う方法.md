---
title: "ZDD入門-お姉さんを救う方法"
---

2012-10-10 の発表。[SlideShare](https://www.slideshare.net/nishio/zdd)（22 枚）
from [[過去の発表資料まとめ]]

<img src='https://scrapbox.io/api/pages/nishio/grasp/icon' alt='grasp.icon' height="19.5"/>2026-12-30、この発表の手書きの下書きが、TAOCP 日本語版の 7.1.4「二分決定図」に挟んであるのが見つかった
- Ben Lynn の ZDD の解説（[ZDDs defined](https://crypto.stanford.edu/pbc/notes/zdd/zdd.html)、[Implementation](https://crypto.stanford.edu/pbc/notes/zdd/implementation.html)）の印刷の裏に、16 コマで書いてあった
- コマの順と数字はスライドと合う
    - 3×3 は 2^12 通りで 512byte、5×5 は 128GB、6×6 は 128EB
    - 解だけ持つと 6×6 は 9MB、8×8 は 789G 通りで 11TB
    - ZDD なら 8×8 が 33580 頂点、168KB（TAOCP 7.1 p.121）
- スライドに入らなかったコマ
    - 「ある局面が OK 局面かどうか判定するのに 9MB なめる?」（×で消してある）
    - 「で ほんとに有効?」「最悪ケースはひどい」「圧縮がうまくきく」
- 本の付箋
    - p.87 アルゴリズム R、p.121 単純経路を表す ZDD、p.129 演習問題 53・57、p.232「フロンティア法」（解答 225）
- スライドは「to be continued...」で終わる。付箋の「フロンティア法」と、下書きの 3 面目の `mates` の図は、続きの準備に見える