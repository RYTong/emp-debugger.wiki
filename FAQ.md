![EMP](https://github.com/jcrom/emp-debugger/blob/master/images/emp.png)
# emp-debugger

## FAQ

1. 安装emp-debugger后，为便于进行emp开发，请安装以下包：
  1. lua开发：language-lua
  2. erlang开发：language-erlang

2. 发生错误时可能有错误提示，例如进入Debugger时出现错误信息对话框，也可能没有错误提示，例如启动app时app自动关闭。当发生这种情况的时候，请使用Alt+Cmd+i进入开发工具（Developer Tools），在菜单框中选择Console，这里会显示命令行级别的输出。如果错误的原因是调用外部系统，那么命令行输出会告诉我们原因。

3. 推荐的插件组合:
  1. lua开发：language-lua
  2. erlang开发：language-erlang
  3. 自动补全: autocomplete-plus
  4. emacs快捷键组合: [[atomic-emacs|https://atom.io/packages/atomic-emacs]]
  5. vim快捷键组合:[[vim-mode|https://atom.io/packages/vim-mode]]
  6. 代码小地图:[[minimap|https://atom.io/packages/minimap]]
  7. 扁平化的界面主题: [[seti-ui|https://atom.io/themes/seti-ui]]
  8. 定制的语法颜色: [[seti-syntax|https://atom.io/themes/seti-syntax]]
  9. 颜色实时查看: [[color-picker|https://atom.io/packages/color-picker]]
  10. 语法检测: 可以了解 [[Linter|https://atom.io/packages/linter]] 或者 [[atom-lint|https://atom.io/packages/atom-lint]]

4. 如果遇到什么bug造成插件无法正常运转,或者见面错误,请重载Atom. 方法为:菜单下: View->Reload 

   或者快捷键:Mac: `ctrl-alt-cmd-l`, Windows,Linux:`ctrl-alt-r`

5. 为什么我的页面中lua没有语法着色?
有以下解决方案:
  1. 手动选择.点击右下角的语法类型,选择`Emp View` 即可. 也可以通过目录选择: Edit->Select Grammar. 之后选择`Emp View` 即可.
  2. 在Setting中,停止`language-html` 语法包也可以.

6. 为什么 `复制` Lua 代码段, 再` 粘贴 `的时候,格式会变乱?

这是因为 Atom 的 Editor 设置中打开了 `Auto Indent On Paste` ,复制时自动缩进功能, 关掉该选项即可.如下图:

![img](https://github.com/jcrom/emp-debugger/blob/master/images/emp.png)
  