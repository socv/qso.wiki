# qso

実験的に作ってみようとしているクソゲンゴのメモ

[[BNF]]

## 言語仕様のおよその方向性、予定のメモ
### 変数、定数、関数、クラスなど全ては平等にファーストクラスオブジェクト

~~~
my f1 = {|x| x + 1 }
f2 = f1
P: f2(2)  # 3が表示される
~~~

### できるだけ静的型付けに

### RAIIあり

### 変数、関数などは必ず宣言が必要。

 * my, our : perl のそれと同等
 * function : 関数となるオブジェクトを作った挙句、オブジェクトに名前を教える。スコープはour
 * block : ブロックとなるオブジェクトを作った挙句、オブジェクトに名前を教える。スコープはour
 * class : クラスとなるオブジェクトを作った挙句、オブジェクトに名前を教える。スコープはour

~~~
my a = 1
my b = 2
my c = a + b
~~~

### 何であれ参照。プリミティブの特別扱いがない

~~~
my a = 1
my b = a   # 参照をコピーするだけなので、同じ実体
a += 10   # これでaもbも11になる

# 以下のコードだと新しく複製
my b = Int(a)  
my b = a.clone
my b = a + 0
~~~

### 演算子 "="

代入時の "`=`" は、C++でいうところの、ユーザー定義クラスに対する `operator=` と同じ。
左辺値のオブジェクトは差し変わらない。
宣言時に現れる "=" は代入ではない。

~~~
my a = 3
my b = a  # aとbは同じオブジェクトを参照。 "=" だけど代入ではない
b += 10  # aもbも13
a = 2  # aもbも2
~~~

これは文法変えるかもしれない


### `a + b` は、 C++でいうところの `a.operator+(b)` 。
 * `a+b`と`b+a` では意味が違う。
  * 1 + 0.5 は、 (1).op_add(0.5) と解釈され、0.5は整数に変換され(どう変換するか未定)、1+1 もしくは 1+0 になる
  * 0.5 + 1 は、 (0.5).op_add(1) と解釈され、1は浮動小数点数に変換され、 1.5 になる

### curly は、常にブロック(無名サブルーチンのようなもの)を作る

### 関数らしきものは2段階

 * `block { ... }` もしくは `{ ... }` 等で書かれるのはblock
 * `function { ... }` 等で書かれるのはfunction

return という名の例外を、function はキャッチし、block はキャッチしない。

### メソッド呼び出しは "."
`a.b` でメソッド名 "b" が呼ばれる。

~~~
a.b   # 普通の呼び方
a.("b")  # 同じこと
m = "b"; a.(m)  # 一旦変数に移してからでもいい
~~~

メソッド呼び出しの場合は、括弧が省略できる。

~~~
a.b
a.b()  # 同じ
~~~

### メソッド自身のオブジェクトを参照する

~~~
m = a.&b; a.(m)
~~~

### 関数呼び出しは括弧が必要

~~~
f1 = {|x| x + 1 }
f2 = f1  # 参照の共有。aliasが作られる
f2(2)    # 関数の呼び出し
~~~

コロンを付けた場合、それ以降の式1つ分が引数として取られる

~~~
f1(2)
f1: 2  # 上と同じ意味

print ("user_id=" ~ String(user_id))
print: "user_id=" ~ String(user_id)
~~~

### 文は ";" で終端。ただし文の終端らしき場所で改行した場合、";" があったものとみなす

~~~
a = 1;
b = 2;

a = 1  # セミコロンは省略できる
b = 2
~~~

### セミコロンと同様にカンマも省略できる

~~~
f1(a, b, c)

f1(
  a
  b
  c
)
~~~

### カンマの使えるところ
 * 仮引数
 * 実引数
 * 配列の要素

C/C++ 等で使われる、複数の式を並べる用途での使用はエラー。

ブロック自身やその実行は常に式として扱われるので、Cでいうところの

~~~
a && (b, c);
~~~

を書きたければ

~~~
a && {b; c}();
~~~

### 関数呼び出しの直後にブロックがあれば、何個でも引数として取り込まれる

~~~
unless(f) { ... }
unless(f, { ... }) # 同じこと
~~~


### 型制約

~~~
my a = "abc";  # 最初に代入されたときの型 (String) でaは制約される
a = 1;   # 型違いエラー
my a @String = f1();  # aの型がStringであると明示
my a @String = 1;  # エラー
~~~

### 空白

空白は大抵意味が無い。

~~~
# 全部同じ
a + 1;
a+ 1;
a +1;
a+1;
~~~

### 効果のない式の検知 (個々のクラスの問題)

~~~
1 + 1;  # 無意味に捨てられるためエラーになる
my a = 1 + 1;  # エラーにならない
~~~

### 関数定義の記法いくつか

~~~
function f1 (x @Float, y @Float) @Float /*返り値型*/ {
   x + y * 2:
} 
function f1(x, y) {
   x + y * 2:
}
function f1 { |x, y|
   x + y * 2:
}
my f1 = function { |x, y|
   x + y * 2:
}
~~~~



### 関数呼び出しいくつか

~~~
function make_a_tag(href, text, target="", class = "", style="") {
  ('<a href="%s"' % [href])
  ~ target.length.if { ' target="%s"' % target } { "" }
  ~ class.length.if { ' class="%s"' % class } { "" }
  ~ style.length.if { ' style="%s"' % style } { "" }
  ~ ('>%s</a>' % text)
}

P: make_a_tag("http://example.com/", "e")
P: make_a_tag("http://example.com/", "e", "_blank")
# 以下どれも同じ
P: make_a_tag("http://example.com/", "e", class => "large")
P: make_a_tag(text => "e", "http://example.com/", class => "large")
P: make_a_tag(text => "e", href => "http://example.com/", class => "large")

~~~

### 文法の単純化、できるだけライブラリーに責任転嫁

### コードは1バイトでも短い方がいいのかもしれない。でも括弧は減らせない

### if, whileの予約語なし?

~~~
(a < 10).if { P: "small" } { P: "large" }

P: "a is " ~ (a < 10).if("small", "large")
~~~

普通っぽいifの順序が良いならば

~~~
block IF(Cond,TrueBlock,FalseBlock={}) {
  Cond.if(TrueBlock, FalseBlock)
}
~~~

と定義することで

~~~
IF(a < 10) {
  P: "small"
} {
  P: "large"
}
~~~
と書けなくもない

未定

### クラス定義の文法等

未定。おそらくMooseに感化されたものに

### 配列型
~~~
my a = [1,2,3]
~~~
大抵の言語に似てるはず

### 連想配列

~~~
my a = %[a => 1, b => 2]
~~~

すなわち

~~~
my pair1 = a => 1
my pair2 = b => 2
my array = [pair1, pair2]
my assoc = %array
~~~

### Bool
Bool 型を基底として、True型とFalse型。それぞれsingletonで、インスタンスは常にtrueとfalse。

~~~
my f = true  # fはTrue型に制限される
f = false  # 型が違うのでエラー
~~~

~~~
my f @Bool = true  # fはBool型に制限される
f = false  # 再代入してもエラーにはならない
~~~

