Komponent ma za zadanie przedstawienie danych podanych w postaci 'typ - wartość' w formie prostej tabeli.

W celu dodania lub zaktualizowania wartości należy skorzystać z metody `put` klasy `SimpleTable` przedstawionej poniżej.
```java
void put(String name, String value)
```

Klasa `SimpleTable` dziedziczy po klasie `GridPane` dostępnej w Java 8.

Warto dodać, że z metod tej klasy - jak każdej innej klasy JavaFX tego typu - można bezpiecznie korzystać jedynie w wątku aplikacji lub wywołując daną metodę wykorzystując `Platform.runLater(Runnable runnable)`.

![Class diagram](https://github.com/TK-Wensday-1115/Chart3SimpleText/blob/master/misc/diagram.png)