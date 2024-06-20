# 練習問題3: multiple sequence alignment

## Tool
* [muscle](https://www.ebi.ac.uk/jdispatcher/msa/muscle)

## 3-1. アブラムシのBCR遺伝子
一見似ていない遺伝子でも、配列を比較することで共通して保存されている領域が見つかることがあります。  
以下は、アブラムシのとある器官で高発現している遺伝子群です。  
MUSCLEを用いて、複数の配列を一度に比較してみましょう。

```
>Apis_BCR1 ACYPI32128-PA Glean peptide GLEAN_12128
MKLLHGFLIIMLTMHLSIQYAYGGPFLTKYLCDRVCHKLCGDEFVCSCIQYKSLKGLWFP
HCPTGKASVVLHNFLTSP
>Apis_BCR2 ACYPI38738-PA Glean peptide GLEAN_18738
MKLLYGFLIIMLTIHLSVQYFESPFETKYNCDTHCNKLCGKIDHCSCIQYHSMEGLWFPHCRTGSAAQML
HDFLSNP
>Apis_BCR4 AK343177
MRLLYGFLIIMLTIYLSVQDFDPTEFKGPFPTIEICSKYCAVVCNYTSPRCYCVEAAKERDQWFPYCYD
>Apis_BCR5 AK339855
MRLLYGFLIIMLTIHLSVQDIDPNTLRGPYPTKEICSKYCEYNVVCGASLPCICVQDARQLDHWFACCYD
GGPEMLM
```

Questions:
1. よく保存されている領域はどこでしょうか。
2. BCRの名前の由来は、"Bacteriocyte-specific Cystein-Rich protein"です。何個のシステイン残基が保存されていますか。

## 3-2. 遺伝情報を用いた系統関係の推定
塩基配列やアミノ酸配列を比較することで、生物や遺伝子の進化系統を推定できます。  
ミトコンドリアのCOI遺伝子のアミノ酸配列を用いて、ヒト、サル、ゴリラ、チンパンジー、オランウータン、マウスの系統関係を調べてみましょう。  
MUSCLEのResult画面にある"Phylogenetic Tree"を押すと、系統樹を見ることができます。

```

```

Questions:
1. ヒトと最も近縁な生物はどれですか。
2. ヒトと最も遠縁な生物はどれですか。