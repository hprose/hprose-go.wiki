# 概述

Hprose 定义了一个 ServiceEvent 接口。

```go
type ServiceEvent interface{}
```

这是一个空接口，但是你可以在实现中添加下面一些事件方法：

* `OnBeforeInvoke`
* `OnAfterInvoke`
* `OnSendError`

以上三个事件所有的 Hprose 服务器都支持。

* `OnSendHeader`

这个事件仅 HTTP 和 FastHTTP 服务器支持，但它们的参数不一样。

* `OnAccept`
* `OnClose`

这两个事件 TCP 和 Unix Socket 服务器支持。

下面来分别介绍一下这些事件。

# OnBeforeInvoke 事件

```go
type beforeInvokeEvent interface {
	OnBeforeInvoke(name string, args []reflect.Value, byref bool, context Context)
}

type beforeInvokeEvent2 interface {
	OnBeforeInvoke(name string, args []reflect.Value, byref bool, context Context) error
}
```

`OnBeforeInvoke` 事件被定义在上面两个接口中，因为 go 语言特殊的隐式接口，因此在这里把这两个事件接口定义为私有的。你可以实现其中任意一个（但不要两个都实现）。

该事件在调用执行前触发。

参数 `name` 是服务器函数/方法名。

参数 `args` 是调用的参数数组。

参数 `byref` 表示是否是引用参数传递。

参数 `context` 是该调用的上下文参数，这个在 [[ Hprose 过滤器]] 一章中我们已经见识过了。

如果在该事件中发生 panic，或者返回非 `nil` 的 `error` 结果，则不再执行服务函数/方法，同时跳过下面的 `OnAfterInvoke` 事件，直接进入 `OnSendError` 事件。

