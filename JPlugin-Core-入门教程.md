# 环境搭建

本教程假定你对Jplugin的开发环境搭建和运行已经有基本掌握，如果没掌握，请参照参照 [环境搭建与快速体验-创建HelloWord工程](%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA%E4%B8%8E%E5%BF%AB%E9%80%9F%E4%BD%93%E9%AA%8C#%E4%BD%93%E9%AA%8C%E4%B8%80%E5%88%9B%E5%BB%BAhelloword%E5%B7%A5%E7%A8%8B)

# 注解式开发
虽然Jplugin支持用纯编码方式开发，新版本推荐使用注解来使用JPlugin。注解具有低侵入性、便捷等优点。
JPlugin-core支持的注解：
* 基础注解
  * @PluginAnnotation
  * @BindService
  * @RefService
  * @RefConfig
  * @RefLogger
* 自定义扩展点注解
  * @BindExtension
  * @BindExtensionPoint
* 拦截器注解
  * @BindExtensionInterceptor
* 高级注解
  * @SetExtensionPriority
  * @SetExtensionId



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