# 环境搭建

本教程假定你对Jplugin的开发环境搭建和运行已经有基本掌握，如果没掌握，请参照参照 [环境搭建与快速体验-创建HelloWord工程](%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA%E4%B8%8E%E5%BF%AB%E9%80%9F%E4%BD%93%E9%AA%8C#%E4%BD%93%E9%AA%8C%E4%B8%80%E5%88%9B%E5%BB%BAhelloword%E5%B7%A5%E7%A8%8B)

# 注解式开发
虽然Jplugin支持用纯编码方式开发，新版本推荐使用注解来使用JPlugin。注解具有低侵入性、便捷等优点。
JPlugin-core支持的注解包括基础注解、插件式开发注解、拦截器注解、高级注解。

基础注解是开发中常用的注解，包括插件注册、服务开发、配置、日志等，掌握基础注解，就能够按照传统方式完成日常开发需求。

插件式开发注解，这些注解体现JPlugin的核心能力，让开发者开发出易扩展、低耦合的系统。

拦截器注解，支持快捷开发针对JPlugin Extension的AOP拦截开发。

高级注解。用以解决一些特殊需求。

* 基础注解
  * @PluginAnnotation
  * @BindService
  * @RefService
  * @RefConfig
  * @RefLogger
* 插件式开发注解
  * @BindExtension
  * @BindExtensionPoint
* 拦截器注解
  * @BindExtensionInterceptor
  * @SetExtensionPriority
* 高级注解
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