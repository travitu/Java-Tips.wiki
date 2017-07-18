# Effective Java　まとめ

## 第２章　オブジェクトの生成と消滅

### 項目３ privateのコンストラクタかenum型でシングルトン特性を強制する

#### シングルトンを実装するための3つ方法

1. public final のフィールドでインスタンスを管理する
```Java
public class MySingleTon {
    public static final MySingleTon INSTANCE = new MySingleTon();
    private MySingleTon() {
        ...
    }
    public void someThine() {
        ...
    }
}
```
finalなフィールドは常に同じオブジェクト参照を保持する。
注意点として、`AccessibleObject.setAccessible`メソッドでリフレクションによってprivateのコンストラクタを呼び出すことができる。
これを防ぐには、２つ目のインスタンスが生成されようとしたときに、コンストラクタを修正して例外をスローさせる。

2. static ファクトリーメソッドでインスタンスを提供する
```Java
public class MySingleTon {
    private static final MySingleTon INSTANCE = new MySingleTon();
    private MySingleTon() {
        ...
    }
    public static MySingleTon getInstance() {
        return INSTANCE;
    }
    public void someThing() {
        ...
    }
}
```
3. 単一要素のenum型を利用する
```Java
public enum MySingleTon {
    INSTANCE;
    public void someThing() {
        ...
    }
}
```
機能的には`public final`のフィールドの方法と同じだが、enum型の方法が現在では最善な方法である。
何もしなくてもシリアライズの機構となっている、巧妙やシリアライズやリフレクションの攻撃も阻止できる。

#### 1と2のシングルトンのクラスをシリアライズ可能にする方法
* クラス宣言に`implements Serializable`を追加する
* すべてのインスタンスフィールドを`transient`にする
* 下記の`readResolve`メソッドを提供する
```Java
private Object readResolve() throws ObjectStreamException {
    return INSTANCE;
}
```



### 項目４　privateのコンストラクタでインスタンス化不可能を強制する
クラスが1つの明示的なprivateのコンストラクタを含むことにより、インスタンス化できないようにできる。
```Java
public class MyUtilityClass {
    // privateのコンストラクタでインスタンス化を防ぐ
    private MyUtilityClass() {
        throw new AssertionError();
    }
    ...
}
```
この方法でどのような状況でもクラスが決してインスタンス化されないことを保証している。また、このイデオムは、このクラスのサブクラスを作ることも防ぐ。
`AssertionError`は厳密には必要ではないが、コンストラクタがクラス内から誤って呼び出された場合のための保険のため提供している。

### 項目5　不必要なオブジェクトの生成を避ける
機能的に同じオブジェクトが必要な場合は、１つのオブジェクトを再利用する方法が適切。オブジェクトが不変であれば、常に再利用できる。
また、変更されないと分かっている可変オブジェクトでも再利用が有効である。

#### Stringの例
実行されるごとに新しいStringインスタンスを生成する例。引数の`"sample"`は、それ自身がStringインスタンスである。  
改善前
```Java
String str = new String("sample");
```
改善後
```Java
String str = "sample";
```
この方法は、同じJVMで動作して、同じ文字列リテラルを持っている他のコードがそのオブジェクトを再利用することが保証されている。

#### Booleanの例
ほとんどの場合で、コンストラクタ`Booelan(String)`より、staticファクトリーメソッドである`Boolean.valuof(String)`を利用した方が不必要なオブジェクトを生成しないので良い。

#### 自動ボクシングの例
変数hogeがプリミティブ型のlong型ではなくLongクラスで宣言されているため、hogeにiを加算するたびに、long型からLongクラスへの自動ボクシングによってインスタンスが生成されるため、処理速度が遅くなる。
```Java
public static void main(String[] args) {
    Long hoge = 0L;
    for (long i = 0; i <= Integer.MAX_VALUE; i++) {
        hoge += i;
    }
}
```

### 項目６　廃れたオブジェクト参照を取り除く
CやC++などは手動でメモリ管理を行う言語である。Javaのようにガベージコレクションを持つ言語では、使い終えたオブジェクトは自動的に回収されるため、メモリ管理については考える必要がない印象があるかもしれないが、それは間違いである。
ガベージコレクトされる言語でのメモリリークは`unintentional object retentions(意図しないオブジェクト保持)`と呼ばれ、オブジェクトの参照が意図することなく保持されると、そのオブジェクトはガベージコレクタに回収されず、そのオブジェクトが参照しているオブジェクトも回収されないことになってしまう。このような問題への解決策は、参照が一旦廃れたら`null`を設定することだ。また、そうすることで`null`を設定した参照が間違って使われた場合にも、`NullPointerException`でエラーとなるため、プログラミングのエラーを早く発見できる可能性がある。ただし、不必要にオブジェクトの参照に`null`を設定する必要はなく、むしろ`null`を設定することは例外であるべきだ。
ガベージコレクタの活動が増大して、その分のメモリ量によってはメモリリークはパフォーマンスの低下を起こす場合があるが、ディスクのページングや`OutOfMemoryError`エラーを起こすしたりすることは稀である。

#### メモリリークのよくあるケース 1
クラスが独自のメモリ管理をしている場合は、要素が解放されたら、その要素に含まれたオブジェクト参照に`null`を設定すべき。

#### メモリリークのよくあるケース 2
オブジェクト参照をキャッシュする用途の場合は、値ではなくキーを弱参照で保持する`WeakHashMap`が有用である。

#### メモリリークのよくあるケース 3
クライアントがリスナーやコールバックの登録を解除しない場合。
`WeakHashMap`のキーとしてリスナーやコールバックを利用するオブジェクトの参照を保持する方法などがよい。

### 項目７　ファイナライザを避ける
#### finalize()メソッド
`java.lang.Object`のObjectクラスのメソッド

オブジェクトがどこからも参照されなくなり、GCによって破棄されるときに呼ばれるメソッド。
Objectクラスのサブクラスでオーバーライドして利用できる。
デフォルト（Objectクラス内）では何も実装されていない。
アプリケーションが終了する際にはGCは呼ばれないらしいので、`finalize()`は必ず呼ばれるとは限らない。

参考  
https://docs.oracle.com/javase/jp/1.5.0/api/java/lang/Object.html#finalize()
http://www.atmarkit.co.jp/ait/articles/0712/27/news081_3.html
http://www.ne.jp/asahi/hishidama/home/tech/java/object.html#finalize

#### ファイナライザを使わない方がよい理由や注意点
* 言語仕様として、即座に実行される保証もなく、実行されること自体も保証されていない。
* JVMによってファイナライザが実行される際の即時性は異なる。
* C++のデストラクタと同じに考えてはいけない。
* オープンされているファイルをクローズするような時間的制約がある処理をファイナライザで行うべきではない。
* 重要な永続性のある状態を更新する手段としてファイナライザに頼ってはいけない。

#### ファイナライザの代わりに何をすべきか
* 終了を保証するために、一般的には`try-finally`構文を利用する
##### 例
```Java
Hoge hoge = new Hoge();
try {
   // hogeで行うべき処理
} finally {
   hoge.terminate();  // 明示的終了メソッド
}
```
##### 明示的終了メソッドの例
* InputStream, OutputStream
* java.sql.Connectionのcloseメソッド
* java.util.Timerに対するcancelメソッド



