https://github.com/gohji8/hangman-game  
[polonski]

Игра написана в процедурном стиле, состоит из нескольких классов.  
👍 Хорошая процедурная реализация.

## НЕДОСТАТКИ ИГРОВОГО ПРОЦЕССА

Не обнаружено.

## ХОРОШО

+ 👍 Игра запускается
+ 👍 Можно ввести только одиночную букву русского алфавита
+ 👍 Есть список введенных букв

## ЗАМЕЧАНИЯ

**1. Нейминг**

+ 👍 Норм.

*Oracle Java code conventions, part."Naming conventions"*  
*Мартин, "Чистый код", гл.2*  
*Ютуб, Немчинский "Как называть переменные, методы и классы?"*

**2. Форматирование**

- Если подставляемое значение находится в конце строки, используй обычную конкатенацию
```java
System.out.printf("количество ошибок: %d", errorCount);

//ПРАВИЛЬНО:
System.out.print("количество ошибок: " + errorCount);
```

**3. Нарушение DRY**

Магические буквы, числа, слова. Вводи константы.

- Совместная магия.

Если к одной и той же магической штуке обращаются два разных класса, то делай ее константой в одном из этих двух классов.  
Либо перенеси ее в третий класс и из первых двух классов обращайся к этим константам - эти данные должны быть синхронизированы между собой
```java
public class Mask {
  public static List<Character> createMask(String randomWord) {
    //...
    mask.add('*');  <-- Общая магия
  }
}

public class Game {
  private static void startGameLoop() {
    //...
    do {...} while (errorCount < 6 && mask.contains('*'));  <-- Общая магия
  }
}
```

- Если константы уже есть - пользуйся ими 
```java
private static final String START = "1";
private static final String EXIT = "2";
private static final String MENU = """
         HANGMAN
      =================
      for start press 1
      for exit press 2
      """;

//ПРАВИЛЬНО:
private static final String START = "1";
private static final String EXIT = "2";

private static final String MENU = """
         HANGMAN
      =================
      for start press '%s'
      for exit press '%s'
      """.formatted(START, EXIT);
```

*Фаулер, "Рефакторинг", гл.8, "Замена магического числа символической константой"*  
*refactoring.guru, "Замена магического числа символьной константой"*

**4. class WordChoice**

Словарь, файловое чтение.

- Путь к файлу класс должен получать в конструктор или в метод чтения слов.

Так как этот класс содержит только статические методы, то путь нужно принимать в метод
```java
public class WordChoice {
  private static final List<String> words = new ArrayList<>();
  private static final Random random = new Random();

  public static void readFile() {
    try (BufferedReader reader = new BufferedReader(new FileReader("src\\main\\resources\\words.txt"))) {...}
  }
  //...
}

//ПРАВИЛЬНО:
public class WordChoice {
  private static final List<String> words = new ArrayList<>();
  private static final Random random = new Random();

  public static void readFile(String filePath) {...}
  //...
}
```

Сейчас путь к файлу захардкоден в коде класса.  
Это делает класс не универсальным: его нельзя переиспользовать для чтения других файлов и для использования в других проектах в аналогичных задачах.

- Сложные правила пользования классом.   

API этого класса требует от клиента соблюдения последовательности вызовов методов.  

Чтобы получить случайное слово, сейчас нужно последовательно вызвать два метода: сначала  `readFile()`, потом `getRandomWord()`.  
Если вызвать сразу `getRandomWord()`, то вся логика поломается:
```java
public static void main(String[] args) {
  String word = WordChoice.getRandomWord();
}

//РЕЗУЛЬТАТ:
Exception in thread "main" java.lang.IllegalArgumentException: bound must be positive
	at java.base/java.util.Random.nextInt(Random.java:322)
```

Для класса со статическими методами, правильно будет ИЛИ так:
```java
public static List<String> readFile(String filePath) {...}

public static String getRandomWord(List<String> words) {...}
```

ИЛИ так:
```java
public static String getRandomWord(String filePath) {
  List<String> words = readFile(filePath);
  //...
}

private static List<String> readFile(String filePath) {...}
```

**5. class Mask**

+ 👍 Класс содержит процедуры работы с маской. Для процедурного стиля такие методы - норм. 

**6. class HangmanRender**

+ 👍 Отлично.

**7. class Game**

- Магические штуки
```java
'*', 6
```

- Лучше использовать несколько точек выхода
```java
private static boolean checkPresenceLetterInWord(...) {
  boolean check = false;
  for (int i = 0; i < word.length(); i++) {
    if (word.charAt(i) == inputCharacter.charAt(0)) {
      check = true;
      break;
    }
  }
  return check;
}

//ПРАВИЛЬНО:
private static boolean checkPresenceLetterInWord(...) {
  for (int i = 0; i < word.length(); i++) {
    if (word.charAt(i) == inputCharacter.charAt(0)) {
      return true;
    }
  }
  return false;
}
```

- В `String` уже есть готовый метод для проверки, содержится ли в ней нужный символ
```java
boolean checkPresenceLetterInWord(String inputCharacter, String word)
```

- Создавай вспомогательные методы, делай программу более простой и понятной*
```java

private static void startGameLoop() {
  do {...} while (errorCount < 6 && mask.contains('*'));
}

private static void finishGame() {
  if (errorCount < 6) {
    System.out.printf("ты победил! это %s", word);
  } else {
    System.out.printf("проиграл! Было загадано слово: %s", word);
  }
  //... 
}

//ПРАВИЛЬНО:
private static void startGameLoop() {
  do {...} while (!isGameOver());
}

private static void finishGame() {
  if (isWin()) {
    System.out.printf("ты победил! это %s", word);
  } else {
    System.out.printf("проиграл! Было загадано слово: %s", word);
  }
  //... 
}

private static boolean isGameOver() {
  return isWin() || isLose();  
}

private static boolean isWin() {
  return  mask.contains(MASK_SYMBOL); 
}

private static boolean isLose() {
  return errorCount >= MAX_ERROR; 
}
```
Даже если метод состоит из одной строки, но при этом делает код программы читабельнее, то этот метод имеет право на жизнь.

- Смешивание уровней абстракции внутри метода.

Метод `finishGame()` должен описывать завершение игры на высоком уровне: определить результат, вывести соответствующее сообщение и очистить использованные буквы
```java
private static void finishGame() {
  if (errorCount < 6) {
    System.out.printf("ты победил! это %s", word);
  } else {
    HangmanRender.render(errorCount);
    System.out.printf("проиграл! Было загадано слово: %s", word);
  }
  System.out.println();
  System.out.println();
  enteredLetters.clear();
}

//ПРАВИЛЬНО:
private static void finishGame() {
  if (isWin()) {
    printWinMessage(...);
  } else {
    printLoseMessage(...);
  }
  enteredLetters.clear();
}
```

*"ЧК", гл.3, "Один уровень абстракции"*

- Дискуссионно: где должна происходить очистка использованных букв
```java
private static void finishGame() {
  //...
  enteredLetters.clear();
}
```
Мне кажется, очищать использованные буквы логичнее в начале нового раунда - там же, где выбирается загаданное слово и инициализируется остальное состояние раунда.

- Нарушение правила одной операции.

Метод должен только получить от юзера валидированную букву.  
Печатать отступ после получения этой буквы - дополнительная операция, которая не относится непосредственно к получению буквы от юзера.
А относится к ответственности за форматирование вывода на UI-слое
```java
private static String readValidLetter() {
  //...
  while (!matcher.matches()) {
    System.out.print("ввести можно только одну русскую букву: ");
    inputLetter = scanner.nextLine().toLowerCase().trim();
     matcher = LETTER_PATTERN.matcher(inputLetter);
  }
  System.out.println();  <--- Лишняя операция для этого метода  
  return inputLetter;
}
```

*"ЧК", гл.3, "Правило одной операции"*

- Из предыдущего метода я бы выделил такой вспомогательный для него метод:
```java
boolean isRusLetter(char symbol) {...}
```

## ВЫВОД

👍 Алгоритм программы простой и понятный, замечания незначительные. В целом хорошо.

n.206(394)  
#ревью #виселица 