
        
## 让你的JavaBean能处理RefXXX的引用关系

        PluginEnvirement.getInstance().resolveRefAnnotation(object);
        #注意：在启动阶段，这个调用完毕以后相关Ref不会立即生效，但是会在后续阶段专门对属性赋值。