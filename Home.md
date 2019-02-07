Python 对 XML 的解析


<!-- vim-markdown-toc GFM -->

* [1 解析 XML 的三种方法](#1-解析-xml-的三种方法)
* [2 使用 SAX 解析 XML](#2-使用-sax-解析-xml)

<!-- vim-markdown-toc -->

## 1 解析 XML 的三种方法
常见的 XML 编程接口有 DOM 和 SAX，这两种接口处理 XML 文件的方式不同，当然使用场合也不同。

Python 有三种方法解析 XML，SAX，DOM，以及 ElementTree:
> * 1.SAX (simple API for XML )
>   * Python 标准库包含 SAX 解析器，SAX 用事件驱动模型，通过在解析 XML 的过程中触发一个个的事件并调用用户定义的回调函数来处理 XML 文件。
> * 2.DOM(Document Object Model)
>   * 将 XML 数据在内存中解析成一个树，通过对树的操作来操作 XML。
> * 3.ElementTree（元素树）
>   * ElementTree 就像一个轻量级的 DOM，具有方便友好的 API。代码可用性好，速度快，消耗内存少。

注：因 DOM 需要将 XML 数据映射到内存中的树，一是比较慢，二是比较耗内存，而 SAX 流式读取 XML 文件，比较快，占用内存少，但需要用户实现回调函数（handler）。

## 2 使用 SAX 解析 XML

SAX 是一种基于事件驱动的 API。
利用 SAX 解析 XML 文档牵涉到两个部分：解析器和事件处理器。

> * 解析器负责读取 XML 文档，并向事件处理器发送事件，如元素开始跟元素结束事件。
> * 事件处理器则负责对事件作出响应，对传递的 XML 数据进行处理。
>   * 1、对大型文件进行处理；
>   * 2、只需要文件的部分内容，或者只需从文件中得到特定信息。
>   * 3、想建立自己的对象模型的时候。

SAX 解析 XML 时只需要关注三个事件：start_element、end_element、char_data。如：当 SAX 在解析一个节点时
```
<li><a href="/python">Python</a></li>
```
会产生三个事件：
> * 1 start_element 事件，分别读取`<li>、<a href="/python">`
> * 2 end_element 事件，分别读取`</a>、</li>`
> * 3 char_data 事件、读取 Python
例如
```
from xml.parsers.expat import ParserCreate

class DefaultSaxHandler(object):
    def start_element(self, name, attrs):
        print('sax:start_element: %s, attrs: %s' % (name, str(attrs)))

    def end_element(self, name):
        print('sax:end_element: %s' % name)

    def char_data(self, text):
        print('sax:char_data: %s' % text)

xml = r'''<?xml version="1.0"?>
<ol>
    <li><a href="/python">Python</a></li>
    <li><a href="/ruby">Ruby</a></li>
</ol>
'''

handler = DefaultSaxHandler()
parser = ParserCreate()
parser.StartElementHandler = handler.start_element
parser.EndElementHandler = handler.end_element
parser.CharacterDataHandler = handler.char_data
parser.Parse(xml)
```