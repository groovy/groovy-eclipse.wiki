Groovy Eclipse 2.9.0 Release Notes
==================================

<big>**Greclipse 2.9.0 is not yet released. This document is a work in progress. Anything you 
can currently download or install from here is not yet the final release.**</big>

##Highlights

### Support for New Versions of the Groovy Compiler

This release of Groovy Eclipse supports the following versions of Groovy 
  - Groovy 2.0.7
  - Groovy 2.1.8
  - Groovy 2.2.2 *New*
  - Groovy 2.3.4 *New*

The Groovy 2.3 and 2.1 compiler come installed by default. The
Groovy 2.0 and 2.2 compiler can be installed separately from the release update site.

### Java 8 Support

Groovy Eclipse is now compatible with Java 8. To use Java 8 and Groovy together you need to use the Groovy 2.3
compiler on Eclipse 4.4. If you really must you can also use Eclipse 4.3 and install Groovy Eclipse from
the 'e43-j8' update-site.

### Traits

Groovy Eclipse now supports Traits with the Groovy 2.3 compiler. A trait is like an interface and can be 
implemented by your classes. However, Traits can also have fields and methods. Multiple Traits can be 
composed onto a class without using multiple inheritance and avoiding the "diamond problem".

![traits screenshot](images/traits.png)

More details about traits can be found in the 
[Groovy 2.3 docs](http://beta.groovy-lang.org/docs/groovy-2.3.0/html/documentation/core-traits.html).

### Support for @AnnotationCollector

Greclipse now supports the use of 'AnnotationCollector' [GRECLIPSE-1719](https://jira.codehaus.org/browse/GRECLIPSE-1719)
The AnnotationCollector tranfsform allows creating annotations that serve as aliases for a group of one or more
other annotations.

![AnnotationCollector screenshot](images/annotation-collector.png)

### Content Assist

Content assist is more accurate, it now considers method argument types rather than just the number of arguments 
[GRECLIPSE-1573](https://jira.codehaus.org/browse/GRECLIPSE-1573).

Was:

![Content Assist screenshot 2](images/content-assist-arg-types-2.png)

Now:

![Content Assist screenshot 1](images/content-assist-arg-types-1.png)

## Release Update Sites

Use one of the following update sites depending on your version of Eclipse:

   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.4
   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.3
   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.3-j8 (Includes the [Java 8 Patch for Eclipse 4.3][1])
   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.2
   - http://dist.springsource.org/release/GRECLIPSE/2.9.0/e3.7 (untested, provided 'as is')
   
Zipped archives of these update sites are also available: 

   - [org.codehaus.groovy-2.9.0.xx-201407142235-e44-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.4/org.codehaus.groovy-2.9.0.xx-201407142235-e44-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.0.xx-201407142111-e43j8-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.3-j8/org.codehaus.groovy-2.9.0.xx-201407142111-e43j8-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.0.xx-201407142051-e43-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.3/org.codehaus.groovy-2.9.0.xx-201407142051-e43-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.0.xx-201407142131-e42-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.2/org.codehaus.groovy-2.9.0.xx-201407142131-e42-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.0.xx-201407151439-e37-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.0/e3.7/org.codehaus.groovy-2.9.0.xx-201407151439-e37-RELEASE-updatesite.zip)

### Resolved Issues

The full list of issues resolved for this release:
  - [Resolved for 2.9.0](https://jira.codehaus.org/issues/?jql=project%3DGRECLIPSE%20AND%20fixVersion%3D%222.9.0.Release%22%20AND%20NOT%20%28resolution%3DUnresolved%29)
  
[1]: https://www.eclipse.org/downloads/index-java8.php
