# 环境搭建（3分钟）

## 设置父POM

在你的Maven工程 pom.xml中增加下面一段，设置父POM:
```
   <parent>
        <groupId>net.jplugin.pom</groupId>
        <artifactId>base</artifactId>
        <version>2.6.0-SNAPSHOT</version>
    </parent>
```
## 启动系统
```
    public static void main(){

        //让你的Plugin能被自动扫描检测
        PluginAutoDetect.addAutoDetectPackage("你代码的包的，比如com.youcompany");  

        //启动项目
        PluginApp.main(args);
    }
```


# 使用单例服务@BindService和@RefService标注（5分钟）

```
```
```
```

# 自定义扩展点（ExtensionPoint）和扩展（Extension）（10分钟）
## 自定义扩展点
## 使用@BindExtension

# 使用标注@DefineExtensionPoint定义扩展点（2分钟）

# 使用配置文件（5分钟）