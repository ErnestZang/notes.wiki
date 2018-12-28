#### aop是什么
aop:面向切面编程
1. 是编程范式，不是编程语言
2. 解决特定问题，而不是所有问题
3. 是oop的补充，而不是替代

#### aop的设计初衷
- don't repeat yourself
- Separation of concert

#### aop的应用场景
- 权限控制
- 缓存控制
- 事务控制
- 审计日志
- 性能监控
- 分布式追踪
- 异常处理

#### 使用aop的好处
1. 集中处理某一关注点/横切的逻辑
2. 可以很方便的添加和删除关注点
3. 侵入性少，增强代码的可读性和可维护性


#### spring aop的使用方式
1. xml配置
2. 注解方式

#### spring提供了4种类型的aop支持
1. 基于代理的经典spring aop；
2. 纯POJO切面；
3. @AspectJ注解驱动的切面；
4. 注入式AspectJ切面（适用于spring各版本）

#### AspectJ的主要注解
- @AspectJ
- @PointCut
- Advice:
	- @Before
	- @Around
	- @After(finally)
	- @AfterReturning
	- @AfterThrowing

#### pointcut exception
1. designators:指示器，例如execution()....
2. wildcards:通配符，例如 * .. +
3. operators，例如&& || !

##### wildcards:
1. *:匹配任意数量的字符；
2. +:匹配指定的类及其子类；
3. ..:匹配任意数的子包或者参数；

##### designators
1. 匹配方法

	execution()
	
	execution(
	
		modifier-pattern?(修饰符)
		ret-type-pattern(返回值)
		declaring-type-pattern?(描述包名)
		name-pattern(param-pattern)（描述方法名（参数名））
		throws-pattern?（匹配异常）
	)
	
	ps：标注？的可以省略
	
	匹配任何以find开头而且只有一个Long参数的方法
	@PoinCut("execution(* *..find*(Long))")
	public void argsDemo1(){}
	
	匹配任何以find开头而且第一个参数是Long类型的方法
	@PoinCut("execution(* *..find*(Long,..))")
	public void argsDemo2(){}
	
	//匹配任何公共方法
	@Pointcut("execution(public * com.imooc.service.*.*(..))")
	
	//匹配com.imooc包及子包下Service类中无参方法
	@Pointcut("execution(* com.imooc..*Service.*())")
	
	//匹配com.imooc包及子包下Service类中的任何只有一个参数的方法
	@Pointcut("execution(* com.imooc..*Service.*(*))")
	
	//匹配com.imooc包及子包下任何类的任何方法
	@Pointcut("execution(* com.imooc..*.*(..))")
	
	//匹配com.imooc包及子包下返回值为String的任何方法
	@Pointcut("execution(String com.imooc..*.*(..))")

    //匹配异常
    execution(public * com.imooc.service.*.*(..) throws java.lang.IllegalAccessException)
    
2. 匹配注解
	1. @target():匹配标注有AdminOnly的类的类中方法，要求AdminOnly注解Retention属性RetentionPolicy的级别为RUNTIME
		@PoinCut("@target(com.aop.AdminOnly)")
	2. @args():匹配传入的参数类标注有AdminOnly注解的方法
		@PoinCut("args(com.aop.AdminOnly)")
	3. @within():匹配标注有AdminOnly的类的类中方法，要求AdminOnly注解Retention属性RetentionPolicy的级别为CLASS
		@PoinCut("@within(com.aop.AdminOnly)")
	4. @annotation():匹配方法标注@AdminOnly注解的方法
		@PoinCut("@annotation(com.aop.AdminOnly)")
3. 匹配包/类型
	within()
4. 匹配对象
	1. this():匹配aop对象的目标对象为指定类型的方法。即DemoDao的aop代理对象的方法
		@PointCut("this(com.aop.DemoDao)")
		public void thisDemo(){}
	2. bean():匹配所有以Service结尾的bean里头的方法
		@PointCut("bean(*Service)")
		public void beanDemo(){}
	3. target():匹配实现IDao接口的目标对象（而不是aop代理后的对象）的方法，这里即DemoDao的方法
		@PoinCut("target(com.aop.IDao)")
		public void targetDemo(){}
5. 匹配参数
	args()

	匹配任意一个只有Long型参数的方法
	@PoinCut("args(Long)")
	
	匹配第一个参数是Long型的方法
	@PoinCut("args(Long,..)")


	