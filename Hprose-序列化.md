# 概述

Hprose 提供了一套自己的[序列化格式](https://github.com/hprose/hprose/blob/master/spec_zh_CN.mediawiki#序列化格式)用来实现高效的跨语言跨平台的数据存储和交换。

这些操作定义在 github.com/hprose/hprose-golang/io 包中。其中包括了一些常量，结构体和函数。

其中 io 包中的常量定义了 hprose 序列化和 hprose RPC 通讯协议的标记。这里就不做详细介绍了。

下面我们先从结构体讲起。