# 1. Java程序打包和部署

## 1. Java代码编译成JAR文件

将Java代码编译成JAR文件是一种打包的阶段，而使用`jpackage`命令将JAR文件转换成EXE文件是一种部署的阶段。

### 1. 编译你的Java代码：

确保已经编译了你的Java代码。如果还没有，请打开命令提示符，导航到包含你的Java文件（V2RayCommandExecutorWithTermination.java）的目录，并运行：

```cmd
javac V2RayCommandExecutorWithTermination.java
```

这将编译你的Java代码并生成相应的.class文件。

### 2. 创建清单文件：

创建一个名为`Manifest.txt`的文本文件，内容如下：

```
Manifest-Version: 1.0
Main-Class: V2RayCommandExecutorWithTermination
```

将此文件保存在与编译的`.class`文件相同的目录中。


### 3. 创建JAR文件：

打开命令提示符，导航到包含你的编译的.class文件和Manifest.txt文件的目录，并运行以下命令：

```
jar cfm V2RayCommandExecutor.jar Manifest.txt *.class
```

这个命令将创建一个名为`V2RayCommandExecutor.jar`的JAR文件，并包含指定的清单文件和所有`.class`文件。


### 4. 运行JAR文件：

现在，你可以使用生成的JAR文件运行你的程序：

```
java -jar V2RayCommandExecutor.jar
```

这个命令使用JAR文件执行你的Java程序。


















