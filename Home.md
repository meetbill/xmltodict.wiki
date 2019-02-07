Python 对 XML 的解析

常见的 XML 编程接口有 DOM 和 SAX，这两种接口处理 XML 文件的方式不同，当然使用场合也不同。

Python 有三种方法解析 XML，SAX，DOM，以及 ElementTree:
> * 1.SAX (simple API for XML )
>   * Python 标准库包含 SAX 解析器，SAX 用事件驱动模型，通过在解析XML的过程中触发一个个的事件并调用用户定义的回调函数来处理XML文件。
> * 2.DOM(Document Object Model)
>   * 将 XML 数据在内存中解析成一个树，通过对树的操作来操作XML。
> * 3.ElementTree(元素树)
>   * ElementTree就像一个轻量级的DOM，具有方便友好的API。代码可用性好，速度快，消耗内存少。

注：因DOM需要将XML数据映射到内存中的树，一是比较慢，二是比较耗内存，而SAX流式读取XML文件，比较快，占用内存少，但需要用户实现回调函数（handler）。

SAX 是一种基于事件驱动的 API。
利用SAX解析XML文档牵涉到两个部分: 解析器和事件处理器。

> * 解析器负责读取XML文档，并向事件处理器发送事件，如元素开始跟元素结束事件。
> * 事件处理器则负责对事件作出响应，对传递的XML数据进行处理。
>   * 1、对大型文件进行处理；
>   * 2、只需要文件的部分内容，或者只需从文件中得到特定信息。
>   * 3、想建立自己的对象模型的时候。

SAX解析XML速度快、占用内存小。我们只需要关注三个事件：start_element、end_element、char_data。如：当SAX在解析一个节点时<li><a href="/python">Python</a></li> 会产生三个事件： 
> * 1 start_element事件，分别读取<li>、<a href="/python"> 
> * 2 end_element事件，分别读取</a>、</li> 
> * 3 char_data事件、读取Python