# Groovy Eclipse Wiki

Groovy-Eclipse is a set of Eclipse plugins that provide Eclipse support for Groovy projects.

## News

| Date                | News |
|---------------------|------|
| January 4th, 2018   | _Groovy-Eclipse 2.9.2 released_! [[Groovy-Eclipse 2.2.9 New and Noteworthy|Groovy Eclipse 2.9.2 Release Notes]] |
| November 23rd, 2017 | [Groovy 2.4.13](http://groovy-lang.org/changelogs/changelog-2.4.13.html) support is available in the latest snapshot builds |
| October 6th, 2017   | [Groovy 2.5.0-beta-2](http://groovy-lang.org/changelogs/changelog-2.5.0-beta-2.html) support is available in the latest snapshot builds |
| August 10th, 2017   | Thanks to the Groovy core team, `groovy-eclipse-batch` has new artifacts on [bintray](https://bintray.com/groovy/maven/groovy-eclipse-batch).  [ ![Download](https://api.bintray.com/packages/groovy/maven/groovy-eclipse-batch/images/download.svg) ](https://bintray.com/groovy/maven/groovy-eclipse-batch/_latestVersion) <br> Publication to Maven Central _coming soon_! |
| June 24th, 2017     | [Groovy 2.4.12](http://groovy-lang.org/changelogs/changelog-2.4.12.html) support is available in the latest snapshot builds |
| June 6th, 2017      | [Groovy 2.5.0-beta-1](http://groovy-lang.org/changelogs/changelog-2.5.0-beta-1.html) support is available in the latest snapshot builds |
| April 28th, 2017    | [Groovy 2.4.11](http://groovy-lang.org/changelogs/changelog-2.4.11.html) support is available in the latest snapshot builds |
| April 2nd, 2017     | [Groovy 2.5.0-alpha-1](http://groovy-lang.org/changelogs/changelog-2.5.0-alpha-1.html) support is available in the latest snapshot builds |
| March 20th, 2017    | [Groovy 2.4.10](http://groovy-lang.org/changelogs/changelog-2.4.10.html) support is available in the latest snapshot builds |
| January 27th, 2017  | Groovy-Eclipse snapshot builds for Eclipse 4.7 are available! Update site: http://dist.springsource.org/snapshot/GRECLIPSE/e4.7 *NOTE:* Oxygen M5 or better is highly recommended. |
| March 4th, 2016     | Groovy-Eclipse snapshot builds for Eclipse 4.6 are available! Update site: http://dist.springsource.org/snapshot/GRECLIPSE/e4.6 |
| June 6th, 2015      | Groovy-Eclipse 2.9.2 snapshot builds for Eclipse 4.5 are available, update site http://dist.springsource.org/snapshot/GRECLIPSE/e4.5 |
| November 18th, 2014 | _Groovy-Eclipse 2.9.1 Released_. This release includes support for the latest Groovy 2.3.7, improved to QuickFixes, type inference and other bug fixes. Read more in the [[Groovy Eclipse 2.9.1 Release Notes]] |
| July 17th, 2014     | _Groovy-Eclipse 2.9.0 Released_. This release includes support for the latest Groovy 2.3.4 compiler with features such as Traits. Read more in the [[Groovy Eclipse 2.9.0 Release Notes]] |

## Releases

The latest Groovy-Eclipse release is available from the following Eclipse update sites. To install, point your Eclipse update manager to the update site appropriate for your Eclipse version.

| Eclipse Level              | Release Update Site                                    |
|----------------------------|--------------------------------------------------------|
| 4.7 (Oxygen)               | http://dist.springsource.org/release/GRECLIPSE/e4.7    |
| 4.6 (Neon)                 | http://dist.springsource.org/release/GRECLIPSE/e4.6    |
| 4.5 (Mars)                 | http://dist.springsource.org/release/GRECLIPSE/e4.5    |
| 4.4 (Luna)                 | http://dist.springsource.org/release/GRECLIPSE/e4.4    |
| 4.3 (Kepler)               | http://dist.springsource.org/release/GRECLIPSE/e4.3    |
| 4.3j8 (Kepler with Java 8) | http://dist.springsource.org/release/GRECLIPSE/e4.3-j8 |
| 4.2 and 3.8 (Juno)         | http://dist.springsource.org/release/GRECLIPSE/e4.2    |
| 3.7 (Indigo)               | http://dist.springsource.org/release/GRECLIPSE/e3.7    |

Or, you can choose to install a development build, see below for more update sites.  In general, our development builds are quite stable.

_The install directory must be writable by the current user_. Groovy-Eclipse cannot be installed into a shared install. This includes protected directories on windows like C:\Program Files. For more information [Eclipse Bug 395516](https://bugs.eclipse.org/bugs/show_bug.cgi?id=395516).

## Snapshot Builds

Use one of these update sites to install the latest and greatest Groovy-Eclipse.  Development builds tend to be quite stable (they are not released unless all tests pass). To install, paste the appropriate update site below into your Eclipse update manager, select the artifacts to install and follow the instructions.

| Eclipse Level                    | Snapshot Update Site                                    |
|----------------------------------|---------------------------------------------------------|
| 4.8 (Photon)                     | http://dist.springsource.org/snapshot/GRECLIPSE/e4.8    |
| 4.7 (Oxygen)                     | http://dist.springsource.org/snapshot/GRECLIPSE/e4.7    |
| 4.6 (Neon)                       | http://dist.springsource.org/snapshot/GRECLIPSE/e4.6    |
| 4.5 (Mars)                       | http://dist.springsource.org/snapshot/GRECLIPSE/e4.5    |
| 4.4 (Luna)                       | http://dist.springsource.org/snapshot/GRECLIPSE/e4.4    |
| 4.3j8 (Kepler with Java 8 patch) | http://dist.springsource.org/snapshot/GRECLIPSE/e4.3-j8 |
| 4.3 (Kepler)                     | http://dist.springsource.org/snapshot/GRECLIPSE/e4.3    |
| 4.2 and 3.8 (Juno)               | http://dist.springsource.org/snapshot/GRECLIPSE/e4.2    |
| 3.7 (Indigo)                     | http://dist.springsource.org/snapshot/GRECLIPSE/e3.7    |

## How to Install

Start with a compatible version of Eclipse (available from http://eclipse.org/downloads). Since Groovy-Eclipse relies on Eclipse's Java tooling (the JDT), almost any flavor of Eclipse that includes the JDT will be compatible.  This includes the Java IDE, Classic, RCP, JavaEE, etc.  Flavors such as Eclipse for PHP developers are not compatible because it does not include the JDT.  If you are interested in Grails tooling, then you must install the [Groovy/Grails Tool Suite](http://spring.io/tools).

Once you have a compatible Eclipse installed, then follow these directions to install Groovy-Eclipse:

- Go to: _Help > Software Updates_.
- Change to the _Available Software_ tab.
- Click on _Add Site_.
- Paste the update site URL appropriate for your version of Eclipse and click _OK_.  You should see a "Groovy Update Site" entry in the list of update sites.  Expand and select the Groovy-Eclipse Plugin feature.
- Click _Install_ and follow the prompts.
- Restart when asked.
- Rejoice!  You installed the Groovy-Eclipse tooling.

## Developer Resources

- Source code hosted on [GitHub](https://github.com/groovy/groovy-eclipse)
- [Groovy-Eclipse development bootstrapping](https://github.com/groovy/groovy-eclipse/blob/master/docs/Getting-Started-with-Groovy-Eclipse-Source-Code.md)
- How to [[update the Groovy Compiler/Runtime version|Updating the groovy in groovy eclipse]]
- Overview of [[Groovy Eclipse Architecture]]
- The [Bamboo CI Server for Groovy-Eclipse](https://build.springsource.org/browse/GRECLIPSE)
- How to [[Build the Maven Batch Compiler|Building Maven Batch Compiler]]
