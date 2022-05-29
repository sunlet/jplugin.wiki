# 学习前提

本教程假定你对Jplugin的开发环境搭建和运行已经有基本掌握，如果没掌握，请参照参照 [环境搭建与快速体验-创建HelloWord工程](%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA%E4%B8%8E%E5%BF%AB%E9%80%9F%E4%BD%93%E9%AA%8C#%E4%BD%93%E9%AA%8C%E4%B8%80%E5%88%9B%E5%BB%BAhelloword%E5%B7%A5%E7%A8%8B)

JPlugin相关的核心概念包括三个：插件、扩展点、扩展。这些核心概念导致JPlugin和Spring以及其他传统开发方式的不同，支撑JPlugin特殊的架构优势。这里简单说一下插件的概念，另外两个概念在其他文档说明。

关于插件 
 * 插件是组成JPlugin应用系统的单位，我们基于Jplugin开发应用就是要开发一些插件。其实，JPlugin-core、JPLugin-das、JPlugin-mvc本身也是一些列插件（Plugin）。 
 * 每一个插件由插件类和插件资源组成。插件类一般命名为Plugin.java，插件资源为Plugin.java所在的包以及子包所包含的所有代码。 插件资源往往提供一系列的扩展点和扩展，这些扩展点和扩展可以用编码的方式在Plugin.java当中说明，不过目前更常用的是用注解直接标注。
 * 系统启动时，Plugin.JAVA启动过程中会扫描插件资源，加载扩展和扩展点。系统启动过程会打印各个插件的启动日志。另外，我们也可以通过配置禁用一些插件，插件被禁用后，虽然系统classpath当中仍然有对应的资源类，其中的插件资源就不会被加载了。


# 核心概念
# 注解式开发
虽然Jplugin支持用纯编码方式开发，新版本推荐使用注解来使用JPlugin。注解具有低侵入性、便捷等优点。
JPlugin-core支持的注解包括基础注解、插件式开发注解、拦截器注解、高级注解。

* **基础注解**是开发中常用的注解，包括插件注册、服务开发、配置、日志等，掌握基础注解，就能够按照传统方式完成日常开发需求。
* **插件式开发注解**，这些注解体现JPlugin的核心能力，让开发者开发出易扩展、低耦合的系统。
* **拦截器注解**，支持快捷开发针对JPlugin Extension的AOP拦截开发。
* **特殊注解**。用以解决一些特殊需求。
本教程介绍基础注解，其他注解在 插件式设计与开发 另外介绍。

* 基础注解
  * @PluginAnnotation
  * @BindService
  * @RefService
  * @RefConfig
  * @RefLogger
* 特殊注解
  * @SetExtensionId
* 插件式开发注解
  * @BindExtension
  * @BindExtensionPoint
* 拦截器注解
  * @BindExtensionInterceptor
  * @SetExtensionPriority

# 插件标识注解@PluginAnnotation
我们一般编写一个Plugin.java类，用@PluginAnnotation注解告诉框架这是一个插件类。类文件Plugin.java是通常的命名，但也不是必须的。Plugin.JAVA必须继承AbstractPlugin类。
注意：插件的所有资源都要放在插件类的同级包或者下级包当中，否则对应的注解将不会被扫描到。

插件类一般有三个方法需要关注：
* **构造函数**——必须是无参构造函数，如果采用编码式开发，一般在构造函数当中添加插件的扩展、扩展点。基于注解开发的情况下，插件类的很多能力都被父类AbstractPlugin完成了。
* **init方法**——init方法用以实现插件的初始化。由于每一个扩展都可以实现net.jplugin.core.kernel.api.Initializable实现自己的初始化，所以这个init只在特殊的情况下需要实现。
* **getPriority方法**——通过这个方法告诉系统它的启动优先级，数字越小越早启动。系统内置的插件优先级都是小于0的，所以总是先启动。如果B插件扩展了A插件的扩展点，那么B插件一定要在A插件以后启动。对于同级别的插件，系统会根据扩展情况自动推导启动顺序，所以这个一般也不用设置。

好了，上面一堆废话其实更多是原理性介绍，目前编码时不需要涉及太多，下面贴一个Plugin.java的例子：

```
package jplugin.demo.helloworld;

import net.jplugin.core.kernel.api.AbstractPlugin;
import net.jplugin.core.kernel.api.PluginAnnotation;

@PluginAnnotation
public class Plugin extends AbstractPlugin {
    public Plugin(){

    }
    @Override
    public int getPrivority() {
        return 0;
    }

    @Override
    public void init() {
        System.out.println("My Plugin Initing........");
    }
}

```

# 单例服务的定义和使用 @Service@RefService
使用@BindService定义单例服务，这个单例服务可以通过RefService来引用，也可以通过ServiceFacotry.getService(...) 来获取。
## 简单使用
对于以下@BindService定义
```
@BindService
public class GreetService {
    public String getGreeting(String name){
        return "#################### Hello "+name;
    }
}

```
我们可以采用以下方式获得引用
```
    @RefService
    GreetService greetService;
```
也可以通过以下方式获得应用：
```
  greetService = ServiceFactory.getService(GreetService.class);
```
## 使用accessClass属性
如果BindService的类和RefService的类型不完全相同（一般会引用BindService的子类或接口），就需要设置BindService的accessClass属性。

以下将无法正确获得引用
```
    //定义接口
    public interface IGreetService{
        String getGreeting(String name);
    }

    //定义实现类，绑定服务
    @BindService
    public class GreetService implements IGreetService{
        @Override
        public String getGreeting(String name){
            return "Hello "+name;
        }
    }

    //!!!通过下面方法【获取不到】服务
    public class Class1 {
        void method1() {
            ServiceFactory.getService(IGreetService.class);
        }
    }

    //!!!通过下面方法也【获取不到】服务
    public class Class2 {
        @RefService
        IGreetService service;
    }
```
正确的做法如下：
```
  //定义接口
    public interface IGreetService{
        String getGreeting(String name);
    }

    //定义实现类，绑定服务，注意【accessClass】的使用
    @BindService(accessClass = IGreetService.class)
    public class GreetService implements IGreetService{
        @Override
        public String getGreeting(String name){
            return "Hello "+name;
        }
    }

    //通过下面方法【可以】获取到服务
    public class Class1 {
        void method1() {
            ServiceFactory.getService(IGreetService.class);
        }
    }

    //通过下面方法也【可以】获取到服务
    public class Class2 {
        @RefService
        IGreetService service;
    }
```


# 配置文件读取 @RefConfig

## 配置文件的存放路径和命名
配置文件需要存放在config目录当中，如果不了解config目录，请到【环境搭建与快速体验】一文中查看。
配置文件命名需要为： 组名.config.properties，比如user.config.properties配置文件保存所有用户的配置， db.config.properties 保存数据库配置，等等。
注意：XXX.config.properties，而不是XXX.perperties.

如果有配置文件config/user.config.properties 内容如下：
```
name=ZhangSan

```
引用方式有以下两种，
第一种，使用ConfigFactory
```
   import net.jplugin.core.config.api.ConfigFactory;
   public class Class1{
      ...

      void method1(){
         String name = ConfigFactory.getStringConfig("user.name");
      }
      ...
   }
```
第二种，使用RefConfig
```
    public class Class1{

       ...

       @RefConfig(path = "user.name")
       String userName;

       ...
    }

```
# 日志记录 @RefLogger

## 日志引用方式
用注解方式：
```
    import net.jplugin.core.log.api.RefLogger;

    public class ClassA{
       @RefLogger
       Logger logger;
    }
```
或者编码方式：
```
    import net.jplugin.core.log.api.LogFactory;
    
    public class ClassA{
       Logger logger = LogFactory.getLogger(ClassA.class);
    }
```
## log4j配置
放在 config/log4j.config.properties  (也可以叫log4j.properties)
默认配置文件如下，work-dir是可以使用的环境变量
```
log4j.rootLogger=ERROR, infoFile,stdout

log4j.appender.infoFile=org.apache.log4j.RollingFileAppender
log4j.appender.infoFile.file=${work-dir}/logs/app.elk.log
log4j.appender.infoFile.maxFileSize=20MB
log4j.appender.infoFile.maxBackupIndex=50
log4j.appender.infoFile.Threshold=info 
log4j.appender.infoFile.layout=org.apache.log4j.PatternLayout
log4j.appender.infoFile.layout.ConversionPattern=%d [%t] %m - %n

log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%d [%t] [%-5p] %m - [%c.%L] %n
```
