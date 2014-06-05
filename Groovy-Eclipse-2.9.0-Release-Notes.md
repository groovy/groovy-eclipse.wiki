Groovy Eclipse 2.9.0 Release Notes
==================================

Greclipse 2.9.0 is not yet releases. This document is a work in progress.

##Highlights

### Support for New Versions of the Groovy Compiler

This release of Groovy Eclipse adds support for 
  - Groovy 2.2.x
  - Groovy 2.3.x

Groovy 2.0 and 2.1 are also still supported. Version prior to 2.0 are no longer supported however.
Groovy versions prior to 2.0 are no longer supported.

The Groovy 2.3 and 2.1 compiler come installed by default. The
Groovy 2.0 and 2.2 compiler can be installed from the release update site.

### Java 8 Support

Groovy Eclipse is now compatible with Java 8. To use Java 8 and Groovy together you need to use the Groovy 2.3
compiler on Eclipse 4.4. If you really must you can also use Eclipse 4.3 and install Groovy Eclipse from
the 'e43-j8' update-site.

## Release Update Sites

TODO: decide range of Eclipse versions / sites that will be offered

   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.4
   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.3
   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.3-j8 (Includes the [Java 8 Patch for Eclipse 4.3][2])

### Resolved Issues

The full list of issues resolved for this release:
  - [Resolved for 2.9.0](https://jira.codehaus.org/issues/?jql=project%3DGRECLIPSE%20AND%20fixVersion%3D%222.9.0.Release%22%20AND%20NOT%20%28resolution%3DUnresolved%29)


### Unresolved Issues:

Issues in this list are still unresolved but tagged for 2.9.0. Something should happen to them prior to release and this section
should then be deleted from the wiki page.

  - [2.9.0 TODO List](https://jira.codehaus.org/issues/?jql=project%3DGRECLIPSE%20AND%20fixVersion%3D%222.9.0.Release%22%20AND%20resolution%3DUnresolved)
