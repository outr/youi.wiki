([Hyperscala: Getting Started](http://www.matthicks.com/2013/01/hyperscala-getting-started.html) describes how to get started with Hyperscala using SBT (Simple Build Tool).)

This page describes how to get Hyperscala running using the following tools:
* Windows 8
* Hyperscala 0.7 for Scala 2.9.2
* [Scala 2.9.3](http://www.scala-lang.org/downloads)
* [SBT 0.12.2](http://www.scala-sbt.org/)
* [Eclipse Juno (4.2) SR1 - IDE for Java EE Developers edition](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/junosr1). (Unable to get SR2 to work with Scala IDE 3.0 for Scala 2.9.x for Eclipse 4.2. Note that that Scala IDE version is also experimental at 22 March 2013.)
* [ScalaIDE](http://scala-ide.org) 3.0.0 for Eclipse 4.2 for Scala 2.9.x. ([Eclipse update site link](http://download.scala-ide.org/sdk/e38/scala29/stable/site)).

Note that this Wiki page might not describe the best way to get it working in Eclipse.

# Steps
1) Download Scala. Choose scala-2.9.3.zip for a manual install and unzip it. (scala-2.9.3.msi might have a small PATH variable bug.) Note that this document might not be compatible with a different version of Scala, because Hyperscala isn't updated to 2.10 at this moment (22 March 2013) due to some bugs.

===== TODO BELOW THIS LINE ================

2) Set PATH and SCALA_HOME vars

3) Edit eclipse.ini to increase xmx

4) Start eclipse, install ScalaIDE

5) Follow steps from Hyperscala: Getting Started

6) SBT Eclipse plugin

7) Import project

8) Run Hyperscala