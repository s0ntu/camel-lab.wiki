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




***


In Camel everything is a route
A route consists of a starting point and an ending point i.e. it's starts with a from() method and ends with a to() method.


> 