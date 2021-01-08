Spring DI types :

1. Constructor DI : 
  a. constructor injection uses constructor to inject dependency on any Spring-managed bean.

2. Setter DI 

  a. Setter injection in Spring uses setter methods like setDependency() to inject dependency on any bean managed by   Spring's IOC container.
  b. Can't guarantee that certain dependency is injected or not which means incomplete dependency.
  c. Drawback of setter Injection is Security. By using setter injection, you can override certain dependency which is not possible which is not possible with constructor injection because every time you call the constructor, a new object is gets created.

References : 
[JavaRevisited](http://javarevisited.blogspot.com/2012/11/difference-between-setter-injection-vs-constructor-injection-spring-framework.html),[Logic Big](http://www.logicbig.com/tutorials/spring-framework/spring-core/types-of-dependency-injection/),https://www.amitph.com/spring-constructor-injection-example/