## 基本介绍

tkintertools 是一款基于 tkinter 模块、二次开发的轻量级界面编程模块。它的设计初心是为了辅助 tkinter 进行界面的开发，以达到 **美化界面**、**快捷开发**、**简单易用** 的目的。

> **Note**  
> 想要充分地利用 tkintertools 模块，开发人员首先要对 tkinter 模块有一定的了解（不需要了解太多）！

### 基本原理

tkintertools 的控件并非真实的控件，而是在 tkinter 模块中 `Canvas` 对象中绘制而成的，也就是说，所有的控件都是没有句柄的，都只是 `Canvas` 对象中的线条和颜色块罢了。但就是这些线条和颜色块，就能重新构建我们的控件，尽管它们并非真的控件。由于是绘制而成的，自然我们就可以自定义我们控件的外观，而不再被原始控件的外观所约束。这就是所谓的 “**美化界面**” 啦！

有了我们自己绘制的控件，当然还不够，还需要辅以一些工具类或者函数来帮助我们进行更加快捷的开发！比如能够快速形成动画的 `move` 函数，不用我们自己管理控件缩放的重写的 `Canvas` 控件，防止控件重复生成，浪费内存的单例模式类 `Singleton`，等等！这就是 “**快捷开发**”！

有了这些东西，要是程序员不会用，看不懂文档，那也没有用！因此了解了很多 Python 关于 type hints（类型提示）的知识，直接把开发文档作为 docstring（文档字符串）放在了每个类和函数源代码对应的位置，程序员可以在 IDE 中将鼠标移到类或者函数的名字上，简明文档就会自动弹出来。简明文档里面包含了这个类或者函数的用法、参数名称及作用，还有重载说明。当然，为了兼容不同的 Python 版本，我使用的 type hints 是最朴素的方式，直接以注释的方式呈现。这就是设计初心中的 “**简单易用**” 了。关于 type hints，请看 [PEP 484 - Type Hints](https://peps.python.org/pep-0484/)。

### 模块优点

tkintertools 完全没有使用任何第三方模块和库的，同时它也没有任何依赖包（除了 tkinter 本身），它的功能完全由内置模块和函数实现，而且它还是跨平台的！  
它和 tkinter 最大的不同在于，它的控件并非真实的控件，而是在 tkinter 模块中 Canvas 对象中绘制而成的，这就赋予了 tkintertools 控件一些在 tkinter 中没有的特性，列举如下：

* 控件背景可以是透明的（实际上是没有背景颜色）；
* 控件的样式可以是自定义的（比如按钮有圆角）；
* 控件的创建速度远大于 tkinter 的控件（除了 Canvas 控件）；

### 模块缺点

模块使用了 Canvas 对象作为底层基础，必然就牺牲了一些特性，同时还产生了一些缺点：

* 虚拟的控件无法获取焦点；
* 虚拟的控件在文本输入和显示的功能上存在一些缺陷，文本可能会显示在边框外面（这个缺陷不是很明显，但强迫症就有点难受了，比如我）；

## 特色功能

下面列举一些 tkintertools 模块还具有的一些特色功能：

### 可自定义的控件

tkintertools 模块的控件拥有许多参数供我们设置，比如圆角的半径、文本和边框以及控件内部的颜色，关联事件等等。  
这里要说明的是，每个控件可以设置的关联事件不止一种，在鼠标经过控件时可以绑定事件，鼠标点击控件也可以，鼠标点击后松开也行等等。  
文本和边框以及控件的填充色也是类似的，在鼠标经过控件、点击控件、点击后松开都可以设定颜色。  
文本类控件还能够从右边逐步输入文本，文本输入提示符也可以不是单调无趣的竖线，可以是其他的，比如下划线等。  
最后，大家可以看一下 [test.py](test.py) 文件里面的示例，这个示例展示了 tkintertools 模块的绝大部分功能，示例中更有隐藏的 “多彩变幻” 彩蛋哦！

### 自动控制大小

tkintertools 中的控件，其大小和形状可以随着窗口的变化而成比例地变化，不仅仅是控件中的文本，Canvas 绘制的图形也会随之变动，更让人兴奋的是，png 类型的图片也会随之成比例地缩放！当然，你也可以设定参数让其不随之变动，也可以设定参数使其在缩放的时候保持横纵方向的比例。  
总之，很方便，很舒适！

### 高清显示

> **Note**  
> 此部分仍在完善中，可能表述有误，作者正在拼命地完善此部分！！！

### 轻松移动控件

> **Note**  
> 此部分仍在完善中，可能表述有误，作者正在拼命地完善此部分！！！

### 渐变色

> **Note**  
> 此部分仍在完善中，可能表述有误，作者正在拼命地完善此部分！！！

### 自动适应 DPI

> **Note**  
> 此部分仍在完善中，可能表述有误，作者正在拼命地完善此部分！！！

### 详细的类型提示

参考 [PEP 526](https://peps.python.org/pep-0526/)、[PEP 586](https://peps.python.org/pep-0586/)、[PEP 604](https://peps.python.org/pep-0604/) 和 [PEP 612](https://peps.python.org/pep-0612/)，我采用了最兼容的方式去实现详细的类型提示，可适用 IDE 有 VScode、Pycharm 等。  
那什么是类型提示呢？话不多说，直接看图就行：

![type_hint.png](https://raw.githubusercontent.com/Xiaokang2022/tkintertools/master/Wiki/type_hint_vscode.png)

在 VSCode 编辑器中，当鼠标移至类或者函数的名字上面时，会自动显示该类或者函数的注释文档。通过这种方式，不需要看太多的帮助文档和资料就能熟练地使用 tkintertools 模块！

### 跨平台

[test.py](test.py) 在 Windows 系统（**Windows10**）上运行的界面如下：

![test_windows10.png](https://raw.githubusercontent.com/Xiaokang2022/tkintertools/master/Wiki/test_windows10.png)

[test.py](test.py) 在 Linux 系统（**Ubuntu22.04**）上运行的界面如下：

![test_linux.png](https://raw.githubusercontent.com/Xiaokang2022/tkintertools/master/Wiki/test_linux.png)

[test.py](test.py) 在 Windows 系统（**Windows11**）上运行的界面如下(智能控制圆角半径)：

![test_windows11.png](https://raw.githubusercontent.com/Xiaokang2022/tkintertools/master/Wiki/test_windows11.png)

### 3D 绘图

> **Note**  
> 此部分仍在完善中，可能表述有误，作者正在拼命地完善此部分！！！
