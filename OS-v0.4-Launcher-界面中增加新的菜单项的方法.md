### 菜单项的格式有两种 
 
* 直接的.sh文件
* 包括了与文件夹同名的.sh的文件夹

如 `HelloWorld/HelloWorld.sh`  只要符合这种命名规则的文件夹，launcher会自动识别为一个可启动的菜单项并且在**Reload UI**之后显示出来

在 `HelloWorld/HelloWorld.sh` 的目录名前还可以加上 `排序数字_` 

如  `99_HelloWorld/HelloWorld.sh` 

当 `HelloWorld/HelloWorld.sh` 出现时，`Launcher`在执行 其 `HelloWorld.sh`时，会首先 切换到 **HelloWorld** 目录，所以
**HelloWorld.sh**中的当前工作目录就是 它的当前目录 **HelloWorld**

所有的菜单项在 v0.4的os image中，都放在 GameShell的 **/home/cpi/apps/Menu**下,`Reload UI` 之后就能显示

运行之后使用
> cat /tmp/x.log  

命令可以准确实时的看到 脚本 执行的任何 STDOUT的输出，便于调试


### .sh格式
传统bash脚本都可以
```
#!/bin/bash

echo "Hi"
```
