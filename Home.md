# Rapla
Rapla is a flexible multi-user resource and event management system. The primary target of the program was universities. It allows coordination between the lectures and the administration.

It started as simple room booking software at the [Institute of Computer Science](http://www.informatik.uni-bonn.de/) in Bonn in 2000. It has evolved in more than 21 years into a fully configurable, flexible multi-user framework for event and resource management.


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

* https://rapla.org/rapla-demo/rapla/index (admin and empty password)
* https://rapla-campus.dhbw-karlsruhe.de/rapla_a (admin and empty password)
* https://rapla-campus.dhbw-karlsruhe.de/rapla_b (admin and empty password)
* https://rapla-campus.dhbw-karlsruhe.de/rapla_c (Simpsons Accounts - see table below)

|User:   |Password:|Roles:|
|:-------|:--------|:-----|
|lisa    |lisa      |      |
|admin   |donut     |      |
|homer   |duffs     |(Admin)|
|skinner |edna      |      |
|monty   |money     |(Admin)|
|abe     |matlock   |      |

The rapla-campus installations (act. it's just one jetty, with several installations) get a reset every day at 11pm. So feel free, and play around!
Although these are Rapla2 installations, they do not run with Java 11 and openwebstart.com. So you have to prepare your PC (the client) according the description here for **Java 8** and the installation files from **IBM Semeru Site** via https://developer.ibm.com/languages/java/semeru-runtimes/downloads/   
