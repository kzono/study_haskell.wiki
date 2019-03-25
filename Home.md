# ことのおこり
C++やJavaに関数型言語から役に立ちそうなものが取り入れられてきている。
 * 型推論
 * ラムダ式
 * maybe(Haskell), either(scala), optional(C++)といったエラー処理機構
 * collection に対する高階関数：map, reduce, fold, filter

関数型言語とは何か？どんな特徴があるのか、複数の関数型言語を学んで共通項を探してみたい。また、それぞれの言語の特徴を知りたい。
学ぶ言語は
 * Haskell
 * Scala
 * elixir
 * Rust
 * typescript
## 並行処理
「関数型言語はデータが immutable なので、マルチスレッドでデータ競合が起きない」は正しいのか？
C/C++でマルチスレッドを正しく・効率よく動かすのはとても難しいこととされている。データ競合を避けるための排他処理などを適切に使うのが難しい。関数型言語を使うと、簡単に安全で効率的な並行処理プログラムを書くことができるのか？

# Haskell の立ち位置
関数型言語の中でも「純粋」なのが Haskell らしい。「変数は全て imutable」を貫いているところが「純粋」たる所以らしい。
scala は val と var で immutable/mutable を使い分ける。Rust はデフォルトが  immutable で、mut とつけると mutable になる。

## Haskell の特徴
 * 遅延評価
 * 関数の部分適応
 * 関数のカリー化

