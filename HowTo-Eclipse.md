Kepler SR-2
~~~~~~~~~~~
* add Java 8 support: http://www.eclipse.org/downloads/java8/ (no need for the "additional features").

Features
~~~~~~~~
* Programming Languages -> JavaScript Development Tools
* Web, XML, Java EE and OSGi Enterprise Development -> Eclipse Web Developer Tools

Plugins
~~~~~~~
. Install the Findbugs (optional)
    * create a new download site: FindBugs - http://findbugs.cs.umd.edu/eclipse
    * install Findbugs from there
. Logback Beagle View
    * create a new download site: Nebula - http://download.eclipse.org/technology/nebula/snapshot/
    * install the Nebula Grid Feature feature from there
    * create a new download site: Logback-beagle - http://logback.qos.ch/p2/
    * install Logback Beagle from there
. Install the ANTLR4 IDE (optional, required for re-building code based on ANTLR grammars)
    * Go to https://github.com/jknack/antlr4ide and follow the install instructions there
    * Configure the project using ANTLR (e.g. PEL)
      ** Enable project specific settings
      ** Change the target directory, e.g. for PEL to +./src/main/java/com/ericsson/parse/dpi/pel/gen+
. Install the Structure101 plugin (optional, required to stay conform to SAHARA architecture, not yet working for Java 8)
    * create a new download site: Structure101 - http://structure101.com/binaries/eclipse
    * install Structure101 plugin from there
