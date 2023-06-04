要在 Windows 上配置 Java 环境并编写运行 "Hello, World!" 程序，您可以按照以下步骤进行操作：

### 步骤 1: 下载 Java Development Kit (JDK)

* 访问 Oracle 官方网站的 Java 下载页面（[https://www.oracle.com/java/technologies/javase-jdk16-downloads.html）。](https://www.oracle.com/java/technologies/javase-jdk16-downloads.html%EF%BC%89%E3%80%82)
* 在 "Java SE 16" 版本下，找到适合您 Windows 系统的 JDK 安装程序，并下载。

### 步骤 2: 安装 JDK

* 打开下载的 JDK 安装程序。
* 按照安装向导的指示，选择安装 JDK 的位置和其他选项。
* 确保在安装过程中勾选 "设置 PATH" 选项，以便在命令行中能够运行 Java 命令。

### 步骤 3: 验证安装

* 打开命令提示符（在开始菜单中搜索 "命令提示符" 并打开）。
* 输入以下命令验证 JDK 是否正确安装：

```
    java -version
```
如果正确安装，将显示 JDK 的版本信息。

### 步骤 4: 编写 "Hello, World!" 程序

* 使用任何文本编辑器（如 Notepad++、Visual Studio Code 等），创建一个新的文本文件。
* 在文件中输入以下代码：

```
    public class HelloWorld {
        public static void main(String[] args) {
            System.out.println("Hello, World!");
        }
    }
```
将文件保存为 "HelloWorld.java"。

### 步骤 5: 编译和运行程序

* 返回命令提示符，并导航到保存 "HelloWorld.java" 的目录。
* 使用以下命令编译 Java 程序：

```
javac HelloWorld.java
```
如果编译成功，将生成一个名为 "HelloWorld.class" 的字节码文件。
最后，运行程序：

```
java HelloWorld
```
您应该在命令提示符中看到输出 "Hello, World!"。

恭喜！您已经成功配置了 Java 环境并编写并运行了 "Hello, World!" 程序。现在您可以继续学习和编写更复杂的 Java 程序了。