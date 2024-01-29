# 1. 在画面上显示字符

### 1. 输出字符串

当在Java中显示字符字符串常量、进行字符串拼接、使用换行符、自由书写和缩进时，可以使用以下示例代码：

```java
public class DisplayStringsExample {
    public static void main(String[] args) {
        // 显示字符字符串常量
        System.out.println("显示字符字符串常量:");

        // 输出和流中进行字符串的拼接
        String str1 = "在画面上输出和流";
        String str2 = "字符串的拼接";
        String result = str1 + " " + str2;
        System.out.println("字符串拼接结果: " + result);

        // 换行符号的称呼
        System.out.println("换行符号的称呼:");
        System.out.println("这是第一行\n这是第二行");

        // 自由书写和缩进
        System.out.println("自由书写和缩进:");
        System.out.println("    这是缩进的内容");

        // 创建和运行程序
        System.out.println("创建和运行程序: 编写Java程序并通过命令行或IDE运行");

        // 小结
        System.out.println("小结: Java程序可以通过字符串常量、拼接、换行、自由书写和缩进进行输出。");
    }
}
```

### 2. 字符串常见操作和函数

这段代码演示了字符串连接、长度获取、比较、查找、替换、分割、截取、格式化等常见操作。

```java
public class StringOperationsExample {
    public static void main(String[] args) {
        // 字符串连接
        String str1 = "Hello";
        String str2 = "World";
        String result = str1 + " " + str2;
        System.out.println("字符串连接结果: " + result);

        // 字符串长度
        String lengthExample = "Java";
        int length = lengthExample.length();
        System.out.println("字符串长度: " + length);

        // 字符串比较
        String compareStr1 = "Hello";
        String compareStr2 = "hello";
        boolean isEqual = compareStr1.equals(compareStr2);
        System.out.println("字符串比较结果: " + isEqual);

        // 字符串查找和替换
        String findReplaceExample = "Java is fun";
        int index = findReplaceExample.indexOf("is");
        String replacedString = findReplaceExample.replace("Java", "Python");
        System.out.println("字符串查找位置: " + index);
        System.out.println("替换后的字符串: " + replacedString);

        // 字符串分割
        String splitExample = "John,Jane,Jim";
        String[] names = splitExample.split(",");
        System.out.print("字符串分割结果: ");
        for (String name : names) {
            System.out.print(name + " ");
        }
        System.out.println();

        // 字符串截取
        String substringExample = "Hello, World!";
        String subText = substringExample.substring(7);
        System.out.println("字符串截取结果: " + subText);

        // 字符串格式化
        String formattedString = String.format("Hello, %s!", "Java");
        System.out.println("格式化字符串: " + formattedString);
    }
}
```

### 3. 修饰符

在Java语言中，有多种修饰符，它们用于限定类、方法、变量等的访问和使用权限。以下是Java中常见的修饰符：

- 访问修饰符（Access Modifiers）：
  - public： 可以被任何其他类访问。
  - protected： 可以被同一包内的类和子类访问。
  - default（默认，没有关键字）： 只能被同一包内的类访问。
  - private： 只能被同一类内部访问。

- 非访问修饰符（Non-access Modifiers）：
  - static： 表示类的成员（方法或变量）是静态的，属于类而不是实例。
  - final： 表示该成员不可被继承、修改或重写，常用于常量、方法、类。
  - abstract： 用于声明抽象类和抽象方法。
  - synchronized： 用于方法或代码块，保证在同一时刻只能由一个线程执行。
  - volatile： 用于变量，表明该变量可能被多个线程同时修改，防止编译器优化。

```java
// 访问修饰符示例
class AccessModifiersExample {
    // 公有变量
    public int publicVariable = 10;
    
    // 受保护变量
    protected String protectedVariable = "Hello, protected!";
    
    // 默认变量，没有明确的访问修饰符，默认为包私有
    String defaultVariable = "Default variable";
    
    // 私有变量，只能在类内部访问
    private double privateVariable = 3.14;

    // 公有方法
    public void publicMethod() {
        System.out.println("Public method");
    }

    // 受保护方法
    protected void protectedMethod() {
        System.out.println("Protected method");
    }

    // 默认方法
    void defaultMethod() {
        System.out.println("Default method");
    }

    // 私有方法
    private void privateMethod() {
        System.out.println("Private method");
    }
}

// 非访问修饰符示例
class NonAccessModifiersExample {
    // 静态变量，属于类而不是实例
    static int staticVariable = 100;

    // final变量，不可修改
    final String finalVariable = "This is final";

    // 抽象类，包含抽象方法
    abstract class AbstractExample {
        abstract void abstractMethod();
    }

    // 同步方法，保证在同一时刻只能由一个线程执行
    public synchronized void synchronizedMethod() {
        System.out.println("Synchronized method");
    }

    // volatile变量，表明该变量可能被多个线程同时修改
    volatile boolean flag = false;
}

public class Main {
    public static void main(String[] args) {
        AccessModifiersExample accessExample = new AccessModifiersExample();

        // 访问修饰符示例
        System.out.println(accessExample.publicVariable); // 公有变量
        System.out.println(accessExample.protectedVariable); // 受保护变量
        System.out.println(accessExample.defaultVariable); // 默认变量
        // System.out.println(accessExample.privateVariable); // 私有变量，无法在其他类中直接访问

        accessExample.publicMethod(); // 公有方法
        accessExample.protectedMethod(); // 受保护方法
        accessExample.defaultMethod(); // 默认方法
        // accessExample.privateMethod(); // 私有方法，无法在其他类中直接调用

        // 非访问修饰符示例
        System.out.println(NonAccessModifiersExample.staticVariable); // 静态变量
        // NonAccessModifiersExample.staticVariable = 200; // 静态变量可修改

        NonAccessModifiersExample nonAccessExample = new NonAccessModifiersExample();
        System.out.println(nonAccessExample.finalVariable); // final变量

        nonAccessExample.synchronizedMethod(); // 同步方法

        // volatile修饰符示例
        new Thread(() -> {
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            nonAccessExample.flag = true;
        }).start();

        while (!nonAccessExample.flag) {
            // 在这里等待flag变为true
        }
        System.out.println("Flag is true");
    }
}
```


[返回顶部](#top)

# 2. 使用变量

### 1. 变量初始化

当谈论Java中的变量、输出运算结果、变量和初始化、通过键盘输入、运算符和操作数、final变量、生成随机数、字符串的读入时，可以使用以下Java代码段演示这些知识点：

```java
import java.util.Scanner;
import java.util.Random;

public class VariableExample {

    public static void main(String[] args) {
        // 变量和初始化
        int x = 5;
        int y = 10;

        // 输出运算结果
        System.out.println("变量和初始化：");
        System.out.println("x = " + x);
        System.out.println("y = " + y);

        // 通过键盘输入
        Scanner scanner = new Scanner(System.in);
        System.out.print("请输入一个整数: ");
        int userInput = scanner.nextInt();
        System.out.println("你输入的整数是: " + userInput);

        // 运算符和操作数
        int sum = x + y;
        System.out.println("x + y = " + sum);

        // final变量
        final double PI = 3.14159;
        System.out.println("PI = " + PI);

        // 生成随机数
        Random random = new Random();
        int randomNumber = random.nextInt(100); // 生成0到99之间的随机整数
        System.out.println("随机数: " + randomNumber);

        // 字符串的读入
        scanner.nextLine(); // 消耗掉上一个nextInt()后的换行符
        System.out.print("请输入一个字符串: ");
        String userInputString = scanner.nextLine();
        System.out.println("你输入的字符串是: " + userInputString);

        // 关闭Scanner
        scanner.close();
    }
}
```

### 2. 通过键盘输入

`Scanner` 类的构造函数用于创建 `Scanner` 对象，可通过不同的构造函数关联到标准输入、文件、字符串等不同输入源，以便从中读取数据。

```java
import java.io.File;
import java.io.InputStream;
import java.io.StringReader;
import java.util.Scanner;

public class ScannerExample {
    public static void main(String[] args) {
        // 1. 从标准输入流创建
        Scanner scannerFromSystemIn = new Scanner(System.in);
        System.out.print("Enter an integer: ");
        int userInput1 = scannerFromSystemIn.nextInt();
        System.out.println("You entered: " + userInput1);
        scannerFromSystemIn.close();

        // 2. 从文件创建
        try {
            File file = new File("input.txt");
            Scanner scannerFromFile = new Scanner(file);
            while (scannerFromFile.hasNext()) {
                System.out.println("File Content: " + scannerFromFile.next());
            }
            scannerFromFile.close();
        } catch (Exception e) {
            e.printStackTrace();
        }

        // 3. 从字符串创建
        String inputString = "Hello World!";
        Scanner scannerFromString = new Scanner(inputString);
        System.out.println("String Content: " + scannerFromString.nextLine());
        scannerFromString.close();

        // 4. 从可分隔的字符数据流创建
        StringReader stringReader = new StringReader("1 2 3 4 5");
        Scanner scannerFromReadable = new Scanner(stringReader);
        while (scannerFromReadable.hasNextInt()) {
            System.out.println("Number: " + scannerFromReadable.nextInt());
        }
        scannerFromReadable.close();
    }
}
```

### 3. Scanner类方法

```java
import java.util.Scanner;

public class ScannerExample {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Reading an integer
        System.out.print("Enter an integer: ");
        int intValue = scanner.nextInt();
        System.out.println("You entered: " + intValue);

        // Reading a double
        System.out.print("Enter a double: ");
        double doubleValue = scanner.nextDouble();
        System.out.println("You entered: " + doubleValue);

        // Reading a word (a sequence of characters separated by whitespace)
        System.out.print("Enter a word: ");
        String word = scanner.next();
        System.out.println("You entered: " + word);

        // Reading a boolean
        System.out.print("Enter a boolean (true/false): ");
        boolean boolValue = scanner.nextBoolean();
        System.out.println("You entered: " + boolValue);

        // Reading a byte
        System.out.print("Enter a byte: ");
        byte byteValue = scanner.nextByte();
        System.out.println("You entered: " + byteValue);

        // Reading a short
        System.out.print("Enter a short: ");
        short shortValue = scanner.nextShort();
        System.out.println("You entered: " + shortValue);

        // Reading a long
        System.out.print("Enter a long: ");
        long longValue = scanner.nextLong();
        System.out.println("You entered: " + longValue);

        // Reading a float
        System.out.print("Enter a float: ");
        float floatValue = scanner.nextFloat();
        System.out.println("You entered: " + floatValue);

        // Example of using useDelimiter
        System.out.print("Enter words separated by commas: ");
        scanner.useDelimiter(",");
        while (scanner.hasNext()) {
            String token = scanner.next();
            System.out.println("Token: " + token);
        }

        scanner.close();
    }
}
```



[返回顶部](#top)

# 3. 程序流程之分支

[返回顶部](#top)

# 4. 程序流程之循环
# 5. 基本类型和运算
# 6. 数组
# 7. 方法
# 8. 类的基础知识
# 9. 创建日期类
# 10. 类变量和类方法
# 11. 包

[返回顶部](#top)

# 12. 类的派生和多态
# 13. 抽象类
# 14. 接口
# 15. 字符和字符串
# 16. 异常处理

[返回顶部](#top)








