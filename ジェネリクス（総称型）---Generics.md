# ジェネリクスとは
クラスやメソッドを定義する際に具体的な型名の代わりとして`T`や`E`などを書いておき、使用する時に具体的な型名を指定する方法です。`Java 1.5`からコレクションの各クラスは、メソッドの引数や戻り値の型が`ジェネリクス`になった。そのため、コレクションと一緒に使われることが多いが、`ジェネリクス`を使ってクラスやメソッドを実装することもできる。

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

