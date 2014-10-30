![EMP](https://github.com/jcrom/emp-debugger/blob/master/images/emp.png)
# Feature

## Debugger
### New Emp Debugger Wizard (`Linux` `Mac` `Win32`)
通过 `ctrl+alt+s` 呼出`Emp Debugger` 向导界面 


## App Management
### App 操作管理 (`Linux` `Mac` )
在 Debugger 向导界面中，添加App管理界面。添加如下功能：
* App 配置 
* App 编译 
* App 启动 
* App 暂停 
* App运行时操作：
   * Channel 导入
   * 运行时编译App
   * 运行时Erl 交互

### App 创建向导 (`Linux` `Mac` `Win32`)
在App管理界面中，通过 `Create A Emp App` 來呼出App创建向导，通过向导，可以容易的创建一个标准V5.3 版本的`Emp App`.

### Channel 管理向导 (`Linux` `Mac` `Win32`)
在App管理界面中，通过 `Show Channel` 來呼出`Channel` 管理向导，该想到提供的功能点：
* `Channel`和`Collection`的展示   
* `Channel`的添加、编辑、删除
* `Collection`的添加、编辑、删除
* `Channel` 操作时的辅助代码生成，包括`Erlang文件`、`页面模板`、`Conf文件中的配置`、`模拟数据模板`

## EMP 模板实时调试插件

emp-debugger 是一个基于socket协议的简单的协调服务器，它主要用于从Client端 下行报文，以及
从本地文件上行报文。

## Basics
### 启动Debugger 服务

在使用emp-debugger 交互功能之前，需要启动emp-debugger 的socket server , 可以通过
`ctrl-alt-s` 来呼出 debugger的中控台，然后可以根据需求来设置对应的服务器
Host 和Port。

在默认情况下，Host 为 `All` 包括`Ip`和`localhost`,Port为7003.

设置完成直通通过start server 按钮来启动服务。

### 显示可用的下行报文

通过 `ctrl-alt-e` 来调出可用下行报文的面板，选中需要编辑的页面，可以打开并编码页面内容。


### 显示可用的下行脚本

因为页面中有引用`Lua`脚本, 所以在交互时，Client 会发送脚本内容，可以通过`ctrl-alt-u` 來
查看可用的下行脚本。

### 上送编辑报文和脚本

通过 `ctrl-alt-d` 來上送当前编辑页面内的报文，如果上送报文为页面文件，请注意文件后缀需要为`xhtml`，
如果上送报文为脚本文件，请注意文件后缀需要为`lua`,如果是编辑中的下行报文，则可以直接上送。

### 日志显示
我们可以通过在控制面板中打开日志显示界面，来查看交互的日志内容。