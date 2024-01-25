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

# 2. 使用变量
# 3. 程序流程之分支
# 4. 程序流程之循环
# 5. 基本类型和运算
# 6. 数组
# 7. 方法
# 8. 类的基础知识
# 9. 创建日期类
# 10. 类变量和类方法
# 11. 包
# 12. 类的派生和多态
# 13. 抽象类
# 14. 接口
# 15. 字符和字符串
# 16. 异常处理









