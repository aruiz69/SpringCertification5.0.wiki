ContextLoaderListener - Spring MVC Tutorials for Beginners [UPDATED]
 
The ContextLoaderListner is one of the essential components of the Spring MVC framework, probably the most important after the DispatcherServlet itself. It is used to create the root context and responsible for loading beans, which are shared by multiple DispatcherServlet like beans related to the service layer and data access layer. In general, When you develop Spring MVC based web applications and also using Spring in the services layer, you need to provide two application-contexts. The first one is configured using ContextLoaderListener, and the other is set using DispatcherServlet. The DispatcherServlet is responsible for loading web component-specific beans like controllers, view resolvers, and handler mappings while, as I said before, ContextLoaderListener is accountable for loading middle-tier and data-tier beans which forms the back end of Spring applications.

The ContextLoaderListener is like any other Servlet listener, and it has to be declared in the deployment descriptor to listen to events. It listens for startup and shutdown of the server by implementing ServletContextListener and accordingly creates and destroys Spring-managed beans.

Though, web.xml is just one way to configure ContextLoaderListener in the Spring MVC application. From Spring 3.1 and Servlet 3.0, you can also configure ContextLoaderListener without deployment descriptor and only using Java Configurations.

Spring 3.2 provides an abstract class called AbstractAnnotationConfigDispatcherServletInitializer, which has methods to return @Configuration courses for both the root context and the web context specific to the DispatcherServlet.

The getRootConfigClasses() method of this class returns all @Configuration class, which should be part of the root context, and @getServletConfigClasses() method returns all @Configuration courses, which should be specific to the DispatcherServlet. Though, if you are not familiar with Java Configuration, Spring Framework 5: Beginner to Guru course on Udemy is an excellent resource to start with.

Though, one thing you must remember that this facility is only available from Servlet 3.0, and you need a Servlet 3.0 compliant web server like Tomcat 7 or higher to programmatically create root context. If you are running in Tomcat 6 or lower version, then you have to use the web.xml to declare ContextLoaderListener.

One more thing to keep in mind is that ContextLoaderListener is optional. You can still create a Spring MVC web application without using this listener because all web-specific beans are loaded by DispatcherServlet itself.


Read more: https://www.java67.com/2019/05/contextloaderlistener-in-spring-mvc-10.html#ixzz6rUZTNMd5