# Dynamic Proxy in Java & Python #

## Dynamic Proxy in Java ##

在Spring framework中，该技术为AOP的实现提供了技术基础。
因此理解该技术会有助于我们更好的理解Spring的AOP实现。
那么Spring framework中的Dynamic Proxy是如何实现的那？
实现方式有两种，
一种是基于JDK的动态代理，另一种是基于CGLib的动态代理。
这里只介绍基于JDK的实现。

JDK的动态代理是基于Java的reflect技术（java.lang.reflect），其中我们会用到1个名为Proxy的类和1个名为InvocationHandler接口。通过实现InvocationHandler的接口来实现横切逻辑，再利用reflect技术来调用被代理类的代码。而Proxy则是通过newProxyInstance创建代理实例，并且该实例是具有被代理类的相应接口的。看个代码可能更加清楚：
`Proxy.newProxyInstance( target.getClass().getClassLoader(), target.getClass().getInterfaces(),   handler)`
它有3个入参，分别是被代理对象的类加载器和接口，以及横切接口实现的实例。



1. 业务接口定义：  
> 
```java
    package com.hzj.proxy;
    
    public interface ForumService {
    	public void removeTopic(int topicId);
    	
    	public void removeForum(int forumId);
    
    }
```  
2. 业务接口实现：  
> 
```java    
    package com.hzj.proxy;
    
    public class ForumServiceImpl implements ForumService {
    
    	public void removeTopic(int topicId) {
    		// TODO Auto-generated method stub
    		System.out.println("模拟删除Topic记录:"+topicId);   
    		try {
    			Thread.currentThread().sleep(20);   
    		} catch (Exception e) {
    			throw new RuntimeException(e);   
    		}
    	}

    	public void removeForum(int forumId) {
    		// TODO Auto-generated method stub
    		System.out.println("模拟删除Forum记录:"+forumId);   
    		try {
    			Thread.currentThread().sleep(40);   
    		} catch (Exception e) {
    			throw new RuntimeException(e);   
    		}
    	}
    
    }
```  
3. 将要用两个类来实现性能监控：  
```java    
package com.hzj.proxy;

public class MethodPerformace { 
	private long begin;   
	private long end;   
	private String serviceMethod; 
	public MethodPerformace(String serviceMethod){  
		this.serviceMethod = serviceMethod;
		this.begin = System.currentTimeMillis();//记录方法调用开始时的系统时间   
	}
	public void printPerformace(){ 
		//以下两行程序得到方法调用后的系统时间，并计算出方法执行花费时间 
		end = System.currentTimeMillis(); 
		long elapse = end - begin; 
		//报告业务方法执行时间 
		System.out.println(serviceMethod+"花费"+elapse+"毫秒。");
	}
}
```  
```java
package com.hzj.proxy;

public class PerformanceMonitor { 
	//通过一个ThreadLocal保存线程相关的性能监视信息   
	private static ThreadLocal<MethodPerformace> performaceRecord = new ThreadLocal<MethodPerformace>();   
	public static void begin(String method) {   
		System.out.println("begin monitor...");   
		MethodPerformace mp = new MethodPerformace(method);   
		performaceRecord.set(mp);   
	}   
	public static void end() {   
		System.out.println("end monitor...");   
		MethodPerformace mp = performaceRecord.get();   
		mp.printPerformace(); //打印出业务方法性能监视的信息
	}
}
```  
4. abc