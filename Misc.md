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