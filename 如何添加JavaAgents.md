## 关于LowIQ

不是让你解压, 是直接让你把jar放进去

## 方法(next-gen)

1. 打开%userprofile%/.cubewhy/lunarcn/javaagents
2. 在这个文件夹里边添加JavaAgents即可(jar拓展名)
3. 如果你想修改参数, 可以打开`config.json` (位于配置文件文件夹根目录) 然后修改`java-agent`这个键值, 格式为`"agent_name": "args"'`

## 方法(旧版本)

> 不是Forge/Fabric Mod!

1. 打开./resources/javaagents文件夹
2. 把jar放到里边
3. 启动游戏
4. 如果有一个弹窗(v2.11.2-fix16+)提示javaagent添加成功, 可以去修改参数, 然后点击确定启动游戏即可