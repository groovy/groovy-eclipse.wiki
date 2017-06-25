Greclipse 2.9.2 was released on ___ 2017.

## New and Noteworthy

### Support for new versions of the Groovy Compiler/Runtime
- Groovy 2.5.0 *new*
- Groovy 2.4.12 *new*
- Groovy 2.3.11
- Groovy 2.2.2
- Groovy 2.1.9
- Groovy 2.0.8
- Groovy 1.8.9

### Support for new versions of Eclipse
- Eclipse Oxygen (4.7)
- Eclipse Neon (4.6)
- Eclipse Mars (4.5)

All other supported versions were patched up to the most recent state of their respective maintenance branches.

## Resolved Issues
- [314](https://github.com/groovy/groovy-eclipse/issues/314): unable to install in Neon 3
- [306](https://github.com/groovy/groovy-eclipse/issues/306): Groovy-Eclipse Type Inferencing: Error visiting method run in class xxx
- [313](https://github.com/groovy/groovy-eclipse/issues/313): Misspelling in message displayed
- [303](https://github.com/groovy/groovy-eclipse/issues/303): DSLD tests are not executed for snapshot builds
- [292](https://github.com/groovy/groovy-eclipse/issues/292): Missing code assist in method invocation when no closing bracket present
- [304](https://github.com/groovy/groovy-eclipse/issues/304): Allow contributions to DSLD Classpath Container
- [301](https://github.com/groovy/groovy-eclipse/issues/301): NoSuchMethodException in GroovyExtraInformationHover.extraDocAsHtml
- [122](https://github.com/groovy/groovy-eclipse/issues/122): editor has spurious "abstract method" error on trait methods
- [286](https://github.com/groovy/groovy-eclipse/issues/286): Missing code assist in map-style constructor
- [287](https://github.com/groovy/groovy-eclipse/issues/287): Wrong code assist order in method call completion
- [288](https://github.com/groovy/groovy-eclipse/issues/288): Poor experience with code assist
- [266](https://github.com/groovy/groovy-eclipse/issues/266): Red exclamation mark on build.gradle files
- [123](https://github.com/groovy/groovy-eclipse/issues/123): Incompatibility between Eclipse Code Recommenders and Groovy-Eclipse (restart helps)
- [290](https://github.com/groovy/groovy-eclipse/issues/290): Inconsistent Groovy completion in Default Proposals content assist if only Java Proposals (Code Recommenders) is enabled
- [289](https://github.com/groovy/groovy-eclipse/issues/289): Enable type-aware code assist in map-style constructor call
- [190](https://github.com/groovy/groovy-eclipse/issues/190): Provide Eclipse-Installer/Oomph .setup file for groovy-eclipse development
- [302](https://github.com/groovy/groovy-eclipse/issues/302): GroovyCompletionProposalComputer is unable to return any proposals due to incorrect completion expression
- [297](https://github.com/groovy/groovy-eclipse/issues/297): Update setup-based development instructions
- [285](https://github.com/groovy/groovy-eclipse/issues/285): The literal -1 of type int is out of range
- [284](https://github.com/groovy/groovy-eclipse/issues/284): Can't install on Spring Tool Suite
- [283](https://github.com/groovy/groovy-eclipse/issues/283): PDE build for Mars.2 and Groovy-eclipse
- [281](https://github.com/groovy/groovy-eclipse/issues/281): Bamboo CI builds need repairs
- [277](https://github.com/groovy/groovy-eclipse/issues/277): When I install this plugin, gradle scripts show up with an Error icon.
- [278](https://github.com/groovy/groovy-eclipse/issues/278): confused by annotations on enum values
- [280](https://github.com/groovy/groovy-eclipse/issues/280): Source code for groovy-all (still) not available
- [276](https://github.com/groovy/groovy-eclipse/issues/276): java.lang.NoSuchFieldError: EMPTY_ARRAY error in code navigation and completion with groovy compiler 1.8.9
- [273](https://github.com/groovy/groovy-eclipse/issues/273): Can't install m2e connector in Eclipse Luna
- [275](https://github.com/groovy/groovy-eclipse/issues/275): file associations question
- [187](https://github.com/groovy/groovy-eclipse/issues/187): How to run a groovy script at generate-source phase
- [183](https://github.com/groovy/groovy-eclipse/issues/183): Compile only groovy files
- [156](https://github.com/groovy/groovy-eclipse/issues/156): incremental compiler erroneously removes AST annotations from fields
- [270](https://github.com/groovy/groovy-eclipse/issues/270): Custom AST transformation classes broken
- [257](https://github.com/groovy/groovy-eclipse/issues/257): Eclipse Neon.2 release due to conflicts cannot install groovy-eclipse m2e
- [271](https://github.com/groovy/groovy-eclipse/issues/271): Can't open files since last update
- [274](https://github.com/groovy/groovy-eclipse/issues/274): file associations error
- [268](https://github.com/groovy/groovy-eclipse/issues/268): BigDecimal is not Visible
- [178](https://github.com/groovy/groovy-eclipse/issues/178): ast transformation doesn't work in groovy-java project
- [264](https://github.com/groovy/groovy-eclipse/issues/264): Blank edit control on neon.1
- [262](https://github.com/groovy/groovy-eclipse/issues/262: Unable to compile a maven project since groovy-eclipse feature update
- [261](https://github.com/groovy/groovy-eclipse/issues/261): Cannot complete the install because one or more required items could not be found
- [176](https://github.com/groovy/groovy-eclipse/issues/176): compiler lies about indirectly referenced type can not be resolved
- [166](https://github.com/groovy/groovy-eclipse/issues/166): Compiler does not respect Build Path Access Rules
- [136](https://github.com/groovy/groovy-eclipse/issues/136): Compiler fails on using Constants within annotations

## Update Sites

Use one of the following update sites depending on your version of Eclipse:

- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.7
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.6
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.5
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.4
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.3j8 (includes the [Java 8 patch for Eclipse Kepler](https://wiki.eclipse.org/JDT/Eclipse_Java_8_Support_For_Kepler))
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.3
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.2
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e3.7

Archives of these update sites are also available:

- [org.codehaus.groovy-2.9.2.xx-2017xxxxxxxx-e47-RELEASE-updatesite.zip](https://dist.springsource.org/release/GRECLIPSE/2.9.1/e4.4/org.codehaus.groovy-2.9.1.xx-201411061335-e44-RELEASE-updatesite.zip)
- ...
