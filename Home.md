# Apache Camel Lab
This is simple step by step guide to learn [Apache Camel](http://camel.apache.org/)


# Why Camel?
Long story short, Apache Camel helps integrate heterogeneous software applications.

* The software applications those got developed in different times, with different problems to solve may have evolved and now need to work with each other, which never got thought when those applications being initially developed.

* Or may be there are two organisations merging say Org_X and Org_Y, and now the new management needs Org_X's applications and Org_Y's applications to work together.

* Or may be there is an old suite of applications which have been serving the organisation for over a decade now, but some part of that application is not up-market(e.g. old GUI, CORBA, SOAP etc), and the organisation decided to get some latest of-the-shelf solutions just for those part, but don't want to touch the core part of the legacy application. 

* There could be many more such reasons, for which Camel comes to rescue.

Apart from being used as integration mechanism across heterogeneous applications, Camel's APIs can be leveraged internal to an application as well. 





In Camel everything is a route
A route consists of a starting point and an ending point i.e. it's starts with a from() method and ends with a to() method.


