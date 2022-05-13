有时候我们希望在JPlugin扩展实例上增加方法级的标注支持，比如对方法加锁@Lock。 这类需求可以通过Extension拦截器来实现ExtensionInterceptor。

假如你想增加标注@Lock

步骤一：先写一个@Lock的标注类，这步省略了

步骤二：注册一个拦截器扩展，可以在Plugin.java构造函数加入

    public class Plugin{
       public Plugin(){ 
            try{
               getYourLock();
               ExtensionKernelHelper.addExtensionInterceptorExtension(this, LockIncept.class,null,EP_SERVICE,null,null , Lock.class);
            }finally{
               releaseYourLock();
            }
            //xxxxxxx
       }
    }
步骤三：步骤二当中LockIncept的实现代码

public class LockInceptextends AbstractExtensionInterceptor {
 
    @Override
    protected Object execute(FilterChain fc, ExtensionInterceptorContext ctx) throws Throwable {
       //拦截方法的操作可以从ctx当中获取到当前执行的方法等上下文信息
       return fc.next(ctx)
    }
}




