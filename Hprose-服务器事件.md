Hprose 服务器端提供了几个事件，它们分别是：

* OnBeforeInvoke
* OnAfterInvoke
* OnSendError

以上三个事件所有的 Hprose 服务器都支持。

* OnSendHeader

这个事件仅 HTTP 和 FastHTTP 服务器支持，但它们的参数不一样。

