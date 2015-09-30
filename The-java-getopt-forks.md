arenn's java-getopt has a number of forks with many interesting additional features.

This page aims at describing the forks and the differences they make compared to arenn/java-getopt, and should help you choose a fork to clone for your specific use.

The list of forks/branches can be seen on https://github.com/arenn/java-getopt/network

# arenn/master
This repository.

# kevin-canadian/patch-1
link: https://github.com/kevin-canadian/java-getopt/network
* Add "package gnu.getopt".

# thelastender/master
link: https://github.com/thelastender/java-getopt/network
* Create README.md

# obourdon/master
link: https://github.com/obourdon/java-getopt/network
* .gitignore
* Reindent
* Add README.md
* Add pom.xml for Maven builds
* Delete *.class
* Possible small changes (hard to see with reindent)

# popovb/master
link: https://github.com/popovb/java-getopt/network
* Delete *.class, *.jar, *.tar.gz, *.html
* .gitignore
* Move files around
* Demo: add package gnu.getopt.demo
* Fix build.xml; build.xml generates javadoc
* Remove Makefile

# hildo/mstarVersion
link: https://github.com/hildo/java-getopt/network
* .gitignore
* Demo: add package gnu.getopt
* Add pom.xml for Maven builds
* Copy (!) files into another directory tree
* Reindent

# hildo/demoPackageDefined
link: https://github.com/hildo/java-getopt/network
* Demo: add package gnu.getopt
* Reindent

# mernst/master
link: https://github.com/mernst/java-getopt/network
* Fix a null pointer dereference bug

# typetools/master
link: https://github.com/typetools/java-getopt/network
* Add toplevel Makefile
* Add README.md
* Important adaptation to the nice Checker Framework: http://types.cs.washington.edu/checker-framework/
  * Annotate with @Nullable, @AnnotatedFor, @Pure...
  * Call the nullness checker
* .gitignore
* javadoc fixes

# floscher/osm (osm = OpenStreetMap)
link: https://github.com/floscher/java-getopt/network
* Remove trailing whitespace
* Remove *.class, *.jar, *.tar.gz
* Replace localization system: from java.util.Locale to org.openstreetmap.josm.tools.I18n

# floscher/master
link: https://github.com/floscher/java-getopt/network
* Remove trailing whitespace
* Remove *.class, *.html, *.jar, *.tar.gz
* Move files around to match src/main/java...
* .gitignore
* Remove Makefile
* Remove buildx.xml (Ant)
* Switch to LGPLv3
* Move text files to Markdown (.md)
* Add Gradle support:
  * Add build.gradle
  * Add gradle-wrapper.jar into the repository (!)
  * Add scripts gradlew (GNU), gradlew.bat (Windows)

# floscher/refactoring
link: https://github.com/floscher/java-getopt/network
* .gitignore
* Remove *.class, *.html, *.jar, *.tar.gz
* Move files around
* Remove Makefile
* Switch to LGPLv3
* Add toplevel Makefile