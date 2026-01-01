# Javaを関数型として使うための設計ルール（必須）

> 目的：
>
> * Javaを**壊れないコード**として使う
> * OOPではなく**状態・計算・副作用を分離**する
> * record / interface / final を軸に設計を固定する
> * setter による破壊的更新を避ける

---

## 設計ルール一覧（最重要）

| 目的     | 使うもの            | 意味                   | 参考URL                                                                                                                                                            |
| ------ | --------------- | -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 状態・事実  | `record`        | Stateはただの箱（事実の集合）    | [https://docs.oracle.com/en/java/javase/17/language/records.html](https://docs.oracle.com/en/java/javase/17/language/records.html)                               |
| Pure計算 | `interface`     | 状態を持たない計算単位          | [https://docs.oracle.com/javase/tutorial/java/javaOO/functional-interfaces.html](https://docs.oracle.com/javase/tutorial/java/javaOO/functional-interfaces.html) |
| 境界     | `interface`     | 副作用（IO/DB/時間）を隔離     | [https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html](https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html)               |
| 不変性    | `final`         | 再代入・継承を物理的に防ぐ        | [https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html](https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html)                         |
| 状態遷移   | `withX`         | setterを使わず次のStateを生成 | [https://www.baeldung.com/java-immutable-object](https://www.baeldung.com/java-immutable-object)                                                                 |
| 差分可視化  | `Transition<T>` | old / new を同時に保持     | [https://martinfowler.com/eaaDev/EventSourcing.html](https://martinfowler.com/eaaDev/EventSourcing.html)                                                         |

---

## 1. record：State（事実）を表す

```java
public record State(int count, List<Item> items) {}
```

* record は **不変データ構造**
* setter を持てない
* 状態はここに集約する

参考：

* [https://docs.oracle.com/en/java/javase/17/language/records.html](https://docs.oracle.com/en/java/javase/17/language/records.html)

---

## 2. interface：Pure計算を表す

```java
interface NextCountCalculator {
    int calculate(State state);
}
```

* 状態を持たない
* Pureな計算のみ
* 関数の代替として使う

参考：

* [https://docs.oracle.com/javase/tutorial/java/javaOO/functional-interfaces.html](https://docs.oracle.com/javase/tutorial/java/javaOO/functional-interfaces.html)

---

## 3. interface：副作用の境界を作る

```java
interface Clock {
    Instant now();
}

interface StateRepository {
    State load();
}
```

* IO / DB / 時間を Pure から切り離す
* 実装は infra に閉じ込める

参考：

* [https://www.baeldung.com/java-clean-architecture](https://www.baeldung.com/java-clean-architecture)

---

## 4. final：不変性を強制する

```java
final State state = ...;
```

* 再代入禁止
* 読み手の思考負荷を下げる
* 「変わらない」をコードで保証

参考：

* [https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html](https://docs.oracle.com/javase/tutorial/java/javaOO/classvars.html)

---

## 5. withX：状態遷移を生成する（setter禁止）

```java
public record State(int count) {
    public State withCount(int newCount) {
        return new State(newCount);
    }
}
```

* 状態を変更しない
* 次の State を生成する
* 世界が変わった瞬間が明示される

参考：

* [https://www.baeldung.com/java-immutable-object](https://www.baeldung.com/java-immutable-object)

---

## 6. Transition<T>：差分を可視化する

```java
public record Transition<T>(T oldValue, T newValue) {}
```

```java
Transition<State> tx = new Transition<>(state, next);
```

* 変更履歴が追える
* ログ / Undo / 監査に有効

参考（思想）：

* [https://martinfowler.com/eaaDev/EventSourcing.html](https://martinfowler.com/eaaDev/EventSourcing.html)

---

## 最重要ルール（覚えるのはこれだけ）

* State は **考えない箱**
* 計算は **外**（Pure）
* 副作用は **境界**
* setter は **使わない**
* 状態は **次を作る**

> 言語が守らないなら、
> 設計で守る。

---
