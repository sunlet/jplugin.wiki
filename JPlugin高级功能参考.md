# Plugin.java的更多高级说明

## 生命周期方法
可以再在Plugin生命周期插入一些行为，以下方法越靠前越早执行：
* prepare，用以在所有的插件实例化以前做一些事情，这个必须是static无参，如果多个插件类都实现了这个方法，执行顺序由@PluginAnnotation的prepareSeq属性来设置。
* afterPluginsContruct，Plugin构造后执行。
* afterPluginsLoad，Plugin加载后执行。
* onCreateServices，Plugin创建服务。
* afterWire，扩展和扩展点连接后执行。
* onDestroy，系统完成时触发，一般无需实现，特殊情况才用。
## 设置是否自动扫描插件资源中的注解
实现方法searchClazzForExtension，这个方法默认返回true，如果想不扫描，就用：
```
	public boolean searchClazzForExtension() {
		return false;
	}
```
## 编码式添加扩展和扩展点
在Plugin.java构造函数中调用addExtension ,addExtensionPoint方法。
# BindService RefService 的本质
## @BindService的本质
在运行时会定义一个EP_SERVICE扩展点上的扩展,这个扩展的Name是 以accessClass属性指定的类的全名称。
## RefService的本质
在运行时RefService会用RefService所注解的属性的类型的全名称去查找EP_SERVICE下面的的对应名称的扩展。