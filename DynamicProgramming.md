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
# 切り出し・詰め込み問題
## ナップサック問題
- [典型的な DP (動的計画法) のパターンを整理 Part 1 ～ ナップサック DP 編 ～](https://qiita.com/drken/items/a5e6fe22863b7992efdb)
- [ナップサック問題をHaskellで解く](https://tyfkda.github.io/blog/2016/07/15/knapsack.html)
- [ナップザック問題をHaskellで解いてみる](http://yukoba.hatenablog.jp/entry/20080202/p1)
- [ナップサック問題をHaskellとScalaで](http://yukoba.hatenablog.jp/entry/20080202/p1)
## ピンパッキング問題
# スケジューリング問題
## 勤務スケジューリング問題
## ジョブショップ問題
# 経路問題
## 巡回セールスマン問題
## 運搬経路問題

- [2.2 組み立てスケジューリング](http://www.cs.gunma-u.ac.jp/~nakano/Al/note2.html)
# グラフ・ネットワーク問題
## 最短経路問題

