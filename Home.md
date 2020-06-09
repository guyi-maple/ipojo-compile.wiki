
此工具为[ipojo](https://github.com/guyi-maple/ipojo)的编译支持，实现ipojo中定义的各种接口及功能。

# 使用

### maven配置

子项目 [compile-maven-plugin](https://github.com/guyi-maple/ipojo-compile/tree/master/compile-maven-plugin) 为Maven插件。

要使用此插件编译项目，请将packing设置为 ipojo-bundle

``` xml
<packing>ipojo-bundle</packing>
```

### 编译配置文件 ipojo.compile

ipojo.compile是必须的，它可以放在项目的resources目录下，也可以放在项目的根目录下，其格式为JSON。

其中package，name字段为必填字段。

配置项列表及含义，参见[编译配置项列表](https://github.com/guyi-maple/ipojo-compile/tree/master/compile-maven-plugin)

``` json
{
    "name": "test-bundle",
    "package": "top.guyi.ipojo.test"
}
```

### IDEA

如果你使用IDEA作为开发工具，使用IDEA插件[ipojo-idea-plugin](https://github.com/guyi-maple/ipojo-compile/tree/master/compile-maven-plugin) 可以在配置ipojo.compile时获得更好的体验


