([Hyperscala: Getting Started](http://www.matthicks.com/2013/01/hyperscala-getting-started.html) describes how to get started with Hyperscala using SBT (Simple Build Tool).)

This page describes how to get Hyperscala running using the following tools:
* Windows 8
* Hyperscala 0.7 for Scala 2.9.2
* [Scala 2.9.3](http://www.scala-lang.org/downloads)
* [SBT 0.12.2](http://www.scala-sbt.org/)
* [Eclipse Juno (4.2) SR1 - IDE for Java EE Developers edition](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/junosr1). (Unable to get SR2 to work with Scala IDE 3.0 for Scala 2.9.x for Eclipse 4.2. Note that that Scala IDE version is also experimental at 22 March 2013.)
* [ScalaIDE](http://scala-ide.org) 3.0.0 for Eclipse 4.2 for Scala 2.9.x. ([Eclipse update site link](http://download.scala-ide.org/sdk/e38/scala29/stable/site)).
* [sbteclipse (SBT plugin)](https://github.com/typesafehub/sbteclipse): to add/create Eclipse project files from a SBT project.

Note that this Wiki page might not describe the best way to get it working in Eclipse.

# Steps
1) Download Scala. Choose scala-2.9.3.zip for a manual install and unzip it. (scala-2.9.3.msi might have a small PATH variable bug.) Note that this document might not be compatible with a different version of Scala, because Hyperscala isn't updated to 2.10 at this moment (22 March 2013) due to some bugs.

2) Set PATH and SCALA_HOME environment variables: 1) Go to your Windows system configuration (right click on "My Computer" > Advanced system settings > Environment Variables > set "SCALA_HOME" as a variable pointing to the root of your Scala installation directory without a trailing slash. And append ";%SCALA_HOME%\bin" to the end of the existing "PATH" variable.

3) Edit eclipse.ini to increase Xmx memory by changing the default -Xmx512m to a value above 1024.

4) Start eclipse.exe > Help > Install New Software > copy paste the Scala IDE update Url (listed above) in the "Work with" field > next and follow the steps until it is installed.

5) Install SBT and create an initial project, as described at http://www.matthicks.com/2013/01/hyperscala-getting-started.html

6) Add the sbteclipse SBT plugin to the project by creating PROJECT_DIR/project/plugins.sbt as described at https://github.com/typesafehub/sbteclipse . Then start SBT and execute the "eclipse" command. Now you have a Hyperscala project that can be imported into Eclipse.

7) Import project into Eclipse: File > Import > General > Existing Projects into Workspace. Select the root directory of the project and follow the steps.

8) HelloSite.scala (if you followed the Hyperscala Getting Started) extends the Hyperscala Website class, which has an inherited main method that starts the webapp. So execute HelloSite.scala. Now you can visit the site in the browser: http://localhost:8080/hello.html. If you want to re-run the webapp, don't forget to stop the currently running instance by going into the Eclipse "Console" view/tab and clicking the red stop button.