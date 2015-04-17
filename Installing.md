![EMP](images/emp.png)
# Installing
## Atom 

Atom 官网提供了不同平台的安装包,你可以直接下载安装包安装（平台自适配）,Atom下载地址：

[Atom](https://atom.io/) `(Atom Version > v0.150.0)`

如果你想要定制自己的Atom，那么也可以通过自己编译源码，来获得对应的安装包。Atom 源码地址：

[atom/atom repository](https://github.com/atom/atom)

如果你是墙内人员,并且下载速度很慢, 那么推荐百度网盘:

 [Atom 百度网盘](http://yun.baidu.com/s/1qWmIkrE#path=%252Fatom%252F0.190)

## Emp Debugger 安装
1. 如果你已经安装完Atom,打开Atom并看到如下画面
![Tutorials_1](images/tutorial_1.png)

2. 打开Atom 的配置 界面, Mac系统通过：`Atom->Preferences...  cmd+, `来打开
![Tutorials_2](images/tutorial_2.png)

3. 点击`Setting`界面左侧的 **Packages** 按键,进入 APM包管理界面,在这里,你可以找到自己已经安装的Apm包,安装包的更新以及一些推荐的包
![Tutorials_3](images/tutorial_3.png)

4. 在包管理界面下，搜索安装包的框中 输入 `emp` ,一般出现的第一个包即为 `Emp Debugger`,点击`install` 來安装该插件,安装时间时网络情况而定,另因为`Emp Debugger` 依赖一些npm包,所以`Emp Debugger`安装完成之后,约莫几分钟之后才能使用
![Tutorials_4](images/tutorial_4.png)

5. 安装完 `Emp Debugger`之后,可以点击插件详情中的`Learn More` 來查看插件的wiki, 可以点击插件详情中的`Settings` 来查看插件的相关信息(也可以通过左侧边框中的 `Filter packages` 来查找已安装的插件)
![Tutorials_5](images/tutorial_5.png)

6. 在插件详情中可以看到插件相关的 快捷键信息 
![Tutorials_6](images/tutorial_6.png)

7. 在详情的底部,可以看到插件相关的打码补全片段关键字
![Tutorials_7](images/tutorial_7.png)

8. 到这 `Emp Debugger`的安装已经完成了,如果想要了解更多关于`Emp Debugger` 的信息，请关注`Emp Debugger`的wiki.

9. 安装后，如果进行erlang或者lua的开发，可以进入Atom Preferences，选择安装language-erlang和language-lua的package。

## 插件使用前的环境准备

### 插件使用
`Emp Debugger` 使用依赖环境：

1. Atom  这句是废话···
2. `Erlang` 因为Atom中的部分逻辑是基于`Erlang`实现的 ，所以如果想要是用完整功能，请安装[Erlang](http://www.erlang.org/download.html) (`Erlang version > R15B`)
3. Ewp + App：推荐使用安装过`ewp`的环境，但是不强制 （`win32` 无要求）
4. Android或者Ios的SDK+ 打开`Emp Debugger`调试功能的客户端安装包，但是不强制

推荐安装：

1. Nodejs: Atom使用`Nodejs` 开发,如果你使用的是源码编译安装,则需要安装 [NodeJs](http://www.nodejs.org/)
2. Coffee Script: Atom的插件基于`Coffee Script` 开发,如果你对插件开发感兴趣,可以安装完`NodeJs`之后通过如下命令安装:`npm install -g coffee-script`