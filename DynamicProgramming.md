# ことのおこり
アルゴリズムの初歩はsort法各種だが、その次のステップとして動的計画法というものがあることを知った。ナップサック問題や最短経路問題、スケジュール作成問題など、実用性のあるアルゴリズムらしい。

Haskell にはリスト内包表記があり、離散的な多変数の組合せから評価関数を満たす組合せの集合を簡単に取り出せる。ピタゴラス数が良い例で、実にスッキリと書ける。

「宣言的プログラミング」というらしいが、実現手段ではなく問題(求めたい物、与えられた条件と制約)を記述するだけで答えが出る。
そのことから、Haskellならば動的計画法をスッキリと書けるのではないか、と考えた。

動的計画法は競技プログラミングで頻出するらしい。競技プログラミングではC++が実装言語に選び方ことが多いらしい。恐らく、Haskell と比べるとC++
の方がコード量は多くてその代わり高速且つ省メモリで動くということになると思われる。

できれば実際に同じ問題を複数の言語で実装し、比較してみたい。(Haskell,C++,Rust,Scara,typescript,Elixer,Python)

## 参考URL
- [動的計画法超入門！ Educational DP Contest の A ～ E 問題の解説と類題集](https://qiita.com/drken/items/a5e6fe22863b7992efdb)
- [AtCoder に登録したら次にやること ～ これだけ解けば十分闘える！過去問精選 10 問 ～](https://qiita.com/drken/items/a5e6fe22863b7992efdb)
- [組合せ最適化・整数計画問題(PDF)](http://sysplan.nams.kyushu-u.ac.jp/gen/edu/SystemsDesign/2015/kougi08/kougi08.pdf)
- [Programmer Competency Matrix](https://sijinjoseph.com/programmer-competency-matrix/)
- [Educational DP Contest / DP まとめコンテスト](https://atcoder.jp/contests/dp/) 26問！
- [アルゴリズムイントロダクション15章 動的計画法(SlideShare)](https://www.slideshare.net/nitoyon/ss-1086077)
- [長方形探索：　最大長方形の面積　Largest Rectangle](http://algorithms.blog55.fc2.com/blog-category-6.html)
- [アルゴリズム（2020年度）](https://yatani.jp/teaching/doku.php?id=2020algorithms:start)


# 切り出し・詰め込み問題
## ナップサック問題
- [典型的な DP (動的計画法) のパターンを整理 Part 1 ～ ナップサック DP 編 ～](https://qiita.com/drken/items/a5e6fe22863b7992efdb)
- [ナップサック問題をHaskellで解く](https://tyfkda.github.io/blog/2016/07/15/knapsack.html)
- [ナップザック問題をHaskellで解いてみる](https://qiita.com/ttatsf/items/40da0ca54f257926e733)
- [ナップサック問題をHaskellとScalaで](http://yukoba.hatenablog.jp/entry/20080202/p1)
- [プログラミングコンテストでの動的計画法(SlideShare)](https://www.slideshare.net/iwiwi/ss-3578511)
- [ナップサック問題を動的計画法(DP)で解く～最適解も導く～](https://qiita.com/hxbdy625/items/a6f9363d9e19d360827e)
- [【C#】ナップサック問題の最適値を満たす商品の番号を求める（動的計画法）](https://kanchi0914.hatenablog.com/entry/2019/10/21/185243)
- [01ナップサック問題を動的計画法で解く場合の考え方](http://pieceofnostalgy.blogspot.com/2013/12/01.html)
- [意外と解説がない！動的計画法で得た最適解を「復元」する一般的な方法](https://qiita.com/drken/items/0c7bab0384438f285f93)
- [アルゴリズムc 第7回 動的計画法 ナップザック問題](http://nw.tsuda.ac.jp/class/algoC/c7.html)
- [欲張り法 [2], 動的計画法](http://www.nct9.ne.jp/m_hiroi/light/pyalgo23.html)

### Haskell の文法
Haskell で配列を扱う
 - [Haskell における配列の使い方](http://wwwa.pikara.ne.jp/okojisan/haskell-sort/array.html)
```
Prelude> import Data.Array
Prelude Data.Array> let a = array (1,5)[(i,i^2) | i <-[1..5]]
Prelude Data.Array> print a
array (1,5) [(1,1),(2,4),(3,9),(4,16),(5,25)]
Prelude Data.Array> print $ a ! 3
9
```
STUArray
- [【Haskell】様々な配列その2（MArray編）](https://qiita.com/penguinshunya/items/70953f23a7917f4ca74e)
- [haskell - 多相型のSTUArray](https://ja.coder.work/so/haskell/874674)
- [Haskellでエラトステネスの篩(STUArray)](https://g940425.hatenadiary.org/entry/20110827/1314442246)
- [第20回　更新を高速化するためのSTモナド](https://xtech.nikkei.com/it/article/COLUMN/20080603/305833/)
- [wiki.haskell.org Arrays](https://wiki.haskell.org/Arrays)
- [STArray のサンプルコード](https://wandbox.org/permlink/LD7DLKn17bAKqH0x)
- [STUArray のサンプルコード](https://wandbox.org/permlink/NeUId3R4C15iN9Kd)
- [Haskellの多次元配列パッケージRepaを使ってみました（雑多なまとめ）](http://blog.livedoor.jp/rtabaladi_58/archives/65877827.html)
- [Numeric Haskell: A Repa Tutorial](https://wiki.haskell.org/Numeric_Haskell:_A_Repa_Tutorial)
## ビンパッキング問題
- [ビンパッキング問題 Wikipedia](https://ja.wikipedia.org/wiki/%E3%83%93%E3%83%B3%E3%83%91%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0%E5%95%8F%E9%A1%8C#:~:text=%E3%83%93%E3%83%B3%E3%83%91%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0%E5%95%8F%E9%A1%8C%EF%BC%88%E3%83%93%E3%83%B3%E3%83%91%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0,%E3%82%92%E8%A6%8B%E3%81%A4%E3%81%91%E3%82%8B%E3%82%82%E3%81%AE%E3%81%A7%E3%81%82%E3%82%8B%E3%80%82)
- [ビンパッキング問題の解き方](https://qiita.com/SaitoTsutomu/items/3a970e071768bbe96005)
- [【Python】ビンパッキング問題](http://inarizuuuushi.hatenablog.com/entry/2017/11/12/083421)
- [PuLP による数理最適化超入門](http://www.nct9.ne.jp/m_hiroi/light/pulp02.html)
- [HaskellでArrayを使用したインプレースなバブルソート](https://yuru.blog/haskell-bubble-sort/)

# スケジューリング問題
## 勤務スケジューリング問題
実用性・必要性が高いがゆえに、ライブラリや専用ソフトウェア（solver)が存在する。製品もあるらしい。

python にはこの問題専用のライブラリがあるらしい。(from ortoolpy import shift_scheduling)
- [組合せ最適化を使おう](https://qiita.com/SaitoTsutomu/items/e79ad9ca61a82d5482fa)
- [組合せ最適化 - 典型問題 - 勤務スケジューリング問題](https://qiita.com/SaitoTsutomu/items/e79ad9ca61a82d5482fa)
- [スケジューリング問題](http://research.nii.ac.jp/~uno/schedule.htm)
- [シフトスケジューリング問題 (入門)](https://tech.unifa-e.com/entry/2019/06/21/064243)
- [勤務表を解くアルゴリズム](https://www.nurse-scheduling-software.com/tutorial/newpage4.htm)
- [Google OR-Tools](https://developers.google.com/optimization)

## ジョブショップ問題
- [組合せ最適化 - 典型問題 - ジョブショップ問題](https://qiita.com/SaitoTsutomu/items/d088959bf884d40b2053)
- [スケジューリング問題](http://autonomous.jp/%E3%82%B9%E3%82%B1%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AA%E3%83%B3%E3%82%B0%E5%95%8F%E9%A1%8C/)
- [Google Optimization Toolsで組み合わせ最適化](http://chachay.hatenablog.com/entry/2017/08/05/170756)
- [PuLP による数理最適化超入門](http://www.nct9.ne.jp/m_hiroi/light/pulp07.html)
- []()
- [2.2 組み立てスケジューリング](http://www.cs.gunma-u.ac.jp/~nakano/Al/note2.html)
- []()

# 経路問題
## 巡回セールスマン問題
- [巡回セールスマン問題 Wikipedia](https://ja.wikipedia.org/wiki/%E5%B7%A1%E5%9B%9E%E3%82%BB%E3%83%BC%E3%83%AB%E3%82%B9%E3%83%9E%E3%83%B3%E5%95%8F%E9%A1%8C)
- [巡回セールスマン問題から始まる数理最適化](https://qiita.com/panchovie/items/6509fb54e3d53f4766aa)
- [巡回セールスマン問題をいろんな近似解法で解く（1）](https://qiita.com/take314/items/dc2e6cf6d97889923c8b)
- [巡回セールスマン問題を遺伝的アルゴリズムを使ってHaskellで解く！](https://qiita.com/v97ug/items/d6dd50a2b6b84a9e4d41)
- [簡単そうで難しい組合せ最適化(PDF)](https://www-or.amp.i.kyoto-u.ac.jp/files/open-campus-04.pdf)
-[]()

## 運搬経路問題
- [運搬経路問題（配送最適化問題，Vehicle Routing Problem) をPuLPで解く](https://qiita.com/r_nsd/items/19dcb30f5478384f90d3)
- [運搬経路問題(VRP)を解く　混合整数計画編](https://qiita.com/shinji071/items/2f593d2610cdaf2ca5e6)
- [組合せ最適化 - 典型問題 - 運搬経路(配送最適化)問題](https://qiita.com/SaitoTsutomu/items/1126e1493ff601a858c9)


# グラフ・ネットワーク問題
## 最短経路問題
- [最短経路問題 Wikipedia](https://ja.wikipedia.org/wiki/%E6%9C%80%E7%9F%AD%E7%B5%8C%E8%B7%AF%E5%95%8F%E9%A1%8C)
- [最短経路問題の解法まとめ](https://qiita.com/ta-ka/items/a023a11efe17ab097433)
- [ダイクストラ法（最短経路問題）](http://www.deqnotes.net/acmicpc/dijkstra/)
- [グラフを扱おう：最短路問題(slideshare)](https://www.slideshare.net/hcpc_hokudai/shortest-path-50585527)
- [Haskellで最短経路問題](https://gist.github.com/lvs7k/f12843f3b129dacb4ce0e6544420f185)
- [Haskellでダイクストラ法](https://tyfkda.github.io/blog/2013/02/22/dijkstra-haskell.html)
- [探索問題を Haskell で解く](https://qiita.com/ryohji/items/d8bdba1648978c308cdd)

