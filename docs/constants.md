全部常量（文档）
-------------

**调用方式**

* 方式一: 作为子模块引入
```python
from tkintertools import constants as cnt
# 举例: cnt.COLOR_NONE
```
* 方式二: 直接引入
```python
import tkintertools as tkt
# 举例: tkt.COLOR_NONE
```

**目录**

* 底层常量
    * [_SYSTEM](#_SYSTEM)
    * [PROCESS_SYSTEM_DPI_AWARE](#PROCESS_SYSTEM_DPI_AWARE)
* 颜色常量
    * [COLOR_BUTTON_FILL](#COLOR_BUTTON_FILL)
    * [COLOR_BUTTON_OUTLINE](#COLOR_BUTTON_OUTLINE)
    * [COLOR_TEXT_FILL](#COLOR_TEXT_FILL)
    * [COLOR_TEXT_OUTLINE](#COLOR_TEXT_OUTLINE)
    * [COLOR_TEXT](#COLOR_TEXT)
    * [COLOR_NONE](#COLOR_NONE)
    * [COLOR_BAR](#COLOR_BAR)
    * [BACKGROUND](#BACKGROUND)
* 其他常量
    * [BORDERWIDTH](#BORDERWIDTH)
    * [CURSOR](#CURSOR)
    * [FONT](#FONT)
    * [SIZE](#SIZE)
    * [LIMIT](#LIMIT)
    * [RADIUS](#RADIUS)
    * [FRAMES](#FRAMES)
    * [TICK](#TICK)
* 子模块 `tools_3d` 的常量
    * [CAMERA_DISTANCE](#CAMERA_DISTANCE)
    * [COLOR_POINT_FILL](#COLOR_POINT_FILL)
    * [COLOR_POINT_OUTLINE](#COLOR_POINT_OUTLINE)
    * [COLOR_LINE_FILL](#COLOR_LINE_FILL)
    * [COLOR_SIDE_FILL](#COLOR_SIDE_FILL)
    * [COLOR_SIDE_OUTLINE](#COLOR_SIDE_OUTLINE)
    * [POINT_SIZE](#POINT_SIZE)
    * [POINT_WIDTH](#POINT_WIDTH)
    * [LINE_WDITH](#LINE_WDITH)
    * [SIDE_WIDTH](#SIDE_WIDTH)

源文件: https://github.com/Xiaokang2022/tkintertools/blob/master/tkintertools/constants.py

---
### _SYSTEM

当前运行环境的操作系统，内部常量，不建议用户调用

type: `str`  
value: 由当前运行环境操作系统确定

<details><summary><b>源代码</b></summary>

```python
_SYSTEM = platform.system()
""" Operating System """
```

</details>

---
### PROCESS_SYSTEM_DPI_AWARE

程序的 DPI 级别，仅对 Windows 系统生效

type: `int`  
value: `1`

<details><summary><b>源代码</b></summary>

```python
PROCESS_SYSTEM_DPI_AWARE = 1
""" Default DPI aware """
```

</details>

---
### COLOR_BUTTON_FILL

虚拟按钮控件内部的默认填充颜色

type: `tuple[str, str, str, str]`  
value: `('#E1E1E1', '#E5F1FB', '#CCE4F7', '#E0E0E0')`

<details><summary><b>源代码</b></summary>

```python
COLOR_BUTTON_FILL = '#E1E1E1', '#E5F1FB', '#CCE4F7', '#E0E0E0'
""" Default button fill color """
```

</details>

---
### COLOR_BUTTON_OUTLINE

虚拟按钮控件轮廓边框的默认颜色

type: `tuple[str, str, str, str]`  
value: `('#C0C0C0', '#288CDB', '#4884B4', '#D0D0D0')`

<details><summary><b>源代码</b></summary>

```python
COLOR_BUTTON_OUTLINE = '#C0C0C0', '#288CDB', '#4884B4', '#D0D0D0'
""" Default button outline color """
```

</details>

---
### COLOR_TEXT_FILL

虚拟文本类控件的内部填充颜色

type: `tuple[str, str, str, str]`  
value: `('#FFFFFF', '#FFFFFF', '#FFFFFF', '#E0E0E0')`

<details><summary><b>源代码</b></summary>

```python
COLOR_TEXT_FILL = '#FFFFFF', '#FFFFFF', '#FFFFFF', '#E0E0E0'
""" Default text widget fill color """
```

</details>

---
### COLOR_TEXT_OUTLINE

虚拟文本类控件的轮廓边框的颜色

type: `tuple[str, str, str, str]`  
value: `('#C0C0C0', '#414141', '#288CDB', '#D0D0D0')`

<details><summary><b>源代码</b></summary>

```python
COLOR_TEXT_OUTLINE = '#C0C0C0', '#414141', '#288CDB', '#D0D0D0'
""" Default text widget outline color """
```

</details>

---
### COLOR_TEXT

文本本身的颜色

type: `tuple[str, str, str, str]`  
value: `('#000000', '#000000', '#000000', '#A3A3A3')`

<details><summary><b>源代码</b></summary>

```python
COLOR_TEXT = '#000000', '#000000', '#000000', '#A3A3A3'
""" Default text color """
```

</details>

---
### COLOR_NONE

透明颜色，即无色

type: `tuple[str, str, str, str]`  
value: `('', '', '', '')`

<details><summary><b>源代码</b></summary>

```python
COLOR_NONE = '', '', '', ''
""" Default transparent color tuple """
```

</details>

---
### COLOR_BAR

进度槽颜色和进度条颜色

type: `tuple[str, str]`  
value: `('#E1E1E1', '#06b025')`

<details><summary><b>源代码</b></summary>

```python
COLOR_BAR = '#E1E1E1', '#06b025'
""" Default progress bar color """
```

</details>

---
### BACKGROUND

默认的画布背景颜色

type: `str`  
value: `'#F1F1F1'`

<details><summary><b>源代码</b></summary>

```python
BACKGROUND = '#F1F1F1'
""" Default Canvas background color """
```

</details>

---
### BORDERWIDTH

默认轮廓边框的线条宽度

type: `int`  
value: `1`

<details><summary><b>源代码</b></summary>

```python
BORDERWIDTH = 1
""" Default widget borderwidth """
```

</details>

---
### CURSOR

默认的文本提示符

type: `str`  
value: `'│'`

<details><summary><b>源代码</b></summary>

```python
CURSOR = '│'
""" text cursor """
```

</details>

---
### FONT

默认字体，在不同的操作系统下不同

type: `str`  
value: 由当前运行环境的操作系统决定
* Windows: `Microsoft YaHei`
* Linux: `'DejaVu Sans'`
* Other: `'Arial'`

<details><summary><b>源代码</b></summary>

```python
FONT = 'Microsoft YaHei' if _SYSTEM == 'Windows' else 'DejaVu Sans' if _SYSTEM == 'linux' else 'Arial'
""" Default font """
```

</details>

---
### SIZE

默认的字体大小

type: `int`  
value: `20`

<details><summary><b>源代码</b></summary>

```python
SIZE = 20
""" Default font size """
```

</details>

---
### LIMIT

默认的文本类虚拟控件的输入字符数量的限制，达到这个值就不再运行输入，-1 表示没有限制（字数永远是自然数，不可能为负值）

type: `int`  
value: `-1`

<details><summary><b>源代码</b></summary>

```python
LIMIT = -1
""" Default widget text length limit """
```

</details>

---
### RADIUS

默认的虚拟控件的圆角半径

type: `int`  
value: 由当前运行环境的操作系统决定
* Windows10: `0`
* Other: `4`

<details><summary><b>源代码</b></summary>

```python
RADIUS = 0 if _SYSTEM == 'Windows' and int(
    platform.version()[-5:]) < 22000 else 4
""" Default widget fillet radius """
```

</details>

---
### FRAMES

移动函数 `move` 的移动动画的默认帧数

type: `int`  
value: `60`

<details><summary><b>源代码</b></summary>

```python
FRAMES = 60
""" Default move frame rate """
```

</details>

---
### TICK

虚拟复选框控件中打勾的标识字符

type: `str`  
value: `'✓'`

<details><summary><b>源代码</b></summary>

```python
TICK = '✓'
""" Default checkbox symbol """
```

</details>

---
### CAMERA_DISTANCE

相机与原点间的默认距离（单位：像素）

type: `int`  
value: `1000`

<details><summary><b>源代码</b></summary>

```python
CAMERA_DISTANCE = 1000
""" Default 3D camera distance """
```

</details>

---
### COLOR_POINT_FILL

3D 画布上对象 `Point` 默认的内部填充颜色

type: `str`  
value: `'#000000'`

<details><summary><b>源代码</b></summary>

```python
COLOR_POINT_FILL = '#000000'
""" Default point fill color """
```

</details>

---
### COLOR_POINT_OUTLINE

3D 画布上对象 `Point` 默认的轮廓边框的颜色

type: `str`  
value: `'#000000'`

<details><summary><b>源代码</b></summary>

```python
COLOR_POINT_OUTLINE = '#000000'
""" Default point outline color """
```

</details>

---
### COLOR_LINE_FILL

3D 画布上对象 `Line` 默认的颜色

type: `str`  
value: `'#000000'`

<details><summary><b>源代码</b></summary>

```python
COLOR_LINE_FILL = '#000000'
""" Default line fill color """
```

</details>

---
### COLOR_SIDE_FILL

3D 画布上对象 `Side` 默认的内部填充颜色，空字符表示透明无色

type: `str`  
value: `''`

<details><summary><b>源代码</b></summary>

```python
COLOR_SIDE_FILL = ''
""" Default side fill color """
```

</details>

---
### COLOR_SIDE_OUTLINE

3D 画布上对象 `Side` 默认的轮廓边框颜色

type: `str`  
value: `'#000000'`

<details><summary><b>源代码</b></summary>

```python
COLOR_SIDE_OUTLINE = '#000000'
""" Default side outline color """
```

</details>

---
### POINT_SIZE

3D 画布上对象 `Point` 默认的大小

type: `int`  
value: `1`

<details><summary><b>源代码</b></summary>

```python
POINT_SIZE = 1
""" Default point size """
```

</details>

---
### POINT_WIDTH

3D 画布上对象 `Point` 默认的轮廓边框的线条宽度

type: `int`  
value: `1`

<details><summary><b>源代码</b></summary>

```python
POINT_WIDTH = 1
""" Default point width """
```

</details>

---
### LINE_WDITH

3D 画布上对象 `Line` 默认的线条宽度

type: `int`  
value: `1`

<details><summary><b>源代码</b></summary>

```python
LINE_WDITH = 1
""" Default line width """
```

</details>

---
### SIDE_WIDTH

3D 画布上对象 `Side` 默认的轮廓边框线条宽度

type: `int`  
value: `1`

<details><summary><b>源代码</b></summary>

```python
SIDE_WIDTH = 1
""" Default side width """
```

</details>
