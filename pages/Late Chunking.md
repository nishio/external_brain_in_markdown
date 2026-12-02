---
title: "Late Chunking"
---

[2409.04701 Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models](https://arxiv.org/abs/2409.04701)

文章を細かく刻んでから埋め込むと、前後の文脈が失われる。逆に、長い文章全体を一つのベクトルにまとめると、細部が平均化されてしまう。
Late Chunkingでは長い単位で各トークンのembeddingを作ってから短い単位で平均して短い単位のembeddingをつくる。
これで指示語などが指し示す先の単語の意味のembeddingに近くなることが期待できる。

つまり、文脈を読む単位は大きく、検索する単位は小さくできる。

Q: 平均でいいんだっけ
A:
- paraphrase-multilingual-mpnet-base-v2、多言語E5、はもともと平均
- OpenAI text-embedding-3-smallはトークン単位embeddingをどうpoolingしているのか非開示
- BGE-M3は、文の先頭に置いた特別なトークン `[CLS]` のベクトル
- Qwen3-Embeddingは、それまでの文脈を読み込んだ最後のトークンのベクトル

[[チャンク]]
