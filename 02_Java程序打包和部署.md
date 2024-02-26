# 1. Java程序打包和部署

## 1. Java代码编译成JAR文件
---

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


## 2. 下载安装Wix工具集
---

### 1. 介绍

在 jpackage 打包成exe文件时，它依赖于 WiX 工具集来创建 Windows 安装程序。


### 2. 安装步骤

- 下载 WiX 工具集：

前往[wix3 Github仓库](https://github.com/wixtoolset/wix3/releases/tag/wix3112rtm)， 选择底部的[wix311.exe](https://github.com/wixtoolset/wix3/releases/download/wix3112rtm/wix311.exe) 


- 安装 WiX 工具集：

1. 执行下载的 WiX 工具集安装程序，并按照安装程序的指导完成安装。在安装过程中，你可能会看到选项来将 WiX 工具的安装目录添加到系统的 `PATH` 环境变量中，确保选择了这个选项。

2. 如果安装过程没有提示，也可以手动添加环境变量，wix默认安装位置为`C:\Program Files (x86)\WiX Toolset v3.11\bin`，将该路径手动写入到系统环境变量中即可。


- 测试 WiX 安装成功

```
candle -?
```

如果 WiX 工具已正确安装，你应该会看到 candle 工具的帮助信息，表明它是可用的。


### 参考资料

- wix工具集安装教程：https://mp.weixin.qq.com/s/Bl2WPxWXcqM2u7caJl6zeQ



## 3. jpackage打包exe文件
---

### 1. jpackage打包基本命令行

`jpackage` 命令用于将 Java 应用程序打包成可执行文件。如果你想将 JAR 文件打包成 EXE 文件，你可以使用以下命令：

```
jpackage --type exe --name YourAppName --input InputDirectory --main-jar YourMainJarFile.jar --main-class YourMainClass
```

在这个命令中，你需要替换以下参数：

* YourAppName：生成的可执行文件的名称。
* InputDirectory：包含你的应用程序 JAR 文件和其他依赖的目录。如果是当前目录，使用`.`即可
* YourMainJarFile.jar：你的应用程序的主 JAR 文件。
* YourMainClass：你的应用程序的主类。

### 2. 当前目录下打包示例

将当前目录下`V2RayCommandExecutor.jar`文件转换为`MyV2ray.exe`文件的命令行如下，输出文件同样位于当前目录下

```
jpackage --name MyV2ray --input . --main-jar V2RayCommandExecutor.jar --main-class V2RayCommandExecutorWithTermination
```

注意：打包成exe文件时，`--type exe`参数可以省略。


### 3. 添加ico图标并设置windows开始菜单项

```
jpackage --name MyV2ray --input . --main-jar V2RayCommandExecutor.jar --main-class V2RayCommandExecutorWithTermination --icon v.ico --win-menu
```

注意：

1. jpackage 期望指定的图标文件是 ICO 文件，而不是 PNG 文件

2. 使用`--icon`命令指定ico文件路径

3. 使用`--win-menu`在 Windows 安装程序中设置开始菜单项，并确保它使用指定的 ICO 图标。

### 4. exe文件安装

默认安装目录通常位于 `C:\Program Files`路径下





