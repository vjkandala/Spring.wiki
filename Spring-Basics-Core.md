Important Concepts in Spring Core : 

Spring - Spring is lightweight solution for building enterprise application using POJO. 
         It can be used in servlet container (e.g. Tomcat server) and doesn't require an Application server.
 
 a. Dependency Injection - 
    No Two classes shouldn't be depedent to each other.
    Need to achieve loose coupling between the classes using Spring DI.
    Instance of the service Implementation injected via setter/Constructor to target Object.(Reverse Way)

    https://www.youtube.com/watch?v=EPv9-cHEmQw
    
 b. Inversion of Control - 
    Inversion of control (IoC) is a programming technique in which object coupling is bound at run time 
    by an assembler object and is typically not known at compile time using static analysis.
    
    Example : 
    
    Interface : 
    public interface HelloWorldInterface {
    void sayHello();
    }
           Implementation :
           public class HelloWorldImpl implements HelloWorldInterface {
             @Override public void sayHello() {
                 System.out.println("Hello, I am in Hello");
             }
          }
     
           Client : 
                    public class HelloWorldClient {

                      @Autowired
                      HelloWorldImpl helloWorld;

                      public void sayHello(){
                          helloWorld.sayHello();;
                      }
                  }        


   
              Config :
    
                    @Configuration
                   public class config {

                      @Bean
                      public HelloWorldImpl getHelloWorldImpl(){
                          return new HelloWorldImpl();
                      }

                      @Bean
                      public HelloWorldClient getHelloWorldClient(){
                          return new HelloWorldClient();
                      }

                      public static void main(String args[]){
                          AnnotationConfigApplicationContext context =
                                  new AnnotationConfigApplicationContext(config.class);
                          HelloWorldClient client =  context.getBean(HelloWorldClient.class);
                          client.sayHello();
                      }
                  }

![](https://i2.wp.com/www.dineshonjava.com/wp-content/uploads/2013/03/Spring-modules.png?w=579&ssl=1)

   References : 
   [howtodoinjava](https://howtodoinjava.com/interview-questions/top-spring-core-interview-questions-with-answers/#ioc_di),
   [tutorial point](https://www.tutorialspoint.com/spring/spring_dependency_injection.htm),
   [logic big](http://www.logicbig.com/tutorials/spring-framework/spring-core/quick-start/),
   [vogella](http://www.vogella.com/tutorials/SpringDependencyInjection/article.html),
   [balding](http://www.baeldung.com/inversion-control-and-dependency-injection-in-spring),
[DineshonJava](https://www.dineshonjava.com/spring-tutorial/)