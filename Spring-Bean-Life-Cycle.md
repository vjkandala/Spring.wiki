
Spring Bean Cycle Bean 

Spring Bean factory is main responsible bean life cycle.Life cycle contains callback methods, can be categorized into 2 :

* PostInitialization CallBack Methods
* Pre Destroy CallBack Methods

Life Cycle : 

* ContextAware methods(BeanNameAware,ContextConfigurationAware)
* @PostConstruct and @PreDestroy
* Implementing initializingBean and DeposableBean
* init() and destroy() in Bean

What is callback ?
Some type of events will be triggered.
[CallBack](https://stackoverflow.com/questions/824234/what-is-a-callback-function)

![](https://howtodoinjava.com/wp-content/uploads/Spring-bean-life-cycle.png)

package beanlifecycle;

import org.springframework.beans.BeansException;
import org.springframework.beans.factory.BeanNameAware;
import org.springframework.beans.factory.DisposableBean;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.context.ApplicationContext;
import org.springframework.context.ApplicationContextAware;

import javax.annotation.PostConstruct;
import javax.annotation.PreDestroy;

/**
 * Created by Vijay
 */
public class MyBean implements InitializingBean, DisposableBean,BeanNameAware,ApplicationContextAware,BeanPostProcessor{
    public void sayHi(){
        System.out.println("Welcome to bean lifeCycle");
    }

    public void myInit(){
        System.out.print("My Init method>>>>>>>>>>>");
    }

    public void myDestroy(){
        System.out.print("My Destroy method>>>>>>>>>>");
    }

    @Override public void destroy() throws Exception {
        System.out.print("I am in destroy>>>>>>>>>>>>>.");
    }

    @Override public void afterPropertiesSet() throws Exception {
        System.out.print("After Properties Set>>>>>>>>>>>.");
    }

    @PostConstruct
    public void myPostContruct(){
        System.out.print("Post Construct>>>>>>>>>>>.");
    }

    @PreDestroy
    public void myPreDestroy(){
        System.out.print("Pre Destroy>>>>>>>>>>>>>.");
    }

    @Override public void setBeanName(String s) {
        System.out.print("In Bean Name"+s);
    }

    @Override public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        System.out.print("Application context"+applicationContext);
    }

    @Override public Object postProcessBeforeInitialization(Object o, String s) throws BeansException {
        System.out.println("bean postProcessBeforeInitialization>>>>>>>>>>>>>>>>>>");
        return null;
    }

    @Override public Object postProcessAfterInitialization(Object o, String s) throws BeansException {
        System.out.println("bean postProcessAfterInitialization>>>>>>>>>>>>>>>>>>>>>");
        return null;
    }
}

@Configuration
public class Config {

    @Bean(initMethod = "myInit",destroyMethod = "myDestroy")
    public MyBean getMyBean(){
        return new MyBean();
    }
}

public class BeanLifeCycle{

    @Autowired
    MyBean myBean;

    public static void main(String args[]){
        ConfigurableApplicationContext context = new AnnotationConfigApplicationContext(Config.class);
        context.registerShutdownHook();
        MyBean myBean = context.getBean(MyBean.class);
        myBean.sayHi();

    }

}


[howtodoinjava](https://howtodoinjava.com/spring/spring-core/spring-bean-life-cycle/),[Logic Big](http://www.logicbig.com/tutorials/spring-framework/spring-core/lifecycle-callbacks/)