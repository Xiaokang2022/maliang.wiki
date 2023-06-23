**目录**

- [混合使用的规则](#混合使用的规则)
- [混合使用的示例](#混合使用的示例)

---

### 混合使用的规则

本质上 tkintertools 中的容器控件都是从 tkinter 中继承而来的，所以自然可以与 tkinter 混合使用。  
但是仍有几点需要注意一下：

* tkintertools 中的虚拟控件都只能在 tkintertools 中的 `Canvas` 中使用；
* tkintertools 中的 `Canvas` 也只能在 tkintertools 中的 `Tk` 中使用；
* tkinter 中的控件均可以在 tkintertools 中的 `Tk` 里使用，但是它们无法拥有某些特殊功能，比如控件自动缩放；
* tkintertools 的 `Toplevel` 同 `Tk` 一样，不再赘述；
* tkinter.ttk 的样式无法对 tkintertools 的控件生效；
* 某些时候若产生了报错，将 tkintertools 中 `Canvas` 的参数 `expand` 设为 `False` 可能有助于解决问题；
* 混合使用时大部分不兼容的问题和报错都是窗口缩放产生的，将 `Tk` 或者 `Toplevel` 设为大小固定可能可以解决这个问题；

### 混合使用的示例

下面是一个简单的示例，其效果如下：

![png]()

<details><summary><b>点击查看源代码</b></summary>

```python
```

</details>
