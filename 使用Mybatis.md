##服务的配置和获取
首先要在Plugin类的构造函数中注册Mybatis的Mapper扩展：
				ExtensionMybatisDasHelper.addMappingExtension(this,ICustomerMapper.class);
然后，可以在需要的地方获取到Mybatis服务。
	IMybatisService s = ServiceFactory.getService(IMybatisService.class);
##服务的使用
	有两种方法使用Mybatis服务，我们更推荐使用方法2.
###方法1：
可以通过openSession方法获取到Mybatis的SqlSession对象。使用这种方法，切记需要在用完以后关闭SqlSession。
	IMybatisService s = ServiceFactory.getService(IMybatisService.class);
	SqlSession sess = s.openSession();

###方法2：
使用操作Mapper对象的模板方法，这样就不需要关闭SqlSession了。
	IMybatisService s = ServiceFactory.getService(IMybatisService.class);
	s.runWithMapper(ICustomerMapper.class,new IMapperHandler<ICustomerMapper>() {
			public void run(ICustomerMapper mapper) {
				long custId = mapper.add(name, address);
			}
		});
如果需要得到mapper中方法的返回值，可以这样写：
     IMybatisService s=ServiceFactory.getService(IMybatisService.class);

     List list = s.returnWithMapper(ICustomerMapper.class, new IMapperHandlerForReturn<ICustomerMapper, List>() {
			public List fetchResult(ICustomerMapper mapper) {
				return mapper.listAll();
			}
		});
