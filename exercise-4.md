# 練習問題4: design primers for PCR

## Tool
* [Primer3Plus](https://www.primer3plus.com/index.html)

## 4-1. 新型コロナウイルス（COVID-19）のPCR検査に向けて
新型コロナウイルス感染症の流行により、「PCR検査」という言葉が広く知られるようになりました。  
PCRは「ポリメラーゼ連鎖反応(Polymerase Chain Reaction)」の略称で、DNA配列を複製・増幅させる技術です。  
この技術により、目的の微生物のDNAが存在するかを検出できます。  
DNA配列を増幅するには、対象の配列の両端に結合するDNA配列（プライマー）が必要です。  
Primer3Plusを用いて、新型コロナウイルスのDNA配列を検出するプライマーを設計してみましょう。  

新型コロナウイルスWuhan-Hu-1株のエンベロープタンパク質（Eタンパク質）の遺伝子
```
ATGTACTCATTCGTTTCGGAAGAGACAGGTACGTTAATAGTTAATAGCGTACTTCTTTTTCTTGCTTTCG
TGGTATTCTTGCTAGTTACACTAGCCATCCTTACTGCGCTTCGATTGTGTGCGTACTGCTGCAATATTGT
TAACGTGAGTCTTGTAAAACCTTCTTTTTACGTTTACTCTCGTGTTAAAAATCTGAATTCTTCTAGAGTT
CCTGATCTTCTGGTCTAA
```

Source: https://www.ncbi.nlm.nih.gov/gene/43740570

Questions:
1. 何種類の組み合わせが提案されましたか。
2. "Pair1"のプライマーが適切か評価しましょう。今回は以下の基準のうち、増幅サイズ、プライマーの長さ、GC含量、Tm、3'末端配列の項目に着目してください。

| 項目 | 説明 |
| --- | --- |
| 増幅サイズ　| 80～150 bpが最適 (300 bpまでは増幅可能)　|
| プライマーの長さ | 17～25 mer |
| GC含量 | 40～60％（望ましくは、45～55％） |
| Tm | Forward primerとReverse primerのTm値が大きく異ならないこと<br>Tm値の計算は、専用のソフトウェアで行う<br>OLIGO＊1 : 63～68℃<br>Primer3 : 60～65℃ |
| 配列 | 全体的に塩基の偏りがない配列にする<br>部分的にGCリッチあるいはATリッチな配列は避ける（特に3’末端）<br>T／Cの連続（polypyrimidine）は避ける<br>A／Gの連続（polypurine）は避ける |
| 3'末端配列 | 3'末端がGCリッチあるいはATリッチな配列は避ける<br>3'末端塩基は、GまたはCが望ましい<br>3'末端塩基がTであるプライマーは避けたほうがよい |
| 相補性 | プライマー内部およびプライマー間での3 base以上の相補的配列を避ける<br>プライマー3'末端が2 base以上相補する配列を避ける |
| 特異性 | BLAST検索でプライマーの特異性を確認する |

Source: https://catalog.takara-bio.co.jp/product/basic_info.php?unitid=U100004425 タカラバイオ　プライマー設計について