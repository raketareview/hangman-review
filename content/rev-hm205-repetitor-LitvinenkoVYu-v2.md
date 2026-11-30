https://github.com/LitvinenkoVYu/Hangman  
[Вячеслав Юрьевич Репетитор]

Программа после первого рефакторинга. Стало значительно лучше.  
Предыдущее ревью [ТУТ](https://github.com/raketareview/hangman-review/blob/master/content/rev-hm201-repetitor-LitvinenkoVYu.md).

## НЕДОСТАТКИ РЕАЛИЗАЦИИ

1. Непонятный большой пустой вертикальный зазор
```
Количество ошибок: 1/6







  =================
```
Если нужно юзеру показать пустую виселица, то нарисуй пустую виселицу.

2. Почему человек летает?
```
Количество ошибок: 3/6
    +----------+
    |
    |               O
    |              /|\
    |              / \
    |
    |
  =================
```

## ХОРОШО

+ 👍 Игра запускается
+ 👍 Можно ввести только одиночную букву русского алфавита
+ 👍 Есть список введенных букв

## ЗАМЕЧАНИЯ

**1. Нейминг**

- Скорее это рендерер хангмана, а не его картинка
```java
public class HangmanPicture {
  //...

  public static void print(int errors) {
    //распечатывает картинку хангмана
  }
}

//ЛУЧШЕ:
public class HangmanRenderer {
  //...

  public static void render(int errors) {
    //распечатывает картинку хангмана
  }
}
```

- Избыточное уточнение
```java
public class FileLoader {
  public static List<String> loadWordsFromFile(String filePath) {
    //читает слова из файла
  }
}

//ПРАВИЛЬНО:
public class FileLoader {
  public static List<String> load(String filePath) {
    //читает слова из файла
  }
}
```
Мы и так понимаем, что в рамках "Файлового загрузчика" метод "загрузить" прочитает текстовый файл.  
Здесь не нужно уточнять, что чтение слов произойдёт из файла - это и так очевидно из названия класса, в котором находится метод. 

+ 👍 В целом нейминг ок.

*Oracle Java code conventions, part."Naming conventions"*  
*Мартин, "Чистый код", гл.2*  
*Ютуб, Немчинский "Как называть переменные, методы и классы?"*

**2. class HangmanPicture**

- Нарушение конвенции кода. Методы, в том числе конструкторы, должны стоять ниже полей.

- Избыточно.

Если классу достаточно конструктора по умолчанию, не нужно объявлять его явно.  
Java создаёт его автоматически, если в классе не определён ни один конструктор
```java
public class HangmanPicture {
  public HangmanPicture() { <-- Конструктор по умолчанию указан явно
  }

  public static final String[] PICTURES = {...}
  //...
}

//ПРАВИЛЬНО:
public class HangmanPicture {
  //нет явно объявленного конструктора- используется конструктор по умолчанию 

  public static final String[] PICTURES = {...}
  //...
}
```

- Если же имелось ввиду сделать закрытый конструктор, чтобы нельзя было создать экземпляр этого утилитного класса, то конструктор должен быть `private`, а сам класс - `final`:
```java
public class HangmanPicture {
  //...

  public HangmanPicture() {
  }

  public static void print(int errors) {
    System.out.println(PICTURES[errors]);
  }
}

//ПРАВИЛЬНО:
public final class HangmanPicture {
  //...

  private HangmanPicture() {
  }

  public static void print(int errors) {
    System.out.println(PICTURES[errors]);
  }
}
```

+ 👍 В целом класс ок.

**3. class FileLoader**

- Соблюдай требования утилитных классов. 

Это утилитный класс, он содержит только статические методы.  
Утилитные классы, как и классы констант, должны быть `final` и иметь приватный конструктор.  
Не должно быть возможности унаследоваться от утилиты или сделать ее экземпляр.

*Блох, "Java. Эффективное программирование", изд.3, гл.2.4*

- Избыточно
```java
List<String> words = new ArrayList<>();
try {
  //...
} catch (FileNotFoundException e) {
  return words;
}

return words;

//ПРАВИЛЬНО:
List<String> words = new ArrayList<>();
try {
  //...
} catch (FileNotFoundException ignored) {
}

return words;
```

+ 👍 В целом класс ок.

**4. class Main**

- Операция на более низком уровне абстракции, чем абстракция метода, в котором эта операция находится
```java
private static void startGame(Scanner sc) {
  //много кода
  secretWord = getRandomWord(words);
  mask = new char[secretWord.length()];
  for (int i = 0; i < mask.length; i++) {
    mask[i] = HIDDEN_LETTER;
  }

  //ещё много кода
}

//ПРАВИЛЬНО:
private static void startGame(Scanner sc) {
  //...  
  secretWord = getRandomWord(words);
  mask = createMask(secretWord);
  //...
}
```
*"ЧК", гл.3, "Чтение кода сверху вниз", "Один уровень абстракции"*

- Глобальные переменные.

Значение поля сканера на протяжении игры не меняется - он должен быть константой.

Маска, слово и используемые буквы - это всё состояния игрового раунда.  
Если слово и маска это глобальные переменные, то не вижу причин не сделать используемые буквы тоже глобальной переменной.  

И поле `mask` и поле `usedLetters` нужны на протяжении игрового раунда.  
А не только на протяжении игрового хода, как буква (letter):
```java
public final class Main {
  private static char[] mask;
  private static String secretWord;
  //...

  private static boolean isValidLetter(char letter, List<Character> usedLetters) {...}

  private static int playRound(int errors, List<Character> usedLetters, Scanner sc) {...}

  private static void printGameState(int errors, List<Character> usedLetters) {...}
}

//ЛУЧШЕ:
public final class Main {
  private static final Scanner SCANNER = new Scanner(...);
  //Другие константы

  private static char[] mask;
  private static String secretWord;
  private static List<Character> usedLetters;
  //Другие поля

  private static boolean isValidLetter(char letter) {...}

  private static int playRound(int errors) {...}

  private static void printGameState(int errors) {...}
}
```

Возможно, у тебя была какая-то своя мотивация сделать маску глобальной переменной, а использованные буквы - полем метода. 
Но я между ними не вижу принципиальной разницы. 

**Почему бы тогда и буквы (letter) не сделать полями класса и вообще все поля не сделать полями класса, а в методах брать их из окружения?**

Здесь нужно соблюдать баланс.  
Когда методы берут все поля из окружения, а не получают во входящие, это *может* иметь свои недостатки.

Например, метод определения буквы принимает букву для проверки именно во входящие аргументы - и это правильно:
```java
boolean isRusLetter(char letter)
```
Потому что из такой сигнатуры очевидно, как пользоваться этим методом и не возникает вопроса, какую именно букву он проверяет.  
Понятно какую - ту, что приходит во входящие аргументы.  

К тому же, такой метод универсален. Он не привязан к конкретному классу и может быть переиспользован в других проектах, где тоже нужно проверять букву на принадлежность к русскому алфавиту.

Если во всех методах отказываться от входящих аргументов и брать поля только из окружения, это сильно ухудшит читаемость алгоритма работы всей программы.  
Поэтому важно чувствовать меру.

- Без необходимости не создавай строки через new.  

Не уверен даже, что необходимость создавать строки через `new` вообще когда-то бывает. 
Для преобразования массива символов в строку используй `String.valueOf()`
```java
System.out.println("Слово: " + new String(mask));

//ПРАВИЛЬНО:
System.out.println("Слово: " + String.valueOf(mask));
```

- Непонятные намерения.

Зачем этот метод принимает во входящие `errors`, если выход из метода произойдет только тогда, когда игра закончится проигрышем или выигрышем?
```java
private static int playRound(int errors, ...) {
  while (!isGameOver(errors)) {
    // будет в цикле играть, пока не проиграет или не выиграет
  }
  return errors;
}
```
Идея в том, что можно стартонуть раунд с разного количества ошибок?  
Если да, то эта возможность в алгоритме сейчас не используется - раунд всегда начинается нуля:
```java
private static void startGame(Scanner sc) {
  //...
  int errors = 0;
  errors = playRound(errors, usedLetters, sc);
  if (isGameWon()) {...}
  //...
}
```

В данном случае я бы придерживался принципа KISS:
```java
private static int playRound(...) {
  int errors = 0;
  while (!isGameOver(errors)) {
    // будет в цикле играть, пока не проиграет или не выиграет
  }
  return errors;
}
```

- Совмещение команд и запросов.

Метод выполняет команду - изменяет состояние входящих объектов.  
И отвечает на запрос - возвращает результат выполнения операции
```java
int playRound(int errors, List<Character> usedLetters, Scanner sc)
```

Здесь плохо не совмещение команд и запросов как таковое. Здесь непонятно, почему результатом работы метода является количество ошибок.

Бывают случаи, когда совмещение команд и запросов оправдано - когда это упрощает код и делает его более понятным.  
Можно было бы понять мотивацию такого совмещения:
```java
RoundResult playRound(...) {...}

private enum RoundResult {
  WON, LOST; 
}
```

Но конкретно в этой реализации это тоже вызвало бы вопросы:  
Почему в одном случае выигрыш проверяется через метод `isGameWon()`, а в другом случае - через сравнение результата со значением `RoundResult.WON`.  

Поэтому я бы просто сделал счётчик ошибок глобальной переменной и не парился.  
И сбрасывал этот счетчик при инициализации данных в начале раунда вместе с инициализацией слова и маски.  
Примерно так:
```java
private static int errorCount; 
private static char[] mask;
private static String secretWord;
//...

private static void startGame() {
  //...
  initializeRound(...);
  playRound();

  if(isGameWon()) {
    //выиграли
  } else {
    //проиграли
  }
}

private static void playRound(...) {...}

private static void initializeRound(...) {
  secretWord = ....
  mask = createMask(secretWord);
  usedLetters = new ArrayList<>(); 
  errorCount = 0;
}
```

## ВЫВОД

+ 👍 В целом ок.

Рефакторинг пошёл на пользу: замечаний осталось мало и они не принципиальные.  

Главное то, что после рефакторинга большинство методов соответствуют базовым требованиям:
🔹 Маленький размер  
🔹 Выполняют одну операцию на одном уровне абстракции  
🔹 Не содержат больше трех уровней вложенности  
🔹 Не имеют побочных эффектов

Алгоритмы этих методов тоже написаны норм.

Можно переходить к ООП и второму проекту.

n.205(390)  
#ревью #виселица 