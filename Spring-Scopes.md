
Spring Scope : 

Life span of bean instance is defined by Spring Scope.

There are two types of Scope : 

1. Singleton - Only one instance of a bean for container.This is Default.
2. Prototype - New object is created when called (context.getBean("")).

Two ways we can achieve Scope in Spring : 

1. @Scope(ConfigurableBeanFactory.SCOPE_SINGLETON)/@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
2. @Scope("Singleton")

References : [logic big](http://www.logicbig.com/tutorials/spring-framework/spring-core/bean-scope/),[howtodoinjava](https://howtodoinjava.com/spring/spring-core/spring-bean-scopes/)