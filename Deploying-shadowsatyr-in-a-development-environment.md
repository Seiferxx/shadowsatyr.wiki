This is a simple guide that explains how to prepare a development environment
step by step.

### Prerequisites
Execute command
```
java -version
```
It must show something like `java version "x.x.x_xx"`, we are looking 
for a version 1.7 or higher. If command returns a different output or 
your version is lower than 1.7, you must install the Java JDK.

Also you must be familiarized with __application servers__, shadowsatyr
uses __Jboss__ that is one of the most complete ones. We can simply get it from 
the [Jboss site](http://jbossas.jboss.org/downloads/) or via command using:
```
wget http://download.jboss.org/jbossas/7.1/jboss-as-7.1.1.Final/jboss-as-7.1.1.Final.tar.gz
```