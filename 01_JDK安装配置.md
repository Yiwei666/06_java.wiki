# 1. JDK 介绍

### 1. Java Development Kit

JDK 是 Java Development Kit（Java 开发工具包）的缩写，它是用于 Java 应用程序开发的软件包。JDK 包含了开发和运行 Java 应用程序所需的工具、库和运行时环境。

JDK 的主要组件包括：

1. 编译器：JDK 包含了 Java 编程语言的编译器，通常被称为 javac。它可以将 Java 源代码（以 .java 文件形式）编译成 Java 字节码（以 .class 文件形式），供 Java 虚拟机（JVM）执行。

1. Java 运行时环境（JRE）：JDK 包含了完整的 Java 运行时环境，包括 Java 虚拟机（JVM）和运行 Java 应用程序所需的核心类库。JVM 负责解释和执行 Java 字节码，并提供了内存管理、垃圾回收等功能。

1. 开发工具：JDK 提供了一系列开发工具，用于编写、调试和测试 Java 应用程序。其中包括常用的命令行工具如 java、javac、javadoc、jdb 等，以及图形化开发环境（IDE）集成工具。

1. 库文件：JDK 包含了丰富的类库和 API，用于开发各种类型的应用程序。这些库包括 Java 核心类库（如字符串处理、集合框架、输入输出等）、网络通信库、图形用户界面（GUI）库等。

JDK 是 Java 开发的基础和核心工具集，开发者需要安装 JDK 才能进行 Java 应用程序的编写、编译、调试和运行。JDK 可以从 Oracle 官方网站或其他适用的渠道免费下载和安装。每个 JDK 版本都有对应的功能和改进，开发者可以根据自己的需求选择合适的 JDK 版本进行开发。

### 2. 跨平台性：C 语言与 Java 的不同设计策略

- C 语言的编译生成的可执行文件通常是本地机器代码，因此在不同的操作系统上运行是可能的。这是 C 语言的一种特性，被称为“可移植性”（Portability）。

- 在 C 语言中，源代码被编译成与硬件平台相关的机器代码。这样的机器代码是直接在操作系统上运行的，因此可以在不同的平台上执行。然而，这也带来了一个问题，即同一个 C 语言程序的可执行文件在不同的平台上可能需要不同的编译过程。例如，Windows 使用不同的编译器和库，而 Linux 使用不同的编译器和库。

- 相比之下，Java 的设计思想是将代码编译成中间代码（字节码），并在运行时由 Java 虚拟机解释执行或即时编译成本地机器代码。这种设计带来了一定的性能开销，但换来了更好的跨平台性，因为 Java 字节码可以在任何支持 Java 虚拟机规范的平台上运行。

总体而言，C 语言和 Java 在处理跨平台性上有不同的策略，各自有着优势和限制。 C 语言的可执行文件在不同平台上运行，但需要适应不同的编译环境。 Java 的字节码则更具有通用性，但需要 Java 虚拟机的支持。



# 2. JDK安装配置

要在 Windows 上配置 Java 环境并编写运行 "Hello, World!" 程序，您可以按照以下步骤进行操作：

### 步骤 1: 下载 Java Development Kit (JDK)

* 访问 Oracle 官方网站的 Java 下载页面（[https://www.oracle.com/java/technologies/downloads/#java20）。](https://www.oracle.com/java/technologies/downloads/#java20)
* 找到适合您 Windows 系统的 JDK 安装程序，并下载。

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

```java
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