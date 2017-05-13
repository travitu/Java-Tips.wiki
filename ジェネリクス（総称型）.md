# ジェネリクスとは
クラスやメソッドを定義する際に具体的な型の代わりとして`T`や`E`などを書いておき、使用する時に具体的な型を指定する方法です。`Java 1.5`からコレクションの各クラスは、メソッドの引数や戻り値の型が`ジェネリクス`になった。そのため、コレクションと一緒に使われることが多いが、`ジェネリクス`を使ってクラスやメソッドを実装することもできる。

## 型パラメータの命名規則
`T`や`E`は**型パラメータ**と呼び、大文字１文字で以下のような名前にすることが多い。これは、慣例的に他のクラスや変数名などと区別するためで、実際にはどのような文字でもよい。状況に応じて適切な名前にした方がよいだろう。  
**一般的によく利用される型パラメータの名前**
* E - Element (used extensively by the Java Collections Framework)
* K - Key
* N - Number
* T - Type
* V - Value
* S,U,V etc. - 2nd, 3rd, 4th types

## 特徴
ジェネリクスが使えるのは参照型のみで、`int`や`double`などのプリミティブ型には使えないため、`int`や`double`が必要場合は`Integer`や`Double`などのラッパークラスを使う必要がる。

## ジェネリクスを使ったクラスの実装例
```Java
class Sample<T> {
    T object;

    public Sample(T object) {
        this.object = object;
    }

    T getObject() {
        return object;
    }
}
```
```Java
class Car {
    public void show() {
        System.out.println("Carクラス");
    }
}
```
```Java
public class Example {
    public static void main(String[] args) {
        Car car1 = new Car();
        Sample<Car> sample = new Sample<Car>(car1);
        Car car2 = sample.getObject();
        car2.show();
    }
}
```
#### 解説
この例では、Sampleクラス名に`<T>`を付けることで、具体的な型を指定する代わりに`T`を書くことができる。このSampleクラスを使う時は、`クラス名<実際の型>`という書き方にする必要がある。

## 複数のジェネリクスを使う
```Java
class Sample<T,X> {
    T object;
    X[] array;

    public Sample(T object, X[] array) {
        this.object = object;
        this.array = array;
    }
}
```
```Java
class Car {
    public void show() {
        System.out.println("Carクラス");
    }
}
```
```Java
public class Example {
    public static void main(String[] args) {
        Integer[] array = {1, 2, 3, 4, 5};
        Car car = new Car();
        Sample<Car, Integer> sample = new Sample<Car, Integer>(car, array);
    }
}
```
#### 解説
この例では、`T`と`X`の2つのジェネリクスを使ってSampleクラスを作成している。Smapleクラスを使用する時、`T`と`X`には任意の参照型を指定できるので、Exampleクラス内でSampleクラスを`T`をCar型、`X`をInteger型として使用している。

## 使用できる型の範囲を指定する
`extends`を使ってジェネリクスとして使用できる型を制限できる。
```Java
class Sample<T extends RedCar> {  // Carかそのサブクラス以下を指定
    void show(T t) {
        System.out.println(t.getName());
    }
}
```
```Java
class Car {
    public String getName() {
        return "Carクラス";
    }
}
class RedCar extends Car {
    public String getName() {
        return "RedCarクラス";
    }
}
class FireEngine extends RedCar {
    public String getName() {
        return "FireEngineクラス";
    }
}

public class UserExample {
    public static void main(String[] args) {
        FireEngine fireEngine = new FireEngine();
        Sample<FireEngine> f = new Sample<FireEngine>(); // FireEngine型として使う
        f.show(fireEngine);
    }
}
```
#### 解説
ジェネリクス宣言に「extends<型>」を付けると対象となる型を指定した型かそのサブクラスに制限できる。例では、RedCar型かそのサブクラス以下を指定することになり、Car型を指定してオブジェクトを作成することはできない。
```Java
Sample<Car> car = new Sample<Car>();  // コンパイルエラー
```

## ジェネリクスのメソッド
クラス全体ではなく、メソッド単体でジェネリクスを使うこもできる。
```Java
class Sample {
    public <T> void show(T object) {
        System.out.println(object.toString());
    }
}
public class UserExample {
    public static void main(String[] args) {
        Sample s = new Sample();
        s.show(123);  // 123はInteger型に変換したものが渡される
        s.show("abc"); // String型
        s.show(new Double(1.23)); // Double型
    }
}
```
#### 解説
メソッドでジェネリクスを使う場合は、ジェネリクスの宣言を戻り値型の直前に書かなければならない。この例では、voidの前に書いた`<T>`が、このメソッドでジェネリクスを使うという宣言となる。また、`<String>`などの指定が不要なのは、自動ボックス化によって引数の型に変換したものが渡されている。

## 参考
* https://docs.oracle.com/javase/tutorial/java/generics/types.html
* http://so-zou.jp/software/tech/programming/java/generic/
