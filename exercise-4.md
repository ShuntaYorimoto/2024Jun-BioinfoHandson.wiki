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
>NC_045512.2:26245-26472 E [organism=Severe acute respiratory syndrome coronavirus 2] [GeneID=43740570] [chromosome=]
ATGTACTCATTCGTTTCGGAAGAGACAGGTACGTTAATAGTTAATAGCGTACTTCTTTTTCTTGCTTTCG
TGGTATTCTTGCTAGTTACACTAGCCATCCTTACTGCGCTTCGATTGTGTGCGTACTGCTGCAATATTGT
TAACGTGAGTCTTGTAAAACCTTCTTTTTACGTTTACTCTCGTGTTAAAAATCTGAATTCTTCTAGAGTT
CCTGATCTTCTGGTCTAA
```

Source: https://www.ncbi.nlm.nih.gov/gene/43740570

Questions:
1. 何種類の組み合わせが提案されましたか？
2. "Pair1"の増幅産物の長さ（Product Size）は何bp (base pair) ですか？