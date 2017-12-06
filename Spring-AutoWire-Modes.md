
Spring AutoWire Modes : 

1. NO - This is the default. We have to explicitly use @Autowired at injection point. That means Spring doesn't do automatic wiring in this mode.
 Ex: @Bean(autowire = Autowire.NO)

2. AutoWire_Type - beans are injected based on their types, No @Autowired required at the target point.

 Ex : @Bean(autowire = Autowire.BY_TYPE)

3. Autowire_Name - beans are injected based on their names, injection point should have same name and target location should have @AutoWire.
Ex : @Bean(autowire = Autowire.BY_NAME)

References : [logic big](http://www.logicbig.com/tutorials/spring-framework/spring-core/auto-wiring/)
