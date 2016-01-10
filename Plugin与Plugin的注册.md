##Plugin类及其作用

在JPlugin项目中，理论上所有代码都被分到不同的Plugin当中，在实际使用中，一个Plugin一般为Eclipse中一个Java项目。

每一个Plugin必须包含一个Plugin主类，该类继承自AbstractPlugin父类。Plugin主类为该Plugin在软件体系中的实际标识，在主类注册该Plugin的扩展点、扩展，提供该Plugin的优先级。

##系统级Plugin和用户级Plugin
Plugin分两类：系统级Plugin、用户级Plugin。系统级Plugin为框架本身提供的Plugin。用户级Plugin为在应用中开发的Plugin。

##系统级别Plugin的注册和加载
系统级Plugin无需注册，系统启动时自动加载。系统级Plugin的优先级都小于0（负数），所以一般会优先加载。

##用户级Plugin的注册和加载

用户级Plugin需要在WEB-INF/classes/config/plugin.cfg文件中进行注册，这个文件中可以注册一个或者多个类，每一行代表一个类名称。比如：
	
    com.hello.HelloPlugin
