![EMP](https://github.com/jcrom/emp-debugger/blob/master/images/emp.png)
# Emp Debugger Package Change Log
## Version 0.4.0
#### Channel 操作
1. 添加`channel` 的添加，删除，修改操作
2. 目前`channel` 的 `entry type`只支持 `channel_adapter` 类型，并且可根据配置生成辅助文件
3. 添加`collection` 的添加，删除，修改操作
4. 如果未启动app，则对于`channel`的修改后，需要手动导入`channel.conf `配置
5. 在启动qpp（通过插件启动）的情况下，对于`channel`和`collection`的修改，会即时同步到app中

#### App 操作
1. 添加App 创建向导
2. 可以通过控制页面`(ctrl+alt+s)` 下的`Emp App` 选项下 的 `Create A Emp App(Button)` 來打开向导 
3. App 创建向导中可以设置 `App Name`， `App Path`， `Ewp Path`
4. 创建App 时，若 `App Path`的base name 是`App Name` 则不单独为App 创建目录，若果不是，则创建名位`App Name`的目录
5. `Ewp Path` 默认为 `/usr/local/lib/ewp`， 建议配置，如果置空则需要手动修改`configure,iewp,yaws.conf` 文件

## Version 0.3.0
### 交互式调试工具
1. 可以通过控制页面`(ctrl+alt+s)` 打开中控平台
2. 中控平台中可以配置交互服务的启动参数，可以控制交互服务的启停
3. 添加上送报文、下行报文展示、下行脚本展示的 界面、按键以及快捷键
4. 添加日志的展现界面，并添加日志的清除、暂停和停止等功能，可以为日志选取不同的颜色:)