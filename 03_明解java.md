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

Java中的 String 类型不是基本数据类型，而是一个引用数据类型。`基本数据类型`（primitive data types）是 Java 语言的一部分，包括 int、double、char 等，它们是直接存储数据值的简单类型。而`引用数据类型`（reference data types）则是通过引用地址访问的对象类型。

在Java中，String 是一个类，而不是基本数据类型。当你创建一个字符串时，实际上是在内存中创建了一个 String 对象。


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

        // 读取整数
        System.out.print("输入一个整数：");
        int intValue = scanner.nextInt();
        System.out.println("你输入的是：" + intValue);

        // 读取双精度浮点数
        System.out.print("输入一个双精度浮点数：");
        double doubleValue = scanner.nextDouble();
        System.out.println("你输入的是：" + doubleValue);

        // 读取一个单词（由空格分隔的字符序列）
        System.out.print("输入一个单词：");
        String word = scanner.next();
        System.out.println("你输入的是：" + word);

        // 读取布尔值
        System.out.print("输入一个布尔值（true/false）：");
        boolean boolValue = scanner.nextBoolean();
        System.out.println("你输入的是：" + boolValue);

        // 读取字节
        System.out.print("输入一个字节：");
        byte byteValue = scanner.nextByte();
        System.out.println("你输入的是：" + byteValue);

        // 读取短整数
        System.out.print("输入一个短整数：");
        short shortValue = scanner.nextShort();
        System.out.println("你输入的是：" + shortValue);

        // 读取长整数
        System.out.print("输入一个长整数：");
        long longValue = scanner.nextLong();
        System.out.println("你输入的是：" + longValue);

        // 读取浮点数
        System.out.print("输入一个浮点数：");
        float floatValue = scanner.nextFloat();
        System.out.println("你输入的是：" + floatValue);

        // 使用 useDelimiter 方法的示例
        System.out.print("输入以逗号分隔的单词：");
        scanner.useDelimiter(",");
        while (scanner.hasNext()) {
            String token = scanner.next();
            System.out.println("单词：" + token);
        }

        scanner.close();
    }
}
```

[返回顶部](#top)



# 3. 程序流程之分支

### 1. 程序设计的基本元素和语言特性

这个简单的示例涵盖了switch语句、break语句、表达式语句、空语句、程序块、算法运算符的优先级和结合性、表达式和求值、关键字和标识符等概念。

```java
public class JavaConceptsExample {

    public static void main(String[] args) {
        // switch语句示例
        int dayOfWeek = 3;
        switch (dayOfWeek) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            // ... more cases
            default:
                System.out.println("Other day");
        }

        // break语句在循环中的使用示例
        for (int i = 0; i < 5; i++) {
            if (i == 3) {
                break; // terminates the loop when i equals 3
            }
            System.out.println("Loop iteration: " + i);
        }

        // 表达式语句和空语句示例
        int x = 10;
        x++; // 表达式语句
        ;    // 空语句

        // 程序块示例
        {
            int y = 5;
            System.out.println("Block variable y: " + y);
        }

        // 算法运算符的优先级和结合性示例
        int result = 5 * (3 + 2) / 2; // 乘法优先级高于加法

        // 表达式和求值示例
        int a = 5;
        int b = 3;
        int c = a + b; // 表达式求值

        // 关键字和标识符示例
        int age = 25; // 使用标识符age
        if (age > 18) {
            System.out.println("Adult");
        } else {
            System.out.println("Minor");
        }
    }
}
```

### 2. if语句

下面这个例子演示了一些基本的if语句的使用情况，包括简单的条件判断、if-else结构、嵌套if语句、布尔逻辑和switch语句。

```java
public class IfExample {
    public static void main(String[] args) {
        int x = 10;
        int y = 20;
        int age = 25;
        boolean isStudent = true;

        // 基本if语句
        if (x < y) {
            System.out.println("x is less than y");
        }

        // if-else语句
        if (age >= 18) {
            System.out.println("You are an adult.");
        } else {
            System.out.println("You are a minor.");
        }

        // if-else if-else语句
        int score = 85;
        if (score >= 90) {
            System.out.println("Excellent!");
        } else if (score >= 80) {
            System.out.println("Good job!");
        } else {
            System.out.println("Keep improving!");

        // 嵌套if语句
        if (isStudent) {
            if (age >= 18) {
                System.out.println("You are a student and an adult.");
            } else {
                System.out.println("You are a student but a minor.");
            }
        } else {
            System.out.println("You are not a student.");
        }

        // 布尔逻辑
        boolean sunny = true;
        boolean warm = true;
        if (sunny && warm) {
            System.out.println("It's a sunny and warm day!");
        }

        // switch语句
        int dayOfWeek = 3;
        switch (dayOfWeek) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            // 其他case...
            default:
                System.out.println("Unknown day");
        }
    }
}
```

### 3. 逻辑运算符和条件运算符

```java
import java.util.Scanner;

public class LogicalAndConditionalOperatorsExample {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // 逻辑运算符示例
        System.out.println("逻辑运算符示例：");
        System.out.println("请输入一个整数：");
        int number = scanner.nextInt();

        if (number > 0 && number <= 10) {
            System.out.println("输入的数字在1到10之间");
        } else {
            System.out.println("输入的数字不在1到10之间");
        }

        boolean isEven = (number % 2 == 0);
        boolean isPositive = (number > 0);

        if (isEven && isPositive) {
            System.out.println("输入的数字是正偶数");
        } else if (!isEven && isPositive) {
            System.out.println("输入的数字是正奇数");
        } else {
            System.out.println("输入的数字不是正奇数或者正偶数");
        }

        // 逻辑或运算符示例
        System.out.println("\n逻辑或运算符示例：");
        if (isEven || isPositive) {
            System.out.println("输入的数字是正偶数或者正数");
        } else {
            System.out.println("输入的数字不是正偶数或者正数");
        }

        // 条件运算符示例
        System.out.println("\n条件运算符示例：");
        String result = (number > 0) ? "正数" : "零或负数";
        System.out.println("输入的数字是：" + result);
    }
}
```


[返回顶部](#top)



# 4. 程序流程之循环
[返回顶部](#top)

# 5. 基本类型和运算
[返回顶部](#top)

# 6. 数组
[返回顶部](#top)

# 7. 方法
[返回顶部](#top)

# 8. 类的基础知识
[返回顶部](#top)

# 9. 创建日期类
[返回顶部](#top)

# 10. 类变量和类方法
[返回顶部](#top)

# 11. 包

[返回顶部](#top)

# 12. 类的派生和多态
[返回顶部](#top)

# 13. 抽象类
[返回顶部](#top)

# 14. 接口
[返回顶部](#top)

# 15. 字符和字符串
[返回顶部](#top)

# 16. 异常处理

[返回顶部](#top)








