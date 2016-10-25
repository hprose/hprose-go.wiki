# 简介

有时候，我们可能会希望在远程过程调用中对通讯的一些细节有更多的控制，比如对传输中的数据进行加密、压缩、签名、跟踪、协议转换等等，但是又希望这些工作能够跟服务函数/方法本身可以解耦。这个时候，Hprose 过滤器就是一个不错的选择。

Hprose 过滤器是一个接口，它有两个方法：

```go
type Filter interface {
	InputFilter(data []byte, context Context) []byte
	OutputFilter(data []byte, context Context) []byte
}
```

其中 `InputFilter` 的作用是对输入数据进行处理，`OutputFilter` 的作用是对输出数据进行处理。

`data` 参数就是输入输出数据，返回值表示已经处理过的数据，如果你不打算对数据进行修改，你可以直接将 `data` 参数作为返回值返回。

`context` 参数是调用的上下文对象，它用来在客户端或服务器端的整个调用流程中前后传递数据，有一点需要注意，客户端的 `context` 数据并不会传给服务器端的 `context`，客户端和服务器端的 `context` 是独立的。

# 执行顺序

不论是客户端，还是服务器，都可以添加多个过滤器。假设我们按照添加的顺序把它们叫做 `filter1`, `filter2`, ... `filterN`。那么它们的执行顺序是这样的。

## 在客户端的执行顺序

```
+------------------- OutputFilter -------------------+
| +-------+      +-------+                 +-------+ |
| |filter1|----->|filter2|-----> ... ----->|filterN| |---------+
| +-------+      +-------+                 +-------+ |         v
+----------------------------------------------------+ +---------------+
                                                       | Hprose Server |
+-------------------- InputFilter -------------------+ +---------------+
| +-------+      +-------+                 +-------+ |         |
| |filter1|<-----|filter2|<----- ... <-----|filterN| |<--------+
| +-------+      +-------+                 +-------+ |
+----------------------------------------------------+
```

## 在服务器端的执行顺序

```
                  +-------------------- InputFilter -------------------+
                  | +-------+                 +-------+      +-------+ |
        +-------->| |filterN|-----> ... ----->|filter2|----->|filter1| |
        |         | +-------+                 +-------+      +-------+ |
+---------------+ +----------------------------------------------------+
| Hprose Client |                                                     
+---------------+ +------------------- OutputFilter -------------------+
        ^         | +-------+                 +-------+      +-------+ |
        +---------| |filterN|<----- ... <-----|filter2|<-----|filter1| |
                  | +-------+                 +-------+      +-------+ |
                  +----------------------------------------------------+
```

# API 介绍

关于 Filter 的 API 有下面几个：

```go
Filter() Filter
NumFilter() int
FilterByIndex(index int) Filter
SetFilter(filter ...Filter) Client | Service
AddFilter(filter ...Filter) Client | Service
RemoveFilterByIndex(index int) Client | Service
RemoveFilter(filter ...Filter) Client | Service
```

上面几个 API 中，客户端和服务器相同，返回值标为 `Client | Service` 是指客户端和服务器端返回值不同，客户端返回的是 `Client`，服务器端返回的是 `Service`，目的是为了可以实现链式调用。

## Filter 方法

用来返回当前设置的 Filter，如果设置有多个，只返回第一个。

## NumFilter 方法

返回当前客户端或服务器上设置的 Filter 的数量。

## FilterByIndex 方法

返回 `index` 指定的 Filter。Filter 是按照添加顺序存放的。

## SetFilter 方法

设置一个或多个 Filter，通过 `SetFilter` 方法设置会清空之前的设置。

## AddFilter 方法

在已有的 Filter 后面增加一个或多个 Filter。

## RemoveFilterByIndex 方法

删除 `index` 指定的 Filter，删除之后，后面的会往前移动。

## RemoveFilter 方法

删除跟 `filter` 参数相等的 Filter，删除之后，后面的会往前移动。

接下来，我们看看使用 Filter 都能具体做些什么。下面这几个例子都是最简单的，看懂之后，你可以充分发挥你的才能写出各种功能强大的基于 Filter 的 Hprose 插件来。

# 跟踪调试

有时候我们在调试过程中，可能会需要查看输入输出数据。用抓包工具抓取数据当然是一个办法，但是使用过滤器可以更方便更直接的显示出输入输出数据。

**log_filter.go**
```go
package main

import (
	"fmt"

	"github.com/hprose/hprose-golang/rpc"
)

type LogFilter struct {
	Prompt string
}

func (lf LogFilter) InputFilter(data []byte, context rpc.Context) []byte {
	fmt.Printf("%v: %s\r\n", lf.Prompt, data)
	return data
}

func (lf LogFilter) OutputFilter(data []byte, context rpc.Context) []byte {
	fmt.Printf("%v: %s\r\n", lf.Prompt, data)
	return data
}
```

**main.go**
```go
package main

import "github.com/hprose/hprose-golang/rpc"

func hello(name string) string {
	return "Hello " + name + "!"
}

// HelloService is ...
type HelloService struct {
	Hello func(string) (string, error)
}

func main() {
	server := rpc.NewTCPServer("")
	server.AddFunction("hello", hello).AddFilter(LogFilter{"Server"})
	server.Handle()
	client := rpc.NewClient(server.URI())
	client.AddFilter(LogFilter{"Client"})
	var helloService *HelloService
	client.UseService(&helloService)
	helloService.Hello("World")
	client.Close()
	server.Close()
}
```

然后在命令行中运行：

```
go run main.go log_filter.go
```

当然你也可以编译之后再执行。

之后，你会看到运行结果：

>
```
Client: Cs5"Hello"a1{s5"World"}z
Server: Cs5"Hello"a1{s5"World"}z
Server: Rs12"Hello World!"z
Client: Rs12"Hello World!"z
```
>

通过上面的输出，我们就可以清楚的看到 hprose 服务器和客户端之间是如何通讯的了。

