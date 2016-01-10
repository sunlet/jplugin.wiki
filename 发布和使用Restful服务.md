##Resutful服务说明
	Restful服务发布机制可以把一个Java类或方法发布为服务，进行跨平台的调用。
##Restful服务的发布
	加入有一个加法计算的类如下，注意需要增加@Para的标记，否则默认为arg0,arg1，……
    public class AddService {
	public String add(@Para(name="a") int a, @Para(name="b") int b){
		return a-b +"";
	}
    }

在Plugin类的构造函数中加入下面代码，将把整个类的所有方法都发布为Restful服务

    ExtensionWebHelper.addRestMethodExtension(this, "/addRest", AddService.class);


在Plugin类的构造函数中加入下面代码，将只把add方法发布为Restful服务，其他方法不发布

    ExtensionWebHelper.addRestMethodExtension(this, "/addRest", AddService.class,”add”);

##Restful服务调用地址和参数

调用的URL地址，上面例子中发布的Add服务调用的URL地址为 http://..../addRest/add.do

传入参数规则：每一个参数对应一个http的参数名称，如果是简单类型，直接传值。如果是复杂类型，请把参数值序列化为JSON字符串。
比如上面的服务可以使用 http://xxx/addRest/add.do?a=1&b=2 调用。

返回值结构
返回值为json结构如下：

{success:true,"code":0,"message":null,"content":{"return":"1"}}

* 其中success=true表示成功，否则表示失败。
* 档success=false时，code表示错误代码。
* 如果不成功message域保存错误描述。
* 如果成功content/return域保存返回结果。

##在Rest方法实现中如何控制各个返回的JSON属性
可以在Restfule方法的实现中用RestMethodState类来控制rest返回的固定属性（success、code、msg）：
* 设置是否成功：RestMethodState. setSuccess()
* 设置返回编码（错误码）：RestMethodState. setCode()
* 设置错误信息：RestMethodState. setMessage()

复杂类型处理规则
对于复杂类型的参数或者返回值，都会序列化为标准的Json进行传递。比如 {name:”zhangsan”,age:1}