<a href='http://www.youtube.com/watch?feature=player_embedded&v=qHbeIQhRYGA' target='_blank'><img src='http://img.youtube.com/vi/qHbeIQhRYGA/0.jpg' width='425' height=344 /></a>

Rapla is a flexible multi-user resource and event management system. The primary target of the program was universities. It allows coordination between the lectures and the administration.

It started as simple room booking software at the [Institute of Computer Science](http://www.informatik.uni-bonn.de/) in Bonn in 2000 but it has evolved into a fully configurable framework for event and resource management.

## Scheduling ##
  * Many specific scheduling views besides the typical month-, week- and day calendars
  * Grouping of appointments in reservations and extensive appointment manipulation (repeating, exceptions)
  * Conflict-management
  * Support for [periods](PeriodSupport)
  * HTML Read-only month-,week- and day- view
  * pdf and ical export
  * Email notification on resource allocation

## Administration ##
  * A fine-grained [permission model](Permissions). You can set who can access what, when and how.
  * Customizable resource-, person-, and event-types. You can create your own types, with their specific attributes. Create categories, model hierarchical organizations

## Supported platforms
### Rapla Client
Rapla Client should run on **all GUI** plattforms (Linux, Windows, MacOS X) -  as long as **Java 8** and **Java Web Start** is available (eg. [IBM Semeru Runtimes](https://developer.ibm.com/languages/java/semeru-runtimes/))

### Rapla Server:
Rapla Server should run on all platforms - as long as Jetty runs, or Apache Tomcat or any other container for Jakarta Servlets and JSP 
  * Linux
  * Windows 7, 8, 10, 11 / Windows Server 2003 - 2019
  * MacOS X

**Batteries included**: :+1 Rapla has a Jetty already prepared. But any other container should do. 

## Installation ##
  * Multi-user, multi-languages (6 at the moment)
  * Usable as a standalone application or in client-server mode.
  * Startable with JRE 8 + Java Web Start (our reference is [IBM Semeru](https://developer.ibm.com/languages/java/semeru-runtimes/)). No client installation necessary.
  * Data stored in a file or in a database ( MySQL, PostgreSQL or hsqldb)

## Developing
  * Plugin architecture (with currently a dozen plugins available)


## Demo ##

https://rapla.org/rapla-demo/rapla/index

admin (empty password)

