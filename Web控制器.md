
Web控制器提供一个类作为Web请求的源。JPlugin提供两种格式的Web控制器，基础Web控制器和扩展Web控制器。

##基础Web控制器

基础Web控制器不需要继承任何父类，但是每个方法都需要传入HttpServletRequest和HttpServletResponse对象作为参数。下例支持 http://xxxxx/custbasic.do 访问：

    Plugin.java这样写：
    public class Plugin extends AbstractPlugin{
	public Plugin(){
			ExtensionWebHelper.addWebControllerExtension(this, "/custbasic", CustomerControllerBasic.class);
	}
	public void init() {
	}
	@Override
	public int getPrivority() {
		return 0;
	}
    }

    CustomerControllerBasic.java：
    public class CustomerControllerBasic {
	public void list(HttpServletRequest req,HttpServletResponse res) {
       。。。。。。
	}
    }

##扩展Web控制器

扩展Web控制器需要继承AbstractExController父类，每个方法都不需要参数。下例支持 http://xxxxx/list.do 访问：

    Plugin.java这样写：
    public class Plugin extends AbstractPlugin{
	public Plugin(){
            ExtensionWebHelper.addWebExControllerExtension(this, "/cust", CustomerController.class);
	}
	public void init() {
	}
	@Override
	public int getPrivority() {
		return 0;
	}
    }

    CustomerControllerBasic.java：
    public class CustomerControllerBasic extends AbstractExController{
	
	public void list() {
         //可以调用getParam, getAttr,setAttr等父类方法
         //可以调用renderJsp、renderJson等方法
	}
    }
##Web控制器中的事物控制

 @Rule(methodType=TxType.REQUIRED)标记，可以让对应的方法之处事物控制，并对该方法启用业务规则的日志记录。
    
       例如：下面的方法插入两条记录要么同时成功，要么同时失败。
    	@Rule(methodType=TxType.REQUIRED)
	public void approve(@Para(name = "appCode") String appCode, @Para(name = "result") String result) {
           插入第一条记录。。。
           插入第二条记录
	}

 @Rule  标记，可以让对应的方法启用日志记录，但是不会启用事物控制。
 