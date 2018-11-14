# What is this about?
This is simple step by step guide to learn [Apache Camel](http://camel.apache.org/)


# Why Camel?
Long story short, Apache Camel helps integrate heterogeneous software applications.

* The software applications those got developed in different times, with different problems to solve may have evolved and now need to work with each other, which never got thought when those applications being initially developed.

* Or may be there are two organisations merging say Org_X and Org_Y, and now the new management needs Org_X's applications and Org_Y's applications to work together.

* Or may be there is an old suite of applications which have been serving the organisation for over a decade now, but some part of that application is not up-market(e.g. old GUI, CORBA, SOAP etc), and the organisation decided to get some latest of-the-shelf solutions just for those part, but don't want to touch the core part of the legacy application. 

* There could be many more such reasons, for which Camel comes to rescue.

Apart from being used as integration mechanism across heterogeneous applications, Camel's APIs can be leveraged internal to an application as well. 

# What is Apache Camel?

The [Wikipedia definition](https://en.wikipedia.org/wiki/Apache_Camel) says - 
_Apache Camel is an open source framework for message-oriented middleware with a rule-based routing and mediation engine that provides a Java object-based implementation of the Enterprise Integration Patterns using an application programming interface (or declarative Java domain-specific language) to configure routing and mediation rules._

[camel.apache.org](http://camel.apache.org/index.html) says - _Camel empowers you to define routing and mediation rules in a variety of domain-specific languages, including a Java-based Fluent API, Spring or Blueprint XML Configuration files, and a Scala DSL._

However a very good discussion at [stackoverflow](https://stackoverflow.com/questions/8845186/what-exactly-is-apache-camel) provides much better understanding in not too technical terminologies. And from [Jonathan (DZone)](https://dzone.com/articles/open-source-integration-apache) - 

```
Apache Camel is an open source Java framework 
that focuses on making integration easier 
and more accessible to developers. 
It does this by providing:
• concrete implementations of all the widely used EIPs
• connectivity to a great variety of transports and APIs
• easy to use Domain Specific Languages (DSLs) to wire 
  EIPs and transports together
```

[Apache Camel Books](http://camel.apache.org/books.html)


# Apache Camel and Enterprise Integration Patterns

ToDo...

# The application flow

Below example shows a simple use-case, to copy a set of files from source-directory to target-directory. However the important point to consider is the steps being performed around the CamelContext, which remains same for more complex scenarios. That is - 

1. Create a CamelContext
2. Add end-points and components
3. Add routes to CamelContext to connect end-points
4. Invoke start() on CamelContext
   1. start() does not block
   2. it starts threads internal to each Component and Endpoint.
   3. and start() returns
   4. the internal threads those invoked by start() are used to process sending, receiving and processing of messages in endpoints.
5. Invoke stop() on CamelContext
   1. stop() waits for the internal threads invoked by start() to complete or terminates on timeout and returns.


```java
    // Step 1: Create camel context
    CamelContext camelContext = new DefaultCamelContext();

    // Step 2: Add Routes to the camel context
    camelContext.addRoutes(new RouteBuilder() {
      public void configure() {
        from("file:tmp/sourceDir?noop=true")
            .to("file:tmp/targetDir");
      }
    });

    // Step 3: Non-blocking starts internal threads
    camelContext.start();

    TimeUnit.SECONDS.sleep(10); // Letting threads invoked by start() to complete

    // Step 4: Waits/terminates the threads initiated by start() and returns
    camelContext.stop();
```
[Code Link](https://github.com/s0ntu/camel-lab/blob/master/simple-examples/src/main/java/com/sontu/camel/ex1/simplelifecycle/FileCopy.java)


# The Log Component

The log component logs message exchanges to the underlying logging mechanism, Camel uses slf4j.

Reference - http://camel.apache.org/log.html

## Uri Format

```
log:logginCategory[?options]
e.g.
.to("log:com.mycompany.order?level=DEBUG&groupInterval=10000&groupDelay=60000&groupActiveOnly=false")
```
*loggingCategory* 
* is the name of the loggingCategory to use, e.g. _com.preet.camel_

*options* 
* The options could be provided like - _?option=value&option=value&..._
* e.g. level, logger groupInterval etc., details as provided at the reference 

***


In Camel everything is a route
A route consists of a starting point and an ending point i.e. it's starts with a from() method and ends with a to() method.


> 