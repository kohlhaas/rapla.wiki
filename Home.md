<a href='http://www.youtube.com/watch?feature=player_embedded&v=qHbeIQhRYGA' target='_blank'><img src='http://img.youtube.com/vi/qHbeIQhRYGA/0.jpg' width='425' height=344 /></a>

Rapla is a flexible multi-user resource and event management system. The primary target of the program was universities. It allows coordination between the lectures and the administration.

It started as simple room booking software at the [Institute of Computer Science](http://www.informatik.uni-bonn.de/) in Bonn in 2000. It has evolved in more than 21 years into a fully configurable, flexible multi-user framework for event and resource management.

And although the video above is nine years old, many aspects are still valid - or even better. Yes, there are things that get better and better with time... but seriously - we are working hard and will produce a new video.

# Rapla Features

## Scheduling

  * Many specific scheduling views besides the typical month-, week- and day calendars
  * Grouping of appointments in reservations and extensive appointment manipulation (repeating, exceptions)
  * Conflict-management
  * Support for [periods](PeriodSupport)
  * HTML Read-only month-,week- and day- view
  * pdf and ical export
  * Email notification on resource allocation

## Administration

  * A fine-grained and highly customisable [permission model](Permissions). You can set who can access what, when and how.
  * Customizable resource-, person-, and event-types. You can create your own types, with their specific attributes. Create categories, model hierarchical organizations


## Installation
  * Multi-user, multi-languages (6 at the moment)
  * Usable as a standalone application or in client-server mode.
  * Startable with JRE 8 + Java Web Start (our reference is [IBM Semeru](https://developer.ibm.com/languages/java/semeru-runtimes/)). No client installation necessary.
  * Data stored in a file or in a database ( MySQL, PostgreSQL or hsqldb)

## Developing
  * Plugin architecture (with currently a dozen plugins available)
  * The best: It's free, it's open source, contribute 👍 


# Supported platforms

## Rapla Client
Rapla Client should run on **all GUI** plattforms (Linux, Windows, MacOS X) 👍  -  as long as **Java 8** and **Java Web Start** is available (eg. [IBM Semeru Runtimes](https://developer.ibm.com/languages/java/semeru-runtimes/))

## Rapla Server
Rapla Server should run on all platforms - as long as Jetty runs, or Apache Tomcat or any other container for Jakarta Servlets and JSP 
  * Linux
  * Windows 7, 8, 10, 11 / Windows Server 2003 - 2019
  * MacOS X

**Batteries included**: 👍 Rapla Server ships with a Jetty already prepared for you. But any other container should do as well. 



# Demo

* https://rapla.org/rapla-demo/rapla/index
* http://rapla-campus.dhbw-karlsruhe.de:8053/rapla_b/index

admin (empty password)

