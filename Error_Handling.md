# エラー処理の方法
プログラミング言語によってエラー処理機構は異なる。それぞれの長所・短所について明確にしたい。

- 単純な戻り値
- 例外処理機構(Exception の throw, try-catch)
- 代数的データ型（maybe/option/optional, either, パターンマッチ)

## 例外処理の問題点
[JavaScript関数型プログラミング](https://book.impress.co.jp/books/1115101137)より

関数型プログラミングと例外は相容れない。
- 関数の合成やチェーン化ができない
- 参照透過性が損なわれる（関数の計算結果が単一の予測可能な値にならない）
- 予期しないスタックの巻き戻しは、副作用が発生する原因となる
- 複数のエラー条件が発生して例外処理が入れ子になるような場合、扱いづらい

[Scala関数型デザイン＆プログラミング](https://book.impress.co.jp/books/1114101091)より


## 参考書
- [JavaScript関数型プログラミング](https://book.impress.co.jp/books/1115101137)
- [Scala関数型デザイン＆プログラミング](https://book.impress.co.jp/books/1114101091)