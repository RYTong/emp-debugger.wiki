在 Atom 中添加了 Less 编译相关的功能支持.
如果需要使用该功能, 需要在 Less 文件的首行添加如下参数:

```
out (string):  less 编译的结果路径,一般为 Css 文件创建的路径
compress (bool): 压缩 Css 文件
```


## Example
less/test.less
```scss
// out: ../css/test.css, sourcemap: true, compress: true

@import (inline) "../../../css/atom_default_style.css";
@import "../../../css/atom_default_style.css";
```

基于以上方式, 当通过 ctrl-s 来保存编辑完的 Less 文件的时候, 会自动进行编译.

## 通过创建 Less 文件
1. 在左侧的文件树( File Tree View), 通过`右键->Emp->New Less File` 来创建新的Less 文件.
![Less_1](images/less_1.png)

2. 点击之后出现创建界面如下. 上边栏为需要创建的 Less 文件, 下边栏为 Less 编译的 Css 文件地址.(编译结果新创建 Css 文件.)
![Less_2](images/less_2.png)

3. 如果你需要在当前 Less 中引入更多的文件, 你可以点击界面下方的 `Add a Less`按键,然后通过选择之后,该文件即可通过`@import` 的方式引入该文件.

![Less_4](images/less_4.png)

4. 之后在该文件通过`Ctrl-s` 来编译该 Less 文件.
![Less_5](images/less_5.png)

5. 通过在该文件添加 Css 样式, 然后编译, 编译的结果即可出现在编译之后的文件中.如下图所示.
![Less_6](images/less_6.png)
![Less_6](images/less_7.png)

6. 同时,你也可以编译所有Less 文件. 通过在文本编辑区域`右键->Emp->Compile All Less`, 来编译所有的 Less 文件.
![Less_8](images/less_8.png)

7. 编译完所有结果如下图.

![Less_9](images/less_9.png)
