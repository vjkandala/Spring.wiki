1. Spring Circular Dependency can be resolved via setter injection.

Example : 
@ComponentScan(basePackageClasses = ExampleMain.class, useDefaultFilters = false,
        //scan only the nested beans of this class
        includeFilters = {@ComponentScan.Filter(
                type = FilterType.ASSIGNABLE_TYPE,
                value = {ExampleMain.BeanB.class, ExampleMain.BeanA.class})})
@Configuration
public class ExampleMain {

    public static void main(String[] args) {
        ApplicationContext context =
                new AnnotationConfigApplicationContext(ExampleMain.class);
        BeanA beanA = context.getBean(BeanA.class);
        beanA.doSomething();

    }

    @Component
    public static class BeanA {

        public void setBeanB(BeanB beanB) {
            this.beanB = beanB;
        }

        private  BeanB beanB;
        public BeanA() {

        }

        public void doSomething() {
            System.out.println("doing something");
        }
    }

    @Component
    public static class BeanB {
        public void setBeanA(BeanA beanA) {
            this.beanA = beanA;
        }

        private  BeanA beanA;
        public BeanB() {

        }
    }
}
References : [Logic Big](http://www.logicbig.com/tutorials/spring-framework/spring-core/circular-dependencies/)

2. Consider scenario where singleton bean contains ProtoTypeBean, Result will be singleton.

References : [logicBig](http://www.logicbig.com/tutorials/spring-framework/spring-core/injecting-singleton-with-prototype-bean/)

3. Resources are loaded via ResourceLoader which is super class of ApplicationContext.

@Autowired
ResourceLocator resourceLocator;
resourceLocator.getResource("classpath:filename.txt");
File file = resource.getFile();
String s = new String(Files.readAllBytes(file.toPath()));
System.out.println(s);

References : [Logic big](http://www.logicbig.com/tutorials/spring-framework/spring-core/injecting-resources/)

4. Internalization/Localisation : 

Converting the locale specific during the runtime.

MessageSource (Interface)
ResourceBundleMessageSoruce (classes) - Delegates to the JDK's Message Resource
ReloadableResourceBundleMessagesource(classes) - No need to restart the server even though we add properties during runtime.

References : [LogicBig](http://www.logicbig.com/tutorials/spring-framework/spring-core/message-sources/)