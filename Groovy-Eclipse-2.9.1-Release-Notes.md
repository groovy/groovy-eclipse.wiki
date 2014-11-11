Groovy Eclipse 2.9.1 Release Notes
==================================

Greclipse 2.9.1 was released on (TBD, not yet released).

### Resolved Issues

The full list of issues resolved for this release:
  - [Resolved for 2.9.1](https://jira.codehaus.org/issues/?jql=project%3DGRECLIPSE%20AND%20fixVersion%3D%222.9.1.Release%22%20AND%20NOT%20%28resolution%3DUnresolved%29)

##Highlights

### Support for New Versions of the Groovy Compiler

This release of Groovy Eclipse supports the following versions of Groovy 
  - Groovy 2.0.7
  - Groovy 2.1.8
  - Groovy 2.2.2
  - Groovy 2.3.7 *New*

The Groovy 2.3 and 2.1 compiler come installed by default. The
Groovy 2.0 and 2.2 compiler can be installed separately from the release update site.

### Java 8 Support

Groovy Eclipse is now compatible with Java 8. To use Java 8 and Groovy together you need to use the Groovy 2.3
compiler on Eclipse 4.4. If you really must you can also use Eclipse 4.3 and install Groovy Eclipse from
the 'e43-j8' update-site.

### Extended map support

Map keys are highlighted as strings in map initialization expression.

![Map key highlighting screenshot](images/2.9.1/map-key-highlight.png)

The type of map values accessed in Groovy style can be inferred.

![Map value type inference screenshot](images/2.9.1/map-value-type-inference.png)

### Quick fixes

New quick fix is added for type imports:

![Import type screenshot](images/2.9.1/quick-fix-import-type.png)

And for class casting:

![Add cast screenshot](images/2.9.1/quick-fix-add-cast.png)

### Type casting

No need for type casting inside **instanceof** blocks.

![Map value type inference screenshot](images/2.9.1/inside-instanceof.png)

### Type inference

Several problems with type inference were fixed for generic methods and closure parameters.

![Closure parameter type inference screenshot](images/2.9.1/type-inference-closure.png)

### Formatting

Some of renaming and indentation issues were fixed.

### Content assist

Content assist support was added for static imports:

![Content assist for static imports screenshot](images/2.9.1/static-import-assist.png)

Proposals order now adjusted to become more handy:

![Content assist order screenshot](images/2.9.1/content-assist-order.png)

### Compilation

Some annoying problems with classpath and incremental builds were resolved.

## Release Update Sites

Use one of the following update sites depending on your version of Eclipse:

   - http://dist.springsource.org/release/GRECLIPSE/2.9.1/e4.4
   - http://dist.springsource.org/release/GRECLIPSE/2.9.1/e4.3
   - http://dist.springsource.org/release/GRECLIPSE/2.9.1/e4.3-j8 (Includes the [Java 8 Patch for Eclipse 4.3][1])
   - http://dist.springsource.org/release/GRECLIPSE/2.9.1/e4.2
   - http://dist.springsource.org/release/GRECLIPSE/2.9.1/e3.7 (untested, provided 'as is')
   
Zipped archives of these update sites are also available: 

   - [org.codehaus.groovy-2.9.1.xx-201411061335-e44-RELEASE-updatesite.zip](https://build.spring.io/browse/GRECLIPSE-E44P-43/artifact/JOB1/Zipped-Update-Site/org.codehaus.groovy-2.9.1.xx-201411061335-e44-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.1.xx-201411061342-e43j8-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.1/e4.3-j8/org.codehaus.groovy-2.9.1.xx-201411061342-e43j8-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.1.xx-201411061336-e43-RELEASE-updatesite.zip](https://build.spring.io/browse/GRECLIPSE-E43P-23/artifact/JOB1/Zipped-Update-Site/org.codehaus.groovy-2.9.1.xx-201411061336-e43-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.1.xx-201411061336-e42-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.1/e4.2/org.codehaus.groovy-2.9.1.xx-201411061336-e42-RELEASE-updatesite.zip)
   - [org.codehaus.groovy-2.9.1.xx-201411061404-e37-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.1/e3.7/org.codehaus.groovy-2.9.1.xx-201411061404-e37-RELEASE-updatesite.zip)
  
[1]: https://www.eclipse.org/downloads/index-java8.php
