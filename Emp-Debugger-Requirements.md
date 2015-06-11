![EMP](https://github.com/jcrom/emp-debugger/blob/master/images/emp.png)
# Emp Debugger Requirements

## Tools
* Git,代码维护在github上需要安* 装git,并通过git来下载源码,如果你对于git 和github并不了解,请阅读 [Git Reference](http://git-scm.com/docs) 和[GitHubg Help](https://help.github.com/)
* Erlang, 需要安装不低于 R14版本的[Erlang ](http://www.erlang.org/download.html) （没有测试过高于Erlang R16B版本的兼容性）
* Atom, 下载Atom编辑器 [Atom](https://atom.io/)， 运行及插件开发环境：
   * Nodejs, 在安装Atom之前需要安装[NodeJs](http://www.nodejs.org/download/)，如果你对NodeJs不了解，可以参考 [NodeJsSchool](http://nodeschool.io/#workshoppers) 和 [NodeJs Api](http://nodejs.org/api/)
   * CoffeeScript,Atom插件推荐使用CoffeeScript 编写，CoffeeScript 相关参考，[A Cup of coffeeScript XD](http://coffeescript.org/) 或者 [中文咖啡 :)](http://coffee-script.org/)

* 推荐安装Atom插件 (Atom 中直接安装)：
   * `language-erlang`    erlang 代码着色及补全
   * `autocomplete-plus`  自动补全提示
   * `seti-ui`            自定义的主题，扁平化的版面，丰富的文件类型图标
   * `language-lua `      lua 代码着色
   * 其他... 太多了 ORZ····

## Atom 插件开发相关
### Atom 开发文档
   [Atom 开发教程](https://atom.io/docs/latest/)
### Atom 开发文档详解
如果你使用过Atom ，但是对Atom Package开发完全陌生，那么在这里详细介绍下开发需要的一些资料(描述下列资料时，Atom版本为0.140.0):
* [Customizing Atom](https://atom.io/docs/v0.140.0/customizing-atom) Personal Hack Atom的一些方法
* [Creating Packages](https://atom.io/docs/v0.140.0/creating-a-package) 如何创建一个Atom 插件包，以及Atom插件包的结构说明
* [Create Your First Package](https://atom.io/docs/v0.140.0/your-first-package)  创建你的第一个atom package
* [Theme Variables](https://atom.io/docs/v0.140.0/theme-variables) Atom theme 的样式说明
* [Publishing  a Package](https://atom.io/docs/v0.140.0/publishing-a-package#) 发布你的包到apm库
* [Atom Configuration  Api](https://atom.io/docs/v0.140.0/advanced/configuration) Atom 全局配置使用API
* [Atom view system](https://atom.io/docs/v0.140.0/advanced/view-system) Atom 的视图系统，页面编写必备知识
* [Atom API](https://atom.io/docs/api/v0.140.0/Atom#) Atom API 手册
* [Atom Source](https://github.com/atom) Atom 源码，以及功能包源码

## Debug The Atom Package

It would be tedious if you try your package through the `publish-update-run` cycle. So if you want to debug the package from local, it will be convenient to make a symbolic link form you code base to the atom packages' loading path, and the default path is `~/.atom/packages/`. For your sake, you should do `apm install` to install the dependencies, or you may find errors like https://discuss.atom.io/t/cannot-find-module-atom-space-pen-views/15691



   