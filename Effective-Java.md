# Effective Java　まとめ

## 第２章　オブジェクトの生成と消滅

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
