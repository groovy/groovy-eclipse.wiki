- [5.4.0](#540)
- [5.3.0](#530)
- [5.2.0](#520)
- [5.1.0](#510)
- [5.0.0](#500)
- [4.9.0](#490)
- [4.8.0](#480)
- [4.7.0](#470)
- [4.6.0](#460)
- [4.5.0](#450)
- [4.4.0](#440)
- [4.3.0](#430)
- [4.2.0](#420)
- [4.1.0](#410)
- [4.0.0](#400)
- [3.9.0](#390)
- [3.8.0](#380)
- [3.7.0](#370)
- [3.6.0](#360)
- [3.5.0](#350)
- [3.4.0](#340)
- [3.3.0](#330)
- [3.2.0](#320)
- [3.1.0](#310)
- [3.0.0](#300)
- [2.9.2](#292)
- [2.9.1](#291)
- [2.9.0](#290)


# 5.4.0

Greclipse 5.4.0 was released on June 30th 2024.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 5.0.0-alpha-9
- Groovy 4.0.22
- Groovy 3.0.22

  :clipboard: The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.32 (2024-06)

### Support for Java 22

As of Eclipse 4.32, [Java 22 is supported](https://www.eclipse.org/eclipse/news/4.32/jdt.php).  It can be combined with Groovy 4 or 5.


### Compiler Fixes

- backport fixes and tests

  [GROOVY-6954](https://github.com/groovy/groovy-eclipse/commit/972d34ab7b4c78a2612e2e5f38a266e813a1330c)
  [GROOVY-11319](https://github.com/groovy/groovy-eclipse/commit/2927b89bf4d45257997178279f912231b31050ec)
  [GROOVY-11352](https://github.com/groovy/groovy-eclipse/commit/2f03b940021ff377a0965890e42a7475c9000ffc)
  [GROOVY-11356](https://github.com/groovy/groovy-eclipse/commit/edb36c046884aa1b7a00ca8d73abddd9d397f903)
  [GROOVY-11358](https://github.com/groovy/groovy-eclipse/commit/9c8fc21abc58263d43b17f1d5aab119b8be4d862)
  [GROOVY-11374](https://github.com/groovy/groovy-eclipse/commit/7a98df59f6521179da2213c74eaf05e969550cad)
  [GROOVY-11376](https://github.com/groovy/groovy-eclipse/commit/972d34ab7b4c78a2612e2e5f38a266e813a1330c)


### Syntax Highlighting and Type Inferencing

- inaccessible fields and properties

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/732ac069-86a3-461c-adfb-fa28dcf7c8b7)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/6de00838-cf85-42fe-9f00-61a5b777db45)

- lazy-init static field

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/c9f5b479-62e2-4ff9-85f7-b7d0bcce8f97)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/e82a855a-4169-47e3-b25b-4b0bf20dbed1)

- `metaClass` property write

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/e6b4c5a0-8185-44e4-9ec1-97bbd1985d98)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/6bdc288c-8afb-4315-95e5-439285d3c31a)

- `empty` property of delegate map

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/75445ccb-310a-4d15-a49f-f6df678d456e)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/863046fa-d505-4f46-873c-ef990bb6c532)

- `this.field` reference within map-based type

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/a76fd8ab-7938-4747-b9c0-4e4a9916bd83)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/a58f2fb0-18c9-48ad-84ce-50dc01ba9d35)

- reference to public field of map-based type

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/153babb0-40e9-4095-aced-6373897caeb0)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/67b715e3-6f7f-4fc4-ab0c-a18bd0e1b44d)

-  package-private field of map-based, other-package subclass

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/895485cc-5ebd-4a5f-85ce-7bddb3db2f13)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/916f0ab9-f886-41fb-a4d8-c7e9639db536)

- other-package reference to package-private field

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/b64986ef-432a-4592-9f2f-a4c85b9a12e6)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/f8796740-3c32-4a5f-9b2f-df84f2a51688)

- same-unit subclass

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/865ba67a-e6d2-4747-94f9-8247a4bdbbcf)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/a82cd619-9c04-401a-8c66-05e8ce956c99)

- property or attribute expression within binary expression

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/b6645f33-f0e8-4e4a-803c-e2e804f32b3a)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/95ba1f24-0abd-487d-bc8f-3975f12a3ffd)

- type-checked `metaClass` property

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/977d3a33-77ae-4fa2-9c83-ba94d7ee4dd4)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/ca8f11dd-2f5d-4308-8556-4e1db6660c2c)

- dynamic name selector

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/939e368a-0a58-4959-b53c-b273f37eda7a)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/d177dc8b-f06f-4a36-9407-2d5524ab7414)

- closure properties

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/1572c448-2fb3-490c-b3fa-8d652287db71)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/7eeeb8e1-aab0-4952-9821-d0b995c94dd5)

- static owner and delegate of closure

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/f12ddb65-b2c2-4729-89dc-4ddaad5b504d)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/fb085027-af70-48ff-ad83-9c1bafaaed85)

- outer class field vs. dynamic property

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/faaae47e-3f49-49d9-8c86-5a2400e4b7c0)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/8c57a28f-92e2-4da8-a71f-087247544549)

- array `clone()` method

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/472e0b0c-8421-4367-acbf-7212f9cb75d8)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/26bd9293-b438-42ce-9789-ae3351123cad)


## Resolved Issues

- [1548](https://github.com/groovy/groovy-eclipse/issues/1548): Add support for Java 22
- [1565](https://github.com/groovy/groovy-eclipse/issues/1565): Add support for Groovy 4.0.21
- [1566](https://github.com/groovy/groovy-eclipse/issues/1566): Organize Imports drops import for same-unit inner class
- [1567](https://github.com/groovy/groovy-eclipse/issues/1567): Fix type inferencing and syntax highlighting for inaccessible fields and properties
- [1568](https://github.com/groovy/groovy-eclipse/issues/1568): Add support for Eclipse 4.32 (2024-06)
- [1569](https://github.com/groovy/groovy-eclipse/issues/1569): Fix type inferencing and syntax highlighting for lazy-init static field
- [1570](https://github.com/groovy/groovy-eclipse/issues/1570): Fix type inferencing and code navigation for `metaClass` property write
- [1571](https://github.com/groovy/groovy-eclipse/issues/1571): Fix type inferencing and syntax highlighting for `empty` property of delegate map
- [1572](https://github.com/groovy/groovy-eclipse/issues/1572): Fix type inferencing and syntax highlighting for `this.field` reference within map-based type
- [1573](https://github.com/groovy/groovy-eclipse/issues/1573): Fix type inferencing and syntax highlighting for reference to public field of map-based type
- [1574](https://github.com/groovy/groovy-eclipse/issues/1574): Fix type inferencing and syntax highlighting for package-private field of map-based, other-package subclass
- [1575](https://github.com/groovy/groovy-eclipse/issues/1575): Fix type inferencing and syntax highlighting for other-package reference to package-private field
- [1576](https://github.com/groovy/groovy-eclipse/issues/1576): Fix type inferencing and syntax highlighting for same-unit subclass
- [1578](https://github.com/groovy/groovy-eclipse/issues/1578): Fix source range for property or attribute expression within binary expression
- [1579](https://github.com/groovy/groovy-eclipse/issues/1579): Fix syntax highlighting and code navigation for type-checked `metaClass` property
- [1580](https://github.com/groovy/groovy-eclipse/issues/1580): Fix source range for dynamic name selector
- [1582](https://github.com/groovy/groovy-eclipse/issues/1582): Fix type inferencing and syntax highlighting for closure properties
- [1583](https://github.com/groovy/groovy-eclipse/issues/1583): Fix type inferencing and syntax highlighting for static owner and delegate of closure
- [1584](https://github.com/groovy/groovy-eclipse/issues/1584): Fix type inferencing and syntax highlighting for outer class field vs. dynamic property
- [1586](https://github.com/groovy/groovy-eclipse/issues/1586): Add support for Groovy 4.0.22
- [1587](https://github.com/groovy/groovy-eclipse/issues/1587): Add support for Groovy 3.0.22
- [1588](https://github.com/groovy/groovy-eclipse/issues/1588): Javadoc hover for method of parameterized type
- [1589](https://github.com/groovy/groovy-eclipse/issues/1589): Fix type inferencing for array `clone()` method


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.32
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.31
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.30
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.29
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.28
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.27
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.26
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.19

Archives of these update sites are also available:
- [org.codehaus.groovy-5.4.0.v202406302347-e2406-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.32/org.codehaus.groovy-5.4.0.v202406302347-e2406-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302322-e2403-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.31/org.codehaus.groovy-5.4.0.v202406302322-e2403-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302315-e2312-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.30/org.codehaus.groovy-5.4.0.v202406302315-e2312-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302310-e2309-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.29/org.codehaus.groovy-5.4.0.v202406302310-e2309-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302304-e2306-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.28/org.codehaus.groovy-5.4.0.v202406302304-e2306-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302300-e2303-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.27/org.codehaus.groovy-5.4.0.v202406302300-e2303-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302254-e2212-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.26/org.codehaus.groovy-5.4.0.v202406302254-e2212-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302249-e2209-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.25/org.codehaus.groovy-5.4.0.v202406302249-e2209-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302245-e2206-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.24/org.codehaus.groovy-5.4.0.v202406302245-e2206-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302241-e2203-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.23/org.codehaus.groovy-5.4.0.v202406302241-e2203-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302236-e2112-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.22/org.codehaus.groovy-5.4.0.v202406302236-e2112-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302230-e2109-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.21/org.codehaus.groovy-5.4.0.v202406302230-e2109-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302225-e2106-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.20/org.codehaus.groovy-5.4.0.v202406302225-e2106-updatesite.zip)
- [org.codehaus.groovy-5.4.0.v202406302215-e2103-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.4.0/e4.19/org.codehaus.groovy-5.4.0.v202406302215-e2103-updatesite.zip)


# 5.3.0

Greclipse 5.3.0 was released on March 31st 2024.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 5.0.0-alpha-7
- Groovy 4.0.20
- Groovy 3.0.21

  :clipboard: The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.31 (2024-03)

### Compiler Fixes

- backport fixes and tests

  [GROOVY-8164](https://github.com/groovy/groovy-eclipse/commit/e6ea331d3b395d297690002233654368774dde5f)
  [GROOVY-9803](https://github.com/groovy/groovy-eclipse/commit/64dfe081f89ff29cd02b0935c5570501e8e73402)
  [GROOVY-10974](https://github.com/groovy/groovy-eclipse/commit/64dfe081f89ff29cd02b0935c5570501e8e73402)
  [GROOVY-10975](https://github.com/groovy/groovy-eclipse/commit/64dfe081f89ff29cd02b0935c5570501e8e73402)
  [GROOVY-11241](https://github.com/groovy/groovy-eclipse/commit/64dfe081f89ff29cd02b0935c5570501e8e73402)
  [GROOVY-11259](https://github.com/groovy/groovy-eclipse/commit/64dfe081f89ff29cd02b0935c5570501e8e73402)
  [GROOVY-11268](https://github.com/groovy/groovy-eclipse/commit/e6ea331d3b395d297690002233654368774dde5f)
  [GROOVY-11290](https://github.com/groovy/groovy-eclipse/commit/e7ff87ca3724185ea83b70e34a2e004e6e4b0b05)
  [GROOVY-11313](https://github.com/groovy/groovy-eclipse/commit/2b8625bed018b530a3425f8d9a885f0643073a5f)

### Content Assist

- DSLD completion proposals (#1531)

- Code hover for advanced assignment or `instanceof` cases (#1534)

- JUnit test find when method with default arguments is present (#1542)

- Javadoc for property completion proposals (#1543)

- Import Type quick fix for unresolved annotation (#1546)

- Improve content-assist support for JUnit 5 (#1549)

- Code select and organize imports for `@NamedParam` in the presence of `@NamedVariant` (#1556)

- Type Hierarchy interfaces (#1560)

- Creating proposals from type built with newer java target (#1561)

- Proposals with exact-match text are promoted (#1562)

- Code hover for member of type variable element (#1563)

### Syntax Highlighting and Type Inferencing

- class reference to non-static method

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/521da84a-d01a-4eaa-a5b2-a755782fb1ae)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/4b3858b0-df78-4640-920b-760b90117322)

- `@Delegate`

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/a2c10f70-4090-402a-9d81-5bbbfa3472c4)

  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/4301945e-0b3a-4bd5-b431-dfaf0c6c0dfc)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/e6cc0b05-e55f-4593-ac26-7d2981caab3c)

- trait static method referenced from static method

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/ca64edb8-488c-40bb-971a-dbc1f281b062)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/cdd41a87-6b4f-44aa-b701-6391d9e60f4d)

- static trait field reference in static method

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/ecbeff24-4190-4ece-934b-2a681aefe5e9)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/26385d97-ddb0-4dd2-a255-487c57a4d2fd)

- `this` in trait static context

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/bdfaec46-d95b-49d2-a953-8b8a3ec3e6b4)

  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/c1f14ceb-30dd-4aec-b47b-ecc1eec33eb7)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/e5dc0163-d6e6-45b1-9a43-059ff0b54d98)

- method with extension property of same name

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/3e38a4aa-293e-45d5-9129-57aa9ad418b2)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/65a45cc7-6ec4-4c53-be13-3db71acc3d5d)

- trait closures

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/8937714d-d5ec-4acb-8b5c-c268a50a0a96)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/995ce9a1-8a04-4709-b415-d13dcf4030e6)

- indirect private field reference

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/68239d60-6f24-4b2c-927b-d2cf89d57a27)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/b7c8a209-7ebc-4a51-b1be-80b5efbd0df3)

- type variable with multiple bounds

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/416f98dc-3774-4178-8b86-cc4a355013c2)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/d8df8727-fb53-4bfd-b130-a2a1360d3360)


## Resolved Issues

- [1527](https://github.com/groovy/groovy-eclipse/issues/1527): Fix type inferencing for class reference to non-static method
- [1528](https://github.com/groovy/groovy-eclipse/issues/1528): Fix type inferencing and syntax highlighting for `@Delegate`
- [1530](https://github.com/groovy/groovy-eclipse/issues/1530): Fix type inferencing and syntax highlighting for trait static method referenced from static method
- [1531](https://github.com/groovy/groovy-eclipse/issues/1531): DSLD completion proposals are missing or duplicated
- [1532](https://github.com/groovy/groovy-eclipse/issues/1532): Add support for Groovy 4.0.18
- [1534](https://github.com/groovy/groovy-eclipse/issues/1534): Improve code hover for advanced assignment or `instanceof` cases
- [1538](https://github.com/groovy/groovy-eclipse/issues/1538): `isScript` property tester fails for unit with parse error
- [1539](https://github.com/groovy/groovy-eclipse/issues/1539): Fix syntax highlighting for static trait field reference in static method
- [1540](https://github.com/groovy/groovy-eclipse/issues/1540): Fix syntax highlighting for `this` in trait static context
- [1542](https://github.com/groovy/groovy-eclipse/issues/1542): JUnit test find fails when method with default arguments is present
- [1543](https://github.com/groovy/groovy-eclipse/issues/1543): Javadoc for property completion proposals
- [1544](https://github.com/groovy/groovy-eclipse/issues/1544): NoSuchMethodError when using m2e snapshot version 2.4.300.20240204-1616
- [1545](https://github.com/groovy/groovy-eclipse/issues/1545): Fix type inferencing and syntax highlighting for method with extension property of same name
- [1546](https://github.com/groovy/groovy-eclipse/issues/1546): Import Type quick fix for unresolved annotation
- [1547](https://github.com/groovy/groovy-eclipse/issues/1547): Add support for Eclipse 4.31 (2024-03)
- [1549](https://github.com/groovy/groovy-eclipse/issues/1549): Improve content-assist support for JUnit 5
- [1550](https://github.com/groovy/groovy-eclipse/issues/1550): Add support for Groovy 4.0.19
- [1551](https://github.com/groovy/groovy-eclipse/issues/1551): Add support for Groovy 3.0.21
- [1552](https://github.com/groovy/groovy-eclipse/issues/1552): Fix type inferencing and syntax highlighting for trait closures
- [1556](https://github.com/groovy/groovy-eclipse/issues/1556): Fix code select and organize imports for `@NamedParam` in the presence of `@NamedVariant`
- [1557](https://github.com/groovy/groovy-eclipse/issues/1557): Add support for Groovy 4.0.20
- [1559](https://github.com/groovy/groovy-eclipse/issues/1559): Fix type inferencing and syntax highlighting for indirect private field reference
- [1560](https://github.com/groovy/groovy-eclipse/issues/1560): Type Hierarchy is missing interfaces
- [1561](https://github.com/groovy/groovy-eclipse/issues/1561): Error creating proposals from type built with newer java target
- [1562](https://github.com/groovy/groovy-eclipse/issues/1562): Content-assist proposals with exact-match text are not promoted
- [1563](https://github.com/groovy/groovy-eclipse/issues/1563): Compute hover fails for member of type variable element
- [1564](https://github.com/groovy/groovy-eclipse/issues/1564): Fix type inferencing and syntax highlighting for type variable with multiple bounds


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.31
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.30
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.29
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.28
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.27
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.26
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.19

Archives of these update sites are also available:
- [org.codehaus.groovy-5.3.0.v202403311524-e2403-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.31/org.codehaus.groovy-5.3.0.v202403311524-e2403-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311518-e2312-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.30/org.codehaus.groovy-5.3.0.v202403311518-e2312-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311514-e2309-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.29/org.codehaus.groovy-5.3.0.v202403311514-e2309-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311501-e2306-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.28/org.codehaus.groovy-5.3.0.v202403311501-e2306-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311455-e2303-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.27/org.codehaus.groovy-5.3.0.v202403311455-e2303-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311448-e2212-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.26/org.codehaus.groovy-5.3.0.v202403311448-e2212-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311440-e2209-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.25/org.codehaus.groovy-5.3.0.v202403311440-e2209-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311436-e2206-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.24/org.codehaus.groovy-5.3.0.v202403311436-e2206-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311431-e2203-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.23/org.codehaus.groovy-5.3.0.v202403311431-e2203-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311427-e2112-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.22/org.codehaus.groovy-5.3.0.v202403311427-e2112-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311423-e2109-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.21/org.codehaus.groovy-5.3.0.v202403311423-e2109-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311419-e2106-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.20/org.codehaus.groovy-5.3.0.v202403311419-e2106-updatesite.zip)
- [org.codehaus.groovy-5.3.0.v202403311410-e2103-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.3.0/e4.19/org.codehaus.groovy-5.3.0.v202403311410-e2103-updatesite.zip)


# 5.2.0

Greclipse 5.2.0 was released on December 31st 2023.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 5.0.0-alpha-4
- Groovy 4.0.17
- Groovy 3.0.20

  :clipboard: The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.30 (2023-12)

### Support for Java 21

As of Eclipse 4.30, [Java 21 is supported](https://www.eclipse.org/eclipse/news/4.30/jdt.php).  It can be combined with Groovy 4 or 5.

### Compiler Fixes

- backport fixes and tests

  [GROOVY-8065](https://github.com/groovy/groovy-eclipse/commit/596bd729191d995e2c709d57c7dd438d7348c611)
  [GROOVY-8254](https://github.com/groovy/groovy-eclipse/commit/bd781ad1e9e3ab2aa88d26aba13e76db63395716)
  [GROOVY-10651](https://github.com/groovy/groovy-eclipse/commit/6e1a63845e5c36d64b77c3cb03ba009443e2a33c)
  [GROOVY-10671](https://github.com/groovy/groovy-eclipse/commit/6e1a63845e5c36d64b77c3cb03ba009443e2a33c)
  [GROOVY-11046](https://github.com/groovy/groovy-eclipse/commit/403f3fc6e42858fc087037ebf0d0a67af24ca674)

- JSR 045 (SMAP) support -- _experimental_

For any source not located in the proper folder for its package, debug info will be written to the class file to indicate the source location.

### Syntax Highlighting and Type Inferencing

- attribute expression

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/9118baa1-7cf4-4e56-ac15-86f96cd23709)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/84b35504-b406-4940-8bf3-d5f7da675b07)

- qualified `super` expression

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/6547e329-8434-4b64-927a-b2c5066d2d13)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/10cc37d5-cf9c-4fcb-bc8c-3bb318f9ab3a)

- type-checked anonymous inner class

  Current:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/ff5040dd-ee2e-4377-95e5-f44c80f3e69a)

  Previous:<br/>
  ![](https://github.com/groovy/groovy-eclipse/assets/18193802/51f914fa-25d8-4b9e-b548-cc27321902c7)


## Resolved Issues

- [1513](https://github.com/groovy/groovy-eclipse/issues/1513): Add support for Eclipse 4.30 (2023-12)
- [1514](https://github.com/groovy/groovy-eclipse/issues/1514): Add support for Java 21
- [1515](https://github.com/groovy/groovy-eclipse/issues/1515): No declaration found for class
- [1517](https://github.com/groovy/groovy-eclipse/issues/1517): Editor fails for source with unresolved dependencies
- [1518](https://github.com/groovy/groovy-eclipse/issues/1518): Editor quick assist "Exchange left and right operands" fails for static compiler optimizations
- [1521](https://github.com/groovy/groovy-eclipse/issues/1521): Add support for Groovy 4.0.16
- [1522](https://github.com/groovy/groovy-eclipse/issues/1522): Fix syntax highlighting for attribute expression
- [1523](https://github.com/groovy/groovy-eclipse/issues/1523): Fix type inferencing for type-checked anonymous inner class
- [1524](https://github.com/groovy/groovy-eclipse/issues/1524): Add support for Groovy 3.0.20
- [1525](https://github.com/groovy/groovy-eclipse/issues/1525): Add support for Groovy 4.0.17
- [1526](https://github.com/groovy/groovy-eclipse/issues/1526): Fix type inferencing and syntax highlighting for qualified `super` expression


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.30
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.29
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.28
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.27
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.26
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.19

Archives of these update sites are also available:
- [org.codehaus.groovy-5.2.0.v202312311738-e2312-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.30/org.codehaus.groovy-5.2.0.v202312311738-e2312-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311731-e2309-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.29/org.codehaus.groovy-5.2.0.v202312311731-e2309-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311724-e2306-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.28/org.codehaus.groovy-5.2.0.v202312311724-e2306-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311717-e2303-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.27/org.codehaus.groovy-5.2.0.v202312311717-e2303-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311710-e2212-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.26/org.codehaus.groovy-5.2.0.v202312311710-e2212-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311704-e2209-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.25/org.codehaus.groovy-5.2.0.v202312311704-e2209-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311659-e2206-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.24/org.codehaus.groovy-5.2.0.v202312311659-e2206-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311653-e2203-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.23/org.codehaus.groovy-5.2.0.v202312311653-e2203-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311649-e2112-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.22/org.codehaus.groovy-5.2.0.v202312311649-e2112-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311642-e2109-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.21/org.codehaus.groovy-5.2.0.v202312311642-e2109-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311637-e2106-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.20/org.codehaus.groovy-5.2.0.v202312311637-e2106-updatesite.zip)
- [org.codehaus.groovy-5.2.0.v202312311628-e2103-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.2.0/e4.19/org.codehaus.groovy-5.2.0.v202312311628-e2103-updatesite.zip)


# 5.1.0

Greclipse 5.1.0 was released on September 29th 2023.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 5.0.0-alpha-2
- Groovy 4.0.15
- Groovy 3.0.19

  :clipboard: The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.29 (2023-09)

### Compiler Fixes

- backport fixes and tests

  [GROOVY-8096](https://github.com/groovy/groovy-eclipse/commit/a51a8c0a93ae036530539cfd1119e97f95498fd7)
  [GROOVY-8219](https://github.com/groovy/groovy-eclipse/commit/6f1419f151c4c51bc4a905bc184fe4bf96b8b70c)
  [GROOVY-8859](https://github.com/groovy/groovy-eclipse/commit/240d2d38046ef89d30bb85ac4db012a3ff686e48)
  [GROOVY-9510](https://github.com/groovy/groovy-eclipse/commit/e2c2144a6409f84c32e77b3abeee17778cfed22d)
  [GROOVY-10192](https://github.com/groovy/groovy-eclipse/commit/e2c2144a6409f84c32e77b3abeee17778cfed22d)
  [GROOVY-10192](https://github.com/groovy/groovy-eclipse/commit/67588cde96534b438b87210383ec301b2d3defca) (pt.2)
  [GROOVY-10192](https://github.com/groovy/groovy-eclipse/commit/95a5bf9e861f613cbb4abab16d74e7391dcdca7e) (pt.3)
  [GROOVY-10192](https://github.com/groovy/groovy-eclipse/commit/c3c2fd97246544c9202ea265b8dbb630b777fb9c) (pt.4)
  [GROOVY-10756](https://github.com/groovy/groovy-eclipse/commit/7ab6540c20868d091c1675081fa2307bb3d92ad8)
  [GROOVY-10807](https://github.com/groovy/groovy-eclipse/commit/3ac50837a553762ab27bd2d2ee64f447fac4db27)
  [GROOVY-10861](https://github.com/groovy/groovy-eclipse/commit/91abfb747ea58be816297b6dd3a719997595effc)
  [GROOVY-10975](https://github.com/groovy/groovy-eclipse/commit/045b29ebcd3bf66e5f805bfef01fa294b826f205)
  [GROOVY-11010](https://github.com/groovy/groovy-eclipse/commit/306c4962687b014075fdb661b97e5f8bb67ab4b3)
  [GROOVY-11142](https://github.com/groovy/groovy-eclipse/commit/6f1419f151c4c51bc4a905bc184fe4bf96b8b70c)
  [GROOVY-11168](https://github.com/groovy/groovy-eclipse/commit/9418c302fafebd9742ae6d5da0aabe1ff8f74aa7)
  [GROOVY-11178](https://github.com/groovy/groovy-eclipse/commit/653f746d309f2d100adef5487b397df1b157a0a0)

### Debug Support

- debug expression support for primitive variables

- debug expression support for method references

- detail formatter and logical structure support for same-package type references

- exclude unreferenced imports for evaluation expressions and conditional breakpoints

:clipboard: Groovy debug support can be disabled by setting system property `eclipse.groovy.debug` to false.

### Syntax Highlighting and Type Inferencing

- script containing class that extends `Script`

- closure annotation attributes

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/258664700-a1a9686e-687b-4c17-a87f-a103f00c8355.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/258663811-57393e48-1818-4dc3-8c7f-c7c662c496ec.png)

- `trait` properties and methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/264060767-91a8a9ea-3558-4796-bff0-adff1557db1a.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/264051167-7922cb3b-d46d-42e6-928d-9970219d2f73.png)

- `groovy-contracts`

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/260575255-a3f0ba7c-0f88-40be-84d6-a8b4c4cdd074.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/260574736-61eedb63-562b-4fe7-b3c7-90c60b79cf3c.png)


## Resolved Issues

- [1491](https://github.com/groovy/groovy-eclipse/issues/1491): Fix debug expression support for primitive variables
- [1492](https://github.com/groovy/groovy-eclipse/issues/1492): Fix debug expression support for method references
- [1493](https://github.com/groovy/groovy-eclipse/issues/1493): Fix detail formatter and logical structure support for same-package type references
- [1494](https://github.com/groovy/groovy-eclipse/issues/1494): Add support for [Eclipse 4.29 (2023-09)](https://www.eclipse.org/eclipse/news/4.29)
- [1496](https://github.com/groovy/groovy-eclipse/issues/1496): Exclude unreferenced imports for evaluation expressions and conditional breakpoints
- [1497](https://github.com/groovy/groovy-eclipse/issues/1497): Fix code hover for closure annotation attributes
- [1501](https://github.com/groovy/groovy-eclipse/issues/1501): Fix type inferencing, syntax highlighting and code completion for `groovy-contracts`
- [1503](https://github.com/groovy/groovy-eclipse/issues/1503): Fix auto completion and code navigation for script containing class that extends `Script`
- [1504](https://github.com/groovy/groovy-eclipse/issues/1504): Add support for Groovy 3.0.19
- [1505](https://github.com/groovy/groovy-eclipse/issues/1505): Add support for Groovy 4.0.14
- [1509](https://github.com/groovy/groovy-eclipse/issues/1509): Trait properties and methods ignored
- [1510](https://github.com/groovy/groovy-eclipse/issues/1510): Add support for Groovy 4.0.15
- [1511](https://github.com/groovy/groovy-eclipse/issues/1511): Cross-project or library searching fails to find type references for star imports or qualified names
- [1512](https://github.com/groovy/groovy-eclipse/issues/1512): Fix code hover and navigation for type annotations


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.29
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.28
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.27
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.26
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.19

Archives of these update sites are also available:
- [org.codehaus.groovy-5.1.0.v202309291934-e2309-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.29/org.codehaus.groovy-5.1.0.v202309291934-e2309-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291928-e2306-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.28/org.codehaus.groovy-5.1.0.v202309291928-e2306-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291924-e2303-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.27/org.codehaus.groovy-5.1.0.v202309291924-e2303-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291919-e2212-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.26/org.codehaus.groovy-5.1.0.v202309291919-e2212-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291910-e2209-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.25/org.codehaus.groovy-5.1.0.v202309291910-e2209-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291851-e2206-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.24/org.codehaus.groovy-5.1.0.v202309291851-e2206-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291843-e2203-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.23/org.codehaus.groovy-5.1.0.v202309291843-e2203-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291839-e2112-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.22/org.codehaus.groovy-5.1.0.v202309291839-e2112-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291834-e2109-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.21/org.codehaus.groovy-5.1.0.v202309291834-e2109-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291830-e2106-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.20/org.codehaus.groovy-5.1.0.v202309291830-e2106-updatesite.zip)
- [org.codehaus.groovy-5.1.0.v202309291822-e2103-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.1.0/e4.19/org.codehaus.groovy-5.1.0.v202309291822-e2103-updatesite.zip)


# 5.0.0

Greclipse 5.0.0 was released on June 30th 2023.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 5.0.0 (pre-alpha)
- Groovy 4.0.13
- Groovy 3.0.18

  :clipboard: Support for Groovy 2.5 has been dropped.  Groovy 3.0 is now included by default.

  :clipboard: The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.28 (2023-06)

  :clipboard: Support for Eclipse 4.9 through 4.18 has been dropped.

### Support for Java 20

As of Eclipse 4.28, [Java 20 is supported](https://www.eclipse.org/eclipse/news/4.28/jdt.php#Java_20).  It can be combined with Groovy 4 or 5.

### Compiler Fixes

- backport fixes and tests

  [GROOVY-9910](https://github.com/groovy/groovy-eclipse/commit/ec79e32bd33f8294614a26e66240b99f2cd93cae)
  [GROOVY-10072](https://github.com/groovy/groovy-eclipse/commit/ec79e32bd33f8294614a26e66240b99f2cd93cae)
  [GROOVY-10372](https://github.com/groovy/groovy-eclipse/commit/ec79e32bd33f8294614a26e66240b99f2cd93cae)
  [GROOVY-10592](https://github.com/groovy/groovy-eclipse/commit/f359f84851ace6f67f015db70b48f705a4892b71)
  [GROOVY-10695](https://github.com/groovy/groovy-eclipse/commit/f359f84851ace6f67f015db70b48f705a4892b71)
  [GROOVY-11056](https://github.com/groovy/groovy-eclipse/commit/98135b353ad1f3f7409f0d492a8f17db8b1c4fca)
  [GROOVY-11057](https://github.com/groovy/groovy-eclipse/commit/f95dabb5a25a0b0c53cccdd6cf42f6fbf722eb02)
  [GROOVY-11063](https://github.com/groovy/groovy-eclipse/commit/080ea759724b2c718a7f0af8fde06cae960de8a1)
  [GROOVY-11083](https://github.com/groovy/groovy-eclipse/commit/ec79e32bd33f8294614a26e66240b99f2cd93cae)


### Debug Support

Groovy source can now be used for watch expressions, conditional breakpoints, detail formatter snippets, logical structure snippets and in the Debug Shell.

![](https://user-images.githubusercontent.com/18193802/250116651-0326fd9a-f11c-4af7-bbd7-1de4a01c7e37.png)

![](https://user-images.githubusercontent.com/18193802/248881773-f39de050-b161-4a54-8452-ab4a8a7ada2c.png)

:clipboard: Groovy debug support can be disabled by setting system property `eclipse.groovy.debug` to false.

### Syntax Highlighting and Type Inferencing

- enum `MIN_VALUE` and `MAX_VALUE` constants

- named-argument constructor invocation

  ![](https://user-images.githubusercontent.com/18193802/232579261-c45ae737-83c3-4e5e-9e17-492758f90789.png)

  ![](https://user-images.githubusercontent.com/18193802/232579371-582049a6-c815-4cb1-a31f-243d6ff65dbe.png)

  ![](https://user-images.githubusercontent.com/18193802/232579190-8fff2721-0220-411b-8156-1e934d162407.png)

- static field and method references via class expression

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/238437118-cfebff31-65a9-4bea-b36d-2737ac3b50d9.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/238437136-c76f6711-d239-4391-a705-dee87da4a926.png)

- callable property invocation

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/232114020-d374f807-3103-44f8-b2e8-b86f921a6564.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/232091226-d5fc8352-0529-42ee-95a7-0101082676a0.png)

- repeat lambda parameter types

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/234645181-25c05e97-9472-494d-af6d-5c4e056f3a5e.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/234625546-366928ed-6d66-4b5e-b9f4-9575e8214df1.png)

- type-checked reference to trait method

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/235503079-7ff587e6-4850-4bda-8b9a-a4e304f9355a.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/235474316-cb47f01a-a3aa-4f38-b765-d02099a8c3a3.png)

- static import for mix of deprecated and non-deprecated method overloads

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/237179280-589415f6-333b-42d9-8f9e-6ae57f2e5c6f.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/237169323-c394ea7b-2711-4f1e-a8f2-2d0c0865c07a.png)

- spread arguments and static method missing

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/240019391-89f51e8d-65d4-4c2c-9b83-6bf525216158.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/240012547-455c1420-f65e-406c-bf9a-4be037bc0c49.png)

- list spread over closure parameters

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/244176076-b0a37545-0c18-4145-8788-3fe5155c2bfc.png)

  ![](https://user-images.githubusercontent.com/18193802/244176094-6a56c95f-88fb-4c8e-8f9b-f7459d50bc2e.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/244166537-9b5f82b2-5467-41e0-b749-568c5e36a6b5.png)

- multiple assignment of non-constant values

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/246510698-a76e32af-caed-4b1e-8fb8-bf22c14f5a91.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/246502072-acd2657b-d7a3-4a2c-8730-1b75c0ebae39.png)

- recursive type vars

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/246622637-94123f68-a9c1-40f4-b6ee-120bea44b2ac.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/246615303-e3af8e14-ed63-450e-961d-a0a50f8f1b95.png)


## Resolved Issues

- [568](https://github.com/groovy/groovy-eclipse/issues/568): Add support for Groovy in breakpoint conditions
- [569](https://github.com/groovy/groovy-eclipse/issues/569): Add support for Groovy in Expressions view
- [1370](https://github.com/groovy/groovy-eclipse/issues/1370): Add support for Groovy 5.0.0
- [1469](https://github.com/groovy/groovy-eclipse/issues/1469): Add support for Eclipse 4.28 (2023-06)
- [1470](https://github.com/groovy/groovy-eclipse/issues/1470): Add support for Java 20
- [1472](https://github.com/groovy/groovy-eclipse/issues/1472): Fix type inferencing, syntax highlighting and code navigation for callable property invocation
- [1473](https://github.com/groovy/groovy-eclipse/issues/1473): Fix type inferencing and code navigation for named-argument constructor invocation
- [1475](https://github.com/groovy/groovy-eclipse/issues/1475): Fix syntax highlighting and code navigation for repeat lambda parameter types
- [1476](https://github.com/groovy/groovy-eclipse/issues/1476): Fix code navigation for type-checked reference to trait method
- [1477](https://github.com/groovy/groovy-eclipse/issues/1477): Add support for Groovy 4.0.12
- [1478](https://github.com/groovy/groovy-eclipse/issues/1478): Fix syntax highlighting of static import for mix of deprecated and non-deprecated method overloads
- [1483](https://github.com/groovy/groovy-eclipse/issues/1483): Fix type inferencing and syntax highlighting for spread arguments and static method missing
- [1484](https://github.com/groovy/groovy-eclipse/issues/1484): Fix type inferencing for list spread over closure parameters
- [1485](https://github.com/groovy/groovy-eclipse/issues/1485): Fix type inferencing for multiple assignment of non-constant values
- [1486](https://github.com/groovy/groovy-eclipse/issues/1486): Fix syntax highlighting and code navigation for recursive type vars
- [1487](https://github.com/groovy/groovy-eclipse/issues/1487): Add support for enum `MIN_VALUE` and `MAX_VALUE` constants
- [1488](https://github.com/groovy/groovy-eclipse/issues/1488): Add support for Groovy 3.0.18
- [1489](https://github.com/groovy/groovy-eclipse/issues/1489): Add support for Groovy 4.0.13


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.28
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.27
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.26
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.19

Archives of these update sites are also available:
- [org.codehaus.groovy-5.0.0.v202306301519-e2306-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.28/org.codehaus.groovy-5.0.0.v202306301519-e2306-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301515-e2303-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.27/org.codehaus.groovy-5.0.0.v202306301515-e2303-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301511-e2212-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.26/org.codehaus.groovy-5.0.0.v202306301511-e2212-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301507-e2209-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.25/org.codehaus.groovy-5.0.0.v202306301507-e2209-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301503-e2206-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.24/org.codehaus.groovy-5.0.0.v202306301503-e2206-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301500-e2203-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.23/org.codehaus.groovy-5.0.0.v202306301500-e2203-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301457-e2112-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.22/org.codehaus.groovy-5.0.0.v202306301457-e2112-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301453-e2109-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.21/org.codehaus.groovy-5.0.0.v202306301453-e2109-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301449-e2106-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.20/org.codehaus.groovy-5.0.0.v202306301449-e2106-updatesite.zip)
- [org.codehaus.groovy-5.0.0.v202306301435-e2103-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/5.0.0/e4.19/org.codehaus.groovy-5.0.0.v202306301435-e2103-updatesite.zip)


# 4.9.0

Greclipse 4.9.0 was released on March 31st 2023.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0.11
- Groovy 3.0.17
- Groovy 2.5.22

  :clipboard: The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.27 (2023-03)

### Compiler Fixes

- backport fixes and tests

  [GROOVY-8136](https://github.com/groovy/groovy-eclipse/commit/23162ac04016df600b43440d7009b24223df2813)
  [GROOVY-8499](https://github.com/groovy/groovy-eclipse/commit/17ad59d844bb6c7171cb9a6e5b453db7c888e8d5)
  [GROOVY-9059](https://github.com/groovy/groovy-eclipse/commit/229952946ed30bf244d318d837ff23b85fafac48)
  [GROOVY-10887](https://github.com/groovy/groovy-eclipse/commit/285dd3160a446fd19c7cc2242b3beb0734e973df)
  [GROOVY-10890](https://github.com/groovy/groovy-eclipse/commit/46b3df58327c1fe916bd58910fead1a8f2c9787d)
  [GROOVY-10894](https://github.com/groovy/groovy-eclipse/commit/5d936fabf20da5718e8da407a1a18dacdf575539)
  [GROOVY-10897](https://github.com/groovy/groovy-eclipse/commit/b24f7be81724997fe735f61125a3d8eb31501d1c)
  [GROOVY-10904](https://github.com/groovy/groovy-eclipse/commit/4ec9a81a0195b1b967add4daf1aff21b49ce6d39)
  [GROOVY-10933](https://github.com/groovy/groovy-eclipse/commit/984dc4f89f8f1a6b96a2bea2638ecc7afd4493c8)
  [GROOVY-10939](https://github.com/groovy/groovy-eclipse/commit/24282becba3adb1ad774c846ab42a1f864c6d489)


### Content Assist

- Search for method that includes type parameter

- Search for read or write references finds correct property accessor matches

- DSLDs: Ordering on enclosingCallName/enclosingCallDeclaringType pointcut binding

- Quick Assist "Replace method call with property expression" includes qualifier for super class setter

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/218893231-0963fbf8-de18-4df0-b59b-34eefccfd841.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/218879420-c567b922-466d-4e00-8bba-9bb151e82d29.png)

- Quick Assist "Replace method call with property expression" includes qualifier for setter-based property with parameter name clash

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/218893293-def08cbf-f806-486a-a8c4-527ae460d38c.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/218881551-2183dcc2-9006-4aca-a164-e5c9743d30d4.png)

### Syntax Highlighting and Type Inferencing

- deprecated local variable declaration

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/211658068-0ceeca3b-a2b4-478c-8e0b-b5ea61bbc5d5.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/211576430-ee25ecfa-23b0-4e53-a894-ffacf6eed605.png)

- closure params in presence of named arguments

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/216784742-0a8c59f3-3d21-4958-9e50-b46ae13f30c7.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/216779001-c22866bd-088b-437f-9997-a52923132cb5.png)

- `def`, `var` and `final` in multi-declaration expression

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/211379297-1056b6ea-70ae-4b0f-8738-987ea76ef437.png)

- `def` and `final` within gstring

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/212117189-17a30b1d-c157-4168-8eea-1b615295121a.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/212098294-b3c2e887-8d5f-484e-9b97-96b566d367a9.png)

- `new` and`null` within gstring

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/211128844-fb9ba866-89ce-4176-880b-3e52c57bdff3.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/211043602-239a2c11-7e59-4cc4-8f4f-e383301d5af6.png)

- outer class field vs. dynamic property

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/228670523-de819254-1fd5-4634-9487-f4842f6f6cc2.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/228552201-81a3a458-7a47-4409-b95d-860078cde18d.png)


## Resolved Issues

- [1405](https://github.com/groovy/groovy-eclipse/issues/1405): Support for m2e 2.0.x (Eclipse 2022-09)
- [1432](https://github.com/groovy/groovy-eclipse/issues/1432): Error compiling previously working project - NPE inside groovy compiler
- [1433](https://github.com/groovy/groovy-eclipse/issues/1433): Fix syntax highlighting for `new` and`null` within gstring
- [1434](https://github.com/groovy/groovy-eclipse/issues/1434): Add support for Eclipse 4.27 (2023-03)
- [1435](https://github.com/groovy/groovy-eclipse/issues/1435): Fix code select for `def`, `var` and `final` in multi-declaration expression
- [1438](https://github.com/groovy/groovy-eclipse/issues/1438): Fix syntax highlighting for deprecated local variable declaration
- [1439](https://github.com/groovy/groovy-eclipse/issues/1439): Fix syntax highlighting for `def` and `final` within gstring
- [1442](https://github.com/groovy/groovy-eclipse/issues/1442): Add support for Groovy 4.0.8
- [1443](https://github.com/groovy/groovy-eclipse/issues/1443): Add support for Groovy 2.5.21
- [1446](https://github.com/groovy/groovy-eclipse/issues/1446): Fix type inferencing for closure params in presence of named arguments
- [1447](https://github.com/groovy/groovy-eclipse/issues/1447): Add support for Groovy 3.0.15
- [1448](https://github.com/groovy/groovy-eclipse/issues/1448): Add support for Groovy 4.0.9
- [1451](https://github.com/groovy/groovy-eclipse/issues/1451): DSLDs: Wrong ordering on enclosingCallName/enclosingCallDeclaringType pointcut binding
- [1454](https://github.com/groovy/groovy-eclipse/issues/1454): Quick Assist "Replace method call with property expression" inserts wrong qualifier for super class setter
- [1455](https://github.com/groovy/groovy-eclipse/issues/1455): Quick Assist "Replace method call with property expression" inserts wrong qualifier for setter-based property with parameter name clash
- [1457](https://github.com/groovy/groovy-eclipse/issues/1457): Search for method that includes type parameter fails
- [1458](https://github.com/groovy/groovy-eclipse/issues/1458): Search for read or write references finds incorrect property accessor matches
- [1460](https://github.com/groovy/groovy-eclipse/issues/1460): Fix syntax highlighting for `class` within gstring
- [1461](https://github.com/groovy/groovy-eclipse/issues/1461): Add support for Groovy 3.0.16
- [1462](https://github.com/groovy/groovy-eclipse/issues/1462): Add support for Groovy 4.0.10
- [1465](https://github.com/groovy/groovy-eclipse/issues/1465): Add support for Groovy 2.5.22
- [1466](https://github.com/groovy/groovy-eclipse/issues/1466): Add support for Groovy 3.0.17
- [1467](https://github.com/groovy/groovy-eclipse/issues/1467): Add support for Groovy 4.0.11
- [1468](https://github.com/groovy/groovy-eclipse/issues/1468): Fix type inferencing and syntax highlighting for outer class field vs. dynamic property


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.27
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.26
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.9.0.v202303311542-e2303-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.27/org.codehaus.groovy-4.9.0.v202303311542-e2303-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311536-e2212-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.26/org.codehaus.groovy-4.9.0.v202303311536-e2212-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311531-e2209-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.25/org.codehaus.groovy-4.9.0.v202303311531-e2209-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311525-e2206-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.24/org.codehaus.groovy-4.9.0.v202303311525-e2206-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311520-e2203-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.23/org.codehaus.groovy-4.9.0.v202303311520-e2203-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311516-e2112-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.22/org.codehaus.groovy-4.9.0.v202303311516-e2112-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311512-e2109-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.21/org.codehaus.groovy-4.9.0.v202303311512-e2109-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311508-e2106-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.20/org.codehaus.groovy-4.9.0.v202303311508-e2106-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311503-e2103-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.19/org.codehaus.groovy-4.9.0.v202303311503-e2103-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311459-e2012-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.18/org.codehaus.groovy-4.9.0.v202303311459-e2012-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311453-e2009-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.17/org.codehaus.groovy-4.9.0.v202303311453-e2009-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311449-e2006-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.16/org.codehaus.groovy-4.9.0.v202303311449-e2006-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311443-e2003-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.15/org.codehaus.groovy-4.9.0.v202303311443-e2003-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311439-e1912-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.14/org.codehaus.groovy-4.9.0.v202303311439-e1912-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311434-e1909-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.13/org.codehaus.groovy-4.9.0.v202303311434-e1909-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311428-e1906-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.12/org.codehaus.groovy-4.9.0.v202303311428-e1906-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311422-e1903-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.11/org.codehaus.groovy-4.9.0.v202303311422-e1903-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311417-e1812-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.10/org.codehaus.groovy-4.9.0.v202303311417-e1812-updatesite.zip)
- [org.codehaus.groovy-4.9.0.v202303311403-e1809-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.9.0/e4.9/org.codehaus.groovy-4.9.0.v202303311403-e1809-updatesite.zip)



# 4.8.0

Greclipse 4.8.0 was released on December 31st 2022.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0.7
- Groovy 3.0.14
- Groovy 2.5.20

  :clipboard: The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.26 (2022-12)

  :warning: It is not possible to install GDT into one of the Eclipse 4.26 [package releases](https://www.eclipse.org/downloads/packages/) (aka Eclipse IDE for Java Developers, etc.) due to a JDT version restriction in `org.eclipse.epp.package.common.feature`. GDT installs normally starting from the [Eclipse Platform Runtime](https://download.eclipse.org/eclipse/downloads/drops4/R-4.26-202211231800/#PlatformRuntime). More details can be found here: https://github.com/groovy/groovy-eclipse/issues/1425

### Support for Java 19

As of Eclipse 4.26, [Java 19 is supported](https://www.eclipse.org/eclipse/news/4.26/jdt.php#Java_19).  It can be combined with Groovy 4.

### Compiler Fixes

- backport fixes and tests

  [GROOVY-5568](https://github.com/groovy/groovy-eclipse/commit/36bdce28cc65bd223de90d0297e29421bcb91a94)
  [GROOVY-7141](https://github.com/groovy/groovy-eclipse/commit/04b56fd93f99b2eaf15a41e5fb2afaa38b48da2e)
  [GROOVY-7164](https://github.com/groovy/groovy-eclipse/commit/8ff2465d683eac235baaef23aa31c57dc52836aa)
  [GROOVY-7789](https://github.com/groovy/groovy-eclipse/commit/878d269268c1a53ab192cf0cbbf4c1b28e5b2c97)
  [GROOVY-7992](https://github.com/groovy/groovy-eclipse/commit/312ed11b761a6390d4a73bcec876d8bf4ad8a9ab)
  [GROOVY-9089](https://github.com/groovy/groovy-eclipse/commit/922e5a91aac71be8f7468bfa77b225b8f7dabb5f)
  [GROOVY-9541](https://github.com/groovy/groovy-eclipse/commit/160d8392cf68a318303108ac6cb13871a2c87a6f)
  [GROOVY-9541](https://github.com/groovy/groovy-eclipse/commit/51ed232e48f349c5d9bfbb8439f31aee1f79b49b) (pt.2)
  [GROOVY-9771](https://github.com/groovy/groovy-eclipse/commit/b7f9539722034c82e5cb6694ca134fa0e5b5d016)
  [GROOVY-9857](https://github.com/groovy/groovy-eclipse/commit/c3b4b084c95579b7cda4ad6613a7b18b0092d806)

  [GROOVY-10105](https://github.com/groovy/groovy-eclipse/commit/7b15e5a9f9bebc36f4cb9f4c76834c1f3768a54c)
  [GROOVY-10109](https://github.com/groovy/groovy-eclipse/commit/3f377f3538c9c6163499d89b45d3cf76f732b529)
  [GROOVY-10177](https://github.com/groovy/groovy-eclipse/commit/2e38fd8bbe38d3a206b97ba7988e6e8e3d718367)
  [GROOVY-10353](https://github.com/groovy/groovy-eclipse/commit/160d8392cf68a318303108ac6cb13871a2c87a6f)
  [GROOVY-10787](https://github.com/groovy/groovy-eclipse/commit/8ff2465d683eac235baaef23aa31c57dc52836aa)
  [GROOVY-10791](https://github.com/groovy/groovy-eclipse/commit/8b552772b0560c9c4b79c61b6bfe73fb558f4734)
  [GROOVY-10807](https://github.com/groovy/groovy-eclipse/commit/bea24fc1652a78abd9c11bb908c388b4c880eaab)
  [GROOVY-10815](https://github.com/groovy/groovy-eclipse/commit/36bdce28cc65bd223de90d0297e29421bcb91a94)
  [GROOVY-10845](https://github.com/groovy/groovy-eclipse/commit/8b35a8d08b7729b2dfb1ce53f6c639c501a133db)
  [GROOVY-10846](https://github.com/groovy/groovy-eclipse/commit/d6219e835e4dc93daf8173c8d280d4e83cfef653)
  [GROOVY-10847](https://github.com/groovy/groovy-eclipse/commit/200038a67f38434c9beb206820b1048cac5f7873)
  [GROOVY-10861](https://github.com/groovy/groovy-eclipse/commit/bacc5e539a6461e9a3c44ad17886adab97cca847)
  [GROOVY-10862](https://github.com/groovy/groovy-eclipse/commit/bacc5e539a6461e9a3c44ad17886adab97cca847)

### Content Assist

- suppress content assist proposals for creating getters and setters within `enum` body

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/202221453-9d1db944-01c7-4ada-8043-85bf5b5a23a9.png)

  Previous:<br/>

  ![](https://user-images.githubusercontent.com/18193802/52970960-4a2d7d80-337b-11e9-9116-4904cda26070.png)

- "Replace method call with property expression" inserts `delegate` qualifier

  ```groovy
  class C {
    def p
  }
  void test(p) {
    new C().with {
      setP(null) // Ctrl+Shift+, for "setP"
    }
  }
  ```

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/210100827-c0a594b9-6eb1-4efc-9ca4-d78cdd9502f4.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/136804116-98055ac2-bf4e-4fd9-aaa2-e0fff39fc43a.png)

- improved editor experience for type-checking extension scripts

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/193880517-c48ddb15-acda-40f4-8899-dfc3b75671d6.png)
  ![](https://user-images.githubusercontent.com/18193802/193880535-d43ecb5d-375b-452b-a8c2-2cdd08c14fce.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/193843507-f5d25561-d1fa-4b5f-823b-ccff0f9da9b1.png)

- fixed hover display for type parameter references

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/206954621-b122fe38-1804-44cb-9e0e-261b732229c2.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/206918540-a3485bfc-2324-406f-97e4-5153cc915824.png)

- improved hover display for constructor contributions

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/202285230-b53918df-7964-4955-b5d7-3098376a6121.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/202277012-3aa3c04e-3442-4988-8282-499ba4dd983f.png)

- "Exchange left and right operands" supports `===` and `!==`

- no more proposals for super-class methods of extensions

### Syntax Highlighting and Type Inferencing

- improved `@Canonical`, `@Immutable`, `@RecordType` and `@TupleConstructor` support

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/194721795-59f13e15-af9c-4cc3-a3c3-7c0b57f47c37.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/194720454-3be013f5-e4a5-4cfd-9789-731055eb92cb.png)

- `@Grab` dependency extension methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/194109991-2d4b85ec-b9ab-43fd-971f-56e62820e895.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/194108550-ad3bff46-bb25-4163-be44-4d3cf10a5634.png)

- `true` and `false` within gstring

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/194616995-425111c4-ece5-40b2-979f-b346d8c732bf.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/194602127-7d2a809e-8d88-45d6-b88d-8db1fa6d497c.png)

- parameterized static methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/207139080-141a735d-5b09-452c-902d-9d14a905fd15.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/207137989-101813c8-4987-4ae5-9895-a952690a36c5.png)

- `enum` static initializers

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/201543973-9c9366cb-2a61-4f5f-a9ac-aba3a74f1ef5.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/201531270-59267522-3dce-4fb2-9fb5-5992eaf210b9.png)

- DSLD-provided and other method overloads

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/210020645-49b9ccb9-8404-46b9-a750-12c212704149.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/210020336-229cc063-b04b-4132-a78f-82c4de52868f.png)

### AST Viewer

The _Groovy AST Viewer_ view shows a lot of properties for a `ClassNode`. Often the node has a redirect and the properties previously shown are for the redirect (primary type). The "unresolvedInterfaces" and "unresolvedSuperClass" properties require an extra parameter to get the non-redirect value.

| Primary type | Redirect type (aka type reference) |
|--------------|------------------------------------|
| ![](https://user-images.githubusercontent.com/18193802/207094424-3ed36b5d-a1b8-4af2-9e1d-e30013d7fd48.png) | ![](https://user-images.githubusercontent.com/18193802/207101948-5d8c6ebc-9971-4dc3-8e0e-ef737d9f8700.png) |


## Resolved Issues

- [421](https://github.com/groovy/groovy-eclipse/issues/421): `@Canonical`, `@Immutable`, `@RecordType` and `@TupleConstructor` not properly supported
- [820](https://github.com/groovy/groovy-eclipse/issues/820): Suppress content assist proposals for creating getters and setters within `enum` body
- [1308](https://github.com/groovy/groovy-eclipse/issues/1308): Quick Assist "Replace method call with property expression" inserts wrong qualifier for delegate property
- [1397](https://github.com/groovy/groovy-eclipse/issues/1397): Problem with search path for type-checking extensions
- [1399](https://github.com/groovy/groovy-eclipse/issues/1399): Add support for Eclipse 4.26 (2022-12)
- [1400](https://github.com/groovy/groovy-eclipse/issues/1400): Add support for Java 19
- [1402](https://github.com/groovy/groovy-eclipse/issues/1402): Improve editor experience for type-checking extension scripts
- [1403](https://github.com/groovy/groovy-eclipse/issues/1403): Improve editor experience for `@Grab` dependencies with extension methods
- [1404](https://github.com/groovy/groovy-eclipse/issues/1404): Fix syntax highlighting for `true` and `false` within gstring
- [1406](https://github.com/groovy/groovy-eclipse/issues/1406): Add support for Groovy 4.0.6
- [1407](https://github.com/groovy/groovy-eclipse/issues/1407): Performance degradation
- [1408](https://github.com/groovy/groovy-eclipse/issues/1408): Error when using annotation collector
- [1409](https://github.com/groovy/groovy-eclipse/issues/1409): NPE: `transformLoader` is null when using macro
- [1410](https://github.com/groovy/groovy-eclipse/issues/1410): Editor doesn't add `import` statements
- [1411](https://github.com/groovy/groovy-eclipse/issues/1411): Regression in array-like map access
- [1412](https://github.com/groovy/groovy-eclipse/issues/1412): `ClassCastException` at runtime in with closure
- [1413](https://github.com/groovy/groovy-eclipse/issues/1413): Fix content assist and type inferencing for extension methods
- [1414](https://github.com/groovy/groovy-eclipse/issues/1414): Compile cancel request not honored
- [1417](https://github.com/groovy/groovy-eclipse/issues/1417): Fix type inferencing, syntax highlighting and content assist for `enum` static initializers
- [1418](https://github.com/groovy/groovy-eclipse/issues/1418): DSLD: fix hover display for constructor contributions
- [1419](https://github.com/groovy/groovy-eclipse/issues/1419): Regression: STC is losing generics information in inheritance
- [1420](https://github.com/groovy/groovy-eclipse/issues/1420): Exchange left and right operands support for `===` and `!==`
- [1422](https://github.com/groovy/groovy-eclipse/issues/1422): Fix code hover for class type parameter references
- [1423](https://github.com/groovy/groovy-eclipse/issues/1423): AST Viewer `ClassNode` properties
- [1424](https://github.com/groovy/groovy-eclipse/issues/1424): Fix type inferencing for parameterized methods
- [1426](https://github.com/groovy/groovy-eclipse/issues/1426): Add support for Groovy 4.0.7
- [1427](https://github.com/groovy/groovy-eclipse/issues/1427): Add support for Groovy 3.0.14
- [1428](https://github.com/groovy/groovy-eclipse/issues/1428): Add support for Groovy 2.5.20
- [1430](https://github.com/groovy/groovy-eclipse/issues/1430): Fix type inferencing and code select for DSLD and other method overloads


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.26
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.8.0.v202212311456-e2212-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.26/org.codehaus.groovy-4.8.0.v202212311456-e2212-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311458-e2209-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.25/org.codehaus.groovy-4.8.0.v202212311458-e2209-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311459-e2206-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.24/org.codehaus.groovy-4.8.0.v202212311459-e2206-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311502-e2203-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.23/org.codehaus.groovy-4.8.0.v202212311502-e2203-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311502-e2112-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.22/org.codehaus.groovy-4.8.0.v202212311502-e2112-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311506-e2109-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.21/org.codehaus.groovy-4.8.0.v202212311506-e2109-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311506-e2106-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.20/org.codehaus.groovy-4.8.0.v202212311506-e2106-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311509-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.19/org.codehaus.groovy-4.8.0.v202212311509-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311510-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.18/org.codehaus.groovy-4.8.0.v202212311510-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311513-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.17/org.codehaus.groovy-4.8.0.v202212311513-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311513-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.16/org.codehaus.groovy-4.8.0.v202212311513-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311517-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.15/org.codehaus.groovy-4.8.0.v202212311517-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311517-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.14/org.codehaus.groovy-4.8.0.v202212311517-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311520-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.13/org.codehaus.groovy-4.8.0.v202212311520-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311520-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.12/org.codehaus.groovy-4.8.0.v202212311520-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311523-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.11/org.codehaus.groovy-4.8.0.v202212311523-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311523-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.10/org.codehaus.groovy-4.8.0.v202212311523-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.8.0.v202212311526-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.8.0/e4.9/org.codehaus.groovy-4.8.0.v202212311526-e1809-RELEASE-updatesite.zip)



# 4.7.0

Greclipse 4.7.0 was released on September 30th 2022.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0.5
- Groovy 3.0.13
- Groovy 2.5.19

The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.25 (2022-09)

### Compiler Fixes

- backport fixes and tests

  [GROOVY-8136](https://github.com/groovy/groovy-eclipse/commit/fb0874177a0dfb8b4e76838ff57079fd282e4ed7)
  [GROOVY-8965](https://github.com/groovy/groovy-eclipse/commit/5d64fb81cd25849e281465bf92d21685733525ba)
  [GROOVY-8999](https://github.com/groovy/groovy-eclipse/commit/9cb4c71d7f9b030cb986666c6101c0c02cf4a919)
  [GROOVY-9059](https://github.com/groovy/groovy-eclipse/commit/0d91486d5ad6034007e10dd619babe9420ceb4a2)
  [GROOVY-9206](https://github.com/groovy/groovy-eclipse/commit/6d80c05befec9aa5a1863d4cdb4f5387c1823d41)
  [GROOVY-9851](https://github.com/groovy/groovy-eclipse/commit/9cb4c71d7f9b030cb986666c6101c0c02cf4a919)
  [GROOVY-9854](https://github.com/groovy/groovy-eclipse/commit/052c350575e0738e8c9495325c89c84224cf7c99)
  [GROOVY-9871](https://github.com/groovy/groovy-eclipse/commit/1ff1120843360135c5b2d6432b5a4ec92f250c95)

  [GROOVY-10180](https://github.com/groovy/groovy-eclipse/commit/5d64fb81cd25849e281465bf92d21685733525ba)
  [GROOVY-10668](https://github.com/groovy/groovy-eclipse/commit/5d64fb81cd25849e281465bf92d21685733525ba)
  [GROOVY-10688](https://github.com/groovy/groovy-eclipse/commit/b9b5c194f1b7695fb3bd9ea5c15b46c9a638ffcf)
  [GROOVY-10698](https://github.com/groovy/groovy-eclipse/commit/df1d8f913cba400bb14088107cc52549989c7620)
  [GROOVY-10699](https://github.com/groovy/groovy-eclipse/commit/8cf63f5f5a72c6850c7769fed9daf63bf4cf8cfc)
  [GROOVY-10700](https://github.com/groovy/groovy-eclipse/commit/8cf63f5f5a72c6850c7769fed9daf63bf4cf8cfc)
  [GROOVY-10701](https://github.com/groovy/groovy-eclipse/commit/8cf63f5f5a72c6850c7769fed9daf63bf4cf8cfc)
  [GROOVY-10725](https://github.com/groovy/groovy-eclipse/commit/04c62e5227f89a20360ee8394f455f9676ad11c1)

### Content Assist

- *Refactor > Rename...* (Alt+Shift+R) for properties

  Fixed rename for `@CompileStatic` references (to getter), static import of getter/setter and aliased references.

- *Run As > Groovy Console* (or *Shell*) in Outline view

  Groovy launch shortcuts no longer appear for elements such as imports and packages.

- Alias imports show alias name in Outline view

  ![](https://user-images.githubusercontent.com/18193802/191156525-353fd086-8e48-4111-972a-a1bfb9e767e6.png)

- "import declarations" displayed after package in Outline view (when using `ImportCustomizer`)

- Collapse region for import statements (when using `ImportCustomizer`)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/190928158-16ce0227-b043-41bb-b6f1-df1c4242c104.png)

  Previous:<br/>

  ![](https://user-images.githubusercontent.com/18193802/190928175-f93badd6-3cdd-409c-aa07-b3588875cb59.png)

- Organize Imports (Ctrl+Shift+O) for source unit in default package (when using `ImportCustomizer`)

- Static imports selected from Outline view don't highlight "static " in editor

- Static imports with an alias display proper first line in hover

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/192574972-0e9e108d-4802-4151-a243-c660fef57d53.png)

  Previous:<br/>

  ![](https://user-images.githubusercontent.com/18193802/191065119-a1ae9a3f-6702-4be6-b662-6dafc86ec9ef.png)

### Syntax Highlighting and Type Inferencing

- explicit-`this` reference to private static field

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/180621953-30f155d3-3def-4ef3-b648-ab8380466433.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/180621267-5451a3c1-2c71-4348-805b-103659b9c24e.png)

- `super` method references

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/178787740-8b32f50a-9faa-4343-b757-c6fab0524212.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/178768289-928f495b-c948-4544-9b3e-c59e24ff6675.png)


## Resolved Issues

- [1377](https://github.com/groovy/groovy-eclipse/issues/1377): Add support for Eclipse 4.25 (2022-09)
- [1378](https://github.com/groovy/groovy-eclipse/issues/1378): Fix syntax highlighting for `super` method references
- [1379](https://github.com/groovy/groovy-eclipse/issues/1379): Add support for Groovy 2.5.18
- [1380](https://github.com/groovy/groovy-eclipse/issues/1380): Add support for Groovy 3.0.12
- [1381](https://github.com/groovy/groovy-eclipse/issues/1381): Add support for Groovy 4.0.4
- [1382](https://github.com/groovy/groovy-eclipse/issues/1382): Fix syntax highlighting for explicit-`this` reference to private static field
- [1385](https://github.com/groovy/groovy-eclipse/issues/1385): Compilation error when trying to assign `int` to `Serializable`
- [1386](https://github.com/groovy/groovy-eclipse/issues/1386): Add support for Groovy 4.0.5
- [1387](https://github.com/groovy/groovy-eclipse/issues/1387): Compiler `targetDirectory` is not canonicalized
- [1389](https://github.com/groovy/groovy-eclipse/issues/1389): Add support for Groovy 3.0.13
- [1391](https://github.com/groovy/groovy-eclipse/issues/1391): Several issues with import statements
- [1393](https://github.com/groovy/groovy-eclipse/issues/1393): Run As Groovy Console or Shell appear in Outline view
- [1395](https://github.com/groovy/groovy-eclipse/issues/1395): Add support for Groovy 2.5.19
- [1396](https://github.com/groovy/groovy-eclipse/issues/1396): Rename property refactoring produces invalid code in `@CompileStatic`
- [1398](https://github.com/groovy/groovy-eclipse/issues/1398): Rename refactor on static member should not impact aliased references



## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.25
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.7.0.v202209301526-e2209-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.25/org.codehaus.groovy-4.7.0.v202209301526-e2209-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301529-e2206-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.24/org.codehaus.groovy-4.7.0.v202209301529-e2206-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301532-e2203-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.23/org.codehaus.groovy-4.7.0.v202209301532-e2203-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301535-e2112-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.22/org.codehaus.groovy-4.7.0.v202209301535-e2112-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301538-e2109-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.21/org.codehaus.groovy-4.7.0.v202209301538-e2109-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301541-e2106-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.20/org.codehaus.groovy-4.7.0.v202209301541-e2106-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301543-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.19/org.codehaus.groovy-4.7.0.v202209301543-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301546-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.18/org.codehaus.groovy-4.7.0.v202209301546-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301548-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.17/org.codehaus.groovy-4.7.0.v202209301548-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301551-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.16/org.codehaus.groovy-4.7.0.v202209301551-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301553-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.15/org.codehaus.groovy-4.7.0.v202209301553-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301555-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.14/org.codehaus.groovy-4.7.0.v202209301555-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301557-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.13/org.codehaus.groovy-4.7.0.v202209301557-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301600-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.12/org.codehaus.groovy-4.7.0.v202209301600-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301602-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.11/org.codehaus.groovy-4.7.0.v202209301602-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301604-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.10/org.codehaus.groovy-4.7.0.v202209301604-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.7.0.v202209301606-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.7.0/e4.9/org.codehaus.groovy-4.7.0.v202209301606-e1809-RELEASE-updatesite.zip)



# 4.6.0

Greclipse 4.6.0 was released on June 30th 2022.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0.3
- Groovy 3.0.11
- Groovy 2.5.17

*Note:* Support for Groovy 2.5.0, 2.5.1 and 2.5.2 has been dropped.

The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.24 (2022-06)

### Support for Java 18

As of Eclipse 4.24, [Java 18 is supported](https://www.eclipse.org/eclipse/news/4.24/jdt.php#Java_18).  It can be combined with Groovy 4.

### Compiler Fixes

- backport fixes and tests

  [GROOVY-4020](https://github.com/groovy/groovy-eclipse/commit/df015993d8579b763c9016cd37470718925a47eb)
  [GROOVY-5760](https://github.com/groovy/groovy-eclipse/commit/df015993d8579b763c9016cd37470718925a47eb)
  [GROOVY-7670](https://github.com/groovy/groovy-eclipse/commit/df015993d8579b763c9016cd37470718925a47eb)
  [GROOVY-8965](https://github.com/groovy/groovy-eclipse/commit/6ac3591a67be4d35b323f2fa4e055b7829736e6f)
  [GROOVY-9194](https://github.com/groovy/groovy-eclipse/commit/df015993d8579b763c9016cd37470718925a47eb)

  [GROOVY-10049](https://github.com/groovy/groovy-eclipse/commit/0adbe30d1eaad2c081450af89d74fdb1fc4b43cd)
  [GROOVY-10153](https://github.com/groovy/groovy-eclipse/commit/0817dcfc11dde20aa24bff7eecf59fcbed9d427d)
  [GROOVY-10267](https://github.com/groovy/groovy-eclipse/commit/82f5d45956d4eae4931ad8d2037ec2f290a08686)
  [GROOVY-10436](https://github.com/groovy/groovy-eclipse/commit/0adbe30d1eaad2c081450af89d74fdb1fc4b43cd)
  [GROOVY-10576](https://github.com/groovy/groovy-eclipse/commit/82f5d45956d4eae4931ad8d2037ec2f290a08686)
  [GROOVY-10592](https://github.com/groovy/groovy-eclipse/commit/97a612e8ec129dbcc63b94c552767a74efb12dc0)
  [GROOVY-10598](https://github.com/groovy/groovy-eclipse/commit/dfe164d4fb60d2e1bfa0d4238d70926eb4209a3d)

  [GROOVY-10610](https://github.com/groovy/groovy-eclipse/commit/de92e3aa3976b5ccc68eaa3b0d813f8a5c31df64)
  [GROOVY-10624](https://github.com/groovy/groovy-eclipse/commit/10618424dd81cf8c2acd60e8f20cfca31e97c549)
  [GROOVY-10633](https://github.com/groovy/groovy-eclipse/commit/8b3ff029e467493b3a9f2c8c3eb9a5ad9df794b1)
  [GROOVY-10648](https://github.com/groovy/groovy-eclipse/commit/0adbe30d1eaad2c081450af89d74fdb1fc4b43cd)
  [GROOVY-10651](https://github.com/groovy/groovy-eclipse/commit/47b80c10da89db4299c70e9598d6af9e1912cede)
  [GROOVY-10651 (pt.2)](https://github.com/groovy/groovy-eclipse/commit/c8cfeb7b29d4ac8c702bff587210ce9f0eae59b1)
  [GROOVY-10660](https://github.com/groovy/groovy-eclipse/commit/c49c190e3cbd6346b0165e4052de594748d72162)
  [GROOVY-10662](https://github.com/groovy/groovy-eclipse/commit/8b3ff029e467493b3a9f2c8c3eb9a5ad9df794b1)
  [GROOVY-10667](https://github.com/groovy/groovy-eclipse/commit/e352da5c5340044cf8420856c6adc8f57501634a)
  [GROOVY-10668](https://github.com/groovy/groovy-eclipse/commit/6ac3591a67be4d35b323f2fa4e055b7829736e6f)
  [GROOVY-10673](https://github.com/groovy/groovy-eclipse/commit/6ac3591a67be4d35b323f2fa4e055b7829736e6f)

### Content Assist

- annotation attribute completion proposals for meta-annotations

  ![](https://user-images.githubusercontent.com/18193802/161826417-d3b9620a-8068-4812-a099-629796201bca.png)

- disambiguation import retained in presence of star imports

- rename package includes star import

### Syntax Highlighting and Type Inferencing

- closure/lambda parameter(s) when SAM is not declared directly

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/171491933-9250f86d-4720-4ed4-938a-15ebae9ac7c9.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/171478835-ae080c3a-a213-4211-a737-bbf5c41ec234.png)

- outer class type parameter references

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/171717381-a2cea2ce-2a2b-462d-8547-9ec890bc21c5.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/171674227-0b28a3cc-29ac-4c2c-998a-5fee3a72e623.png)

- `Object` methods on `Class` variables

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/173464070-b390d4c5-c6f9-449b-a659-dc709edea894.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/173463770-5b843ea4-7f5b-4262-a236-f98958814f6f.png)

- bean-style reference to interface default method

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/173882004-d2bfec53-c567-444a-aacb-55e61f44b9cb.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/173863490-d0902ad8-eda7-454f-8483-28e8cbfe71f4.png)

- closure/lambda parameters of return expression

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/174484041-017733d8-699d-4493-abb1-84d3165e3390.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/174483351-947287fa-f012-46c8-a6fd-5e1d205dab77.png)

- multi-catch parameter

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/174889622-2ed58cd5-ea32-4ee9-8889-10f65c9a777c.png)
  ![](https://user-images.githubusercontent.com/18193802/174889600-d73f3035-311e-48df-9943-e3eb032cbb3a.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/174885986-fd9029ed-8df4-4f31-b899-be7c39e93518.png)

- inherited trait properties

  ```groovy
  trait A {
    def p
  }
  trait B extends A {
  }
  class C implements B {
    // "p" should be visible
  }
  ```


## Resolved Issues

- [1351](https://github.com/groovy/groovy-eclipse/issues/1351): Add support for Eclipse 4.24 (2022-06)
- [1352](https://github.com/groovy/groovy-eclipse/issues/1352): Add support for Java 18
- [1354](https://github.com/groovy/groovy-eclipse/issues/1354): Compilation error "type Proxy is ambiguous"
- [1355](https://github.com/groovy/groovy-eclipse/issues/1355): Add annotation attribute completion proposals for meta-annotations
- [1356](https://github.com/groovy/groovy-eclipse/issues/1356): Add support for Groovy 4.0.2
- [1357](https://github.com/groovy/groovy-eclipse/issues/1357): Rename of package does not rename star import
- [1360](https://github.com/groovy/groovy-eclipse/issues/1360): Compilation error in Greclipse (not with groovyc/Gradle)
- [1361](https://github.com/groovy/groovy-eclipse/issues/1361): Eclipse does not see inherited trait properties
- [1365](https://github.com/groovy/groovy-eclipse/issues/1365): Add support for Groovy 4.0.3
- [1366](https://github.com/groovy/groovy-eclipse/issues/1366): Add support for Groovy 3.0.11
- [1367](https://github.com/groovy/groovy-eclipse/issues/1367): Add support for Groovy 2.5.17
- [1368](https://github.com/groovy/groovy-eclipse/issues/1368): Fix type inferencing for closure/lambda parameter(s) when SAM is not declared directly
- [1369](https://github.com/groovy/groovy-eclipse/issues/1369): Fix type inferencing for outer class type parameter references
- [1371](https://github.com/groovy/groovy-eclipse/issues/1371): Fix syntax highlighting for `Object` methods on `Class` variables
- [1372](https://github.com/groovy/groovy-eclipse/issues/1372): Fix type inferencing and syntax highlighting for bean-style reference to interface default method
- [1373](https://github.com/groovy/groovy-eclipse/issues/1373): Fix type inferencing for closure/lambda parameters of return expression
- [1374](https://github.com/groovy/groovy-eclipse/issues/1374): Fix code hover and navigation for multi-catch parameter


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.24
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.6.0.v202206301445-e2206-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.24/org.codehaus.groovy-4.6.0.v202206301445-e2206-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301445-e2203-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.23/org.codehaus.groovy-4.6.0.v202206301445-e2203-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301447-e2112-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.22/org.codehaus.groovy-4.6.0.v202206301447-e2112-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301453-e2109-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.21/org.codehaus.groovy-4.6.0.v202206301453-e2109-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301453-e2106-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.20/org.codehaus.groovy-4.6.0.v202206301453-e2106-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301455-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.19/org.codehaus.groovy-4.6.0.v202206301455-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301456-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.18/org.codehaus.groovy-4.6.0.v202206301456-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301458-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.17/org.codehaus.groovy-4.6.0.v202206301458-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301458-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.16/org.codehaus.groovy-4.6.0.v202206301458-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301500-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.15/org.codehaus.groovy-4.6.0.v202206301500-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301501-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.14/org.codehaus.groovy-4.6.0.v202206301501-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301507-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.13/org.codehaus.groovy-4.6.0.v202206301507-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301507-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.12/org.codehaus.groovy-4.6.0.v202206301507-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301509-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.11/org.codehaus.groovy-4.6.0.v202206301509-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301509-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.10/org.codehaus.groovy-4.6.0.v202206301509-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.6.0.v202206301511-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.6.0/e4.9/org.codehaus.groovy-4.6.0.v202206301511-e1809-RELEASE-updatesite.zip)



# 4.5.0

Greclipse 4.5.0 was released on March 31st 2022.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0.1
- Groovy 3.0.10
- Groovy 2.5.16

The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.23 (2022-03)

### Compiler Fixes

- backport fixes and tests

  [GROOVY-5106](https://github.com/groovy/groovy-eclipse/commit/2279366e0f995c30d5256921c4eba13230a6d158)
  [GROOVY-6277](https://github.com/groovy/groovy-eclipse/commit/e30b62e2de691d7b27fcb6659313a372cf774f4c)
  [GROOVY-6277 (pt.2)](https://github.com/groovy/groovy-eclipse/commit/c720efc95bab92ead24c3559a664b47c847a9dbd)
  [GROOVY-6510](https://github.com/groovy/groovy-eclipse/commit/b41a9e1795fcd6932c49ef0e0eb0a912140ba897)
  [GROOVY-7033](https://github.com/groovy/groovy-eclipse/commit/5bd1319d1c780600ead50f417ed7076d4cc238af)
  [GROOVY-7300](https://github.com/groovy/groovy-eclipse/commit/9fd1b839c1b156a09f292516912e21832ac9841f)
  [GROOVY-8133](https://github.com/groovy/groovy-eclipse/commit/7abec84b816095d7f4822a6879934c43f7f7cf30)
  [GROOVY-8433](https://github.com/groovy/groovy-eclipse/commit/183554e8cce30fbb44d82af0691747f7953c06f1)
  [GROOVY-8448](https://github.com/groovy/groovy-eclipse/commit/85fc2db7f1b3c42f32d09aca1e2790b67fa67343)
  [GROOVY-8715](https://github.com/groovy/groovy-eclipse/commit/6b4f5d20a8b158707d6a56469bedf305702c4dd3)
  [GROOVY-9158](https://github.com/groovy/groovy-eclipse/commit/33508abb6ed8a43ef426678db9d018cc39827c77)
  [GROOVY-9259](https://github.com/groovy/groovy-eclipse/commit/66440090e832b6e8fa97969a3d801aefc134adee)
  [GROOVY-9790](https://github.com/groovy/groovy-eclipse/commit/6456b2319309e66dac82a4962a2a2e4597766d52)
  [GROOVY-9866](https://github.com/groovy/groovy-eclipse/commit/52a2a67d46f03f368feff0461d9ad46ca7f1a9ba)

  [GROOVY-10114](https://github.com/groovy/groovy-eclipse/commit/0fab592967f08a52d30a77f5dbc0b54b82492c08)
  [GROOVY-10176](https://github.com/groovy/groovy-eclipse/commit/33508abb6ed8a43ef426678db9d018cc39827c77)
  [GROOVY-10261](https://github.com/groovy/groovy-eclipse/commit/33508abb6ed8a43ef426678db9d018cc39827c77)
  [GROOVY-10357](https://github.com/groovy/groovy-eclipse/commit/9ce3f1d2e9de9b27296fc6670242929bfa3e2ffc)
  [GROOVY-10367](https://github.com/groovy/groovy-eclipse/commit/d4fac054cc1928eced607b95ed573dd360970eb2)
  [GROOVY-10368](https://github.com/groovy/groovy-eclipse/commit/76286cf200889f142881321b98e40c50845dd703)
  [GROOVY-10457](https://github.com/groovy/groovy-eclipse/commit/62fedca2a86d0e509fbb4efca042522c6922faf3)
  [GROOVY-10466](https://github.com/groovy/groovy-eclipse/commit/52a2a67d46f03f368feff0461d9ad46ca7f1a9ba)
  [GROOVY-10476](https://github.com/groovy/groovy-eclipse/commit/7abec84b816095d7f4822a6879934c43f7f7cf30)
  [GROOVY-10477](https://github.com/groovy/groovy-eclipse/commit/7abec84b816095d7f4822a6879934c43f7f7cf30)
  [GROOVY-10482](https://github.com/groovy/groovy-eclipse/commit/8816503b0ce4d3f87834ed3b820eba1d79bfc3dd)
  [GROOVY-10484](https://github.com/groovy/groovy-eclipse/commit/33508abb6ed8a43ef426678db9d018cc39827c77)
  [GROOVY-10494](https://github.com/groovy/groovy-eclipse/commit/9d9590aefa2ba00b3898d8a8e6c9444afffe8d95)
  [GROOVY-10497](https://github.com/groovy/groovy-eclipse/commit/33508abb6ed8a43ef426678db9d018cc39827c77)
  [GROOVY-10499](https://github.com/groovy/groovy-eclipse/commit/453b272a63b3646ea58e9a176ac2d8cf63f13437)
  [GROOVY-10500](https://github.com/groovy/groovy-eclipse/commit/ea0398f5568417916ed1804415da3a4fc30f383f)
  [GROOVY-10525](https://github.com/groovy/groovy-eclipse/commit/d665d08c7c1a7e431464834c147eb39413235fce)
  [GROOVY-10544](https://github.com/groovy/groovy-eclipse/commit/50f6eb9b4655784f2c0dec28b2112fdcc555d922)
  [GROOVY-10556](https://github.com/groovy/groovy-eclipse/commit/301dacc8e8f403fb419c675382585a81d2944b5d)
  [GROOVY-10557](https://github.com/groovy/groovy-eclipse/commit/c5f400f7d68f5f3f951d03f7c476be016429a188)

### Content Assist

- range of untyped field/property/method/parameter: `def m(p) {...}`

- range of type parameters and primitives: `class C<T, U extends T>`

- Organize Imports for class with self-referential type parameter

- warnings (in addition to errors) in Groovy Event Console

- static and object initializer folding

| Current | Previous |
|---------|----------|
| ![](https://user-images.githubusercontent.com/18193802/153684648-d8bf62b7-4bcf-47d9-940b-31539f86d8b3.png) | ![](https://user-images.githubusercontent.com/18193802/153669744-1d872f82-cf98-4260-8496-045fc65b863b.png) |

### Syntax Highlighting and Type Inferencing

- assignments in map-based types

| Current | Previous |
|---------|----------|
| ![](https://user-images.githubusercontent.com/18193802/148626943-b2bf31cc-2601-43a3-a068-65b33870aaf4.png) | ![](https://user-images.githubusercontent.com/18193802/148626496-974574f7-9ed3-4a4e-8cb5-c0b4f2a3ec1e.png) |
| ![](https://user-images.githubusercontent.com/18193802/148823259-767d4e88-70fb-49eb-9308-48c305b79dfc.png) | ![](https://user-images.githubusercontent.com/18193802/148817867-3b26574b-83a1-4890-8591-12ad10d0ca44.png) |

- super interface methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/153726775-659f0acf-2f30-4e04-850c-9ac156f863cb.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/153724644-8f059e92-4806-46c6-9e5d-64b346edc27c.png)

- `each` and `eachWithIndex` extension methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/150839924-185481ab-fa74-45f5-93cf-86f08634c0a8.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/150835589-1d5921c2-1bc8-48da-a0e3-28cf274ac12e.png)

- extension method that overloads declared method(s)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/149833372-c260b3f7-aa19-4aca-afd6-307bbc5d476a.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/149822084-37d4d779-6ad2-4922-9d00-a22b10d741af.png)

- `@Category` method `this` and `super` within gstring

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/149865863-21668485-e9f7-45d1-8e68-5ed75efa2c76.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/149862333-bc82995f-5cd1-4020-aa21-0b7dfdeab061.png)

- statements in deprecated class

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/150217255-8be31b8c-c2d8-4c78-854d-e15404aa5d77.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/150210822-99d400b4-e839-4ac3-b315-0ed6a907e8da.png)


## Resolved Issues

- [1331](https://github.com/groovy/groovy-eclipse/issues/1331): Fix type inferencing and syntax highlighting for assignments in map-based types
- [1332](https://github.com/groovy/groovy-eclipse/issues/1332): Add support for Eclipse 4.23 (2022-03)
- [1335](https://github.com/groovy/groovy-eclipse/issues/1335): Fix type inferencing, syntax highlighting and code navigation for extension method that overloads declared method(s)
- [1336](https://github.com/groovy/groovy-eclipse/issues/1336): Fix type inferencing and syntax highlighting for @Category method this and super within gstring
- [1337](https://github.com/groovy/groovy-eclipse/issues/1337): Fix syntax highlighting for statements in deprecated class
- [1339](https://github.com/groovy/groovy-eclipse/issues/1339): Fix type inferencing for each and eachWithIndex extension methods
- [1340](https://github.com/groovy/groovy-eclipse/issues/1340): Support annotation attribute with array class literal
- [1341](https://github.com/groovy/groovy-eclipse/issues/1341): Add support for Groovy 4.0.0
- [1342](https://github.com/groovy/groovy-eclipse/issues/1342): Stack overflow during Organize Imports for class with self-referential type parameter
- [1343](https://github.com/groovy/groovy-eclipse/issues/1343): Fix static and object initializer folding
- [1344](https://github.com/groovy/groovy-eclipse/issues/1344): Fix type inferencing, syntax highlighting and content assist for super interface methods
- [1346](https://github.com/groovy/groovy-eclipse/issues/1346): Add support for Groovy 4.0.1
- [1347](https://github.com/groovy/groovy-eclipse/issues/1347): Add support for Groovy 3.0.10
- [1348](https://github.com/groovy/groovy-eclipse/issues/1348): Add support for Groovy 2.5.16
- [1349](https://github.com/groovy/groovy-eclipse/issues/1349): STC: NullPointerException for raw type guard followed by parameterized method call
- [1353](https://github.com/groovy/groovy-eclipse/issues/1353): Compiler creates different byte code on Linux vs Windows/MacOS

## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.23
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.5.0.v202203311327-e2203-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.23/org.codehaus.groovy-4.5.0.v202203311327-e2203-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311326-e2112-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.22/org.codehaus.groovy-4.5.0.v202203311326-e2112-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311330-e2109-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.21/org.codehaus.groovy-4.5.0.v202203311330-e2109-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311337-e2106-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.20/org.codehaus.groovy-4.5.0.v202203311337-e2106-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311338-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.19/org.codehaus.groovy-4.5.0.v202203311338-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311340-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.18/org.codehaus.groovy-4.5.0.v202203311340-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311341-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.17/org.codehaus.groovy-4.5.0.v202203311341-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311345-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.16/org.codehaus.groovy-4.5.0.v202203311345-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311345-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.15/org.codehaus.groovy-4.5.0.v202203311345-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311348-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.14/org.codehaus.groovy-4.5.0.v202203311348-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311348-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.13/org.codehaus.groovy-4.5.0.v202203311348-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311351-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.12/org.codehaus.groovy-4.5.0.v202203311351-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311351-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.11/org.codehaus.groovy-4.5.0.v202203311351-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311355-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.10/org.codehaus.groovy-4.5.0.v202203311355-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.5.0.v202203311354-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.5.0/e4.9/org.codehaus.groovy-4.5.0.v202203311354-e1809-RELEASE-updatesite.zip)



# 4.4.0

Greclipse 4.4.0 was released on December 31st 2021.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0rc2

The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.22 (2021-12)

### Support for Java 17

As of Eclipse 4.22, [Java 17 is supported](https://www.eclipse.org/eclipse/news/4.22/jdt.php#Java_17).  It can be combined with Groovy 3 (or greater).

### Support for Record types in New Groovy Type wizard

![](https://user-images.githubusercontent.com/18193802/146600868-171b964a-5794-40e7-a33c-9323179d4510.png)

![](https://user-images.githubusercontent.com/18193802/146600881-5eab9c4c-0d1d-4cb7-9bb3-83681b2ea6ad.png)

### Launch Config classpath refresh

*Run As > Groovy Script* (or *Console* or *Shell*) picks up changes to the project's classpath for an existing launch config.  Previously you would be required to manually delete the launch config to achieve the same result.

### Compiler Fixes

- backport fixes and tests

  [GROOVY-1736](https://github.com/groovy/groovy-eclipse/commit/0fcd98359200e87abb7a8dabdf4811024e87b266)
  [GROOVY-3945](https://github.com/groovy/groovy-eclipse/commit/607112d917183e6256931b49e6f28c8d7ec468f4)
  [GROOVY-5450](https://github.com/groovy/groovy-eclipse/commit/32933fa37425a1ab9bd9fcfa3460cc540710a4cc)
  [GROOVY-5502](https://github.com/groovy/groovy-eclipse/commit/0873c66363ee2160b2d73760e064ab2914443d38)
  [GROOVY-5736](https://github.com/groovy/groovy-eclipse/commit/8144a708ce2726e44f7191cdbf9cbd4abf621416)
  [GROOVY-5746](https://github.com/groovy/groovy-eclipse/commit/bc05754a9f4f2ae8986fb1ec9dfd78d8ae3bca19)
  [GROOVY-5746 (pt.2)](https://github.com/groovy/groovy-eclipse/commit/2b4f3ca672f3f60ca8d05884c8ccf96310c5ffb5)
  [GROOVY-6097](https://github.com/groovy/groovy-eclipse/commit/0fcd98359200e87abb7a8dabdf4811024e87b266)
  [GROOVY-6137](https://github.com/groovy/groovy-eclipse/commit/bc05754a9f4f2ae8986fb1ec9dfd78d8ae3bca19)
  [GROOVY-6137 (pt.2)](https://github.com/groovy/groovy-eclipse/commit/e2743d47904726657b8dba866a02b347b1dbac6d)
  [GROOVY-6328](https://github.com/groovy/groovy-eclipse/commit/7b3fac3a229b74d82f093572e3ea04c9133e162b)
  [GROOVY-6603](https://github.com/groovy/groovy-eclipse/commit/526ba6f92d37c7e5489897a3c0587b53336df74a)
  [GROOVY-6787](https://github.com/groovy/groovy-eclipse/commit/4dd0ccc2f243014bfe9394a372f5bfd4d10d2762)
  [GROOVY-6802](https://github.com/groovy/groovy-eclipse/commit/5cdfa556aabbe9991f9f60f4ba7e4dd03a2f534f)
  [GROOVY-6803](https://github.com/groovy/groovy-eclipse/commit/5cdfa556aabbe9991f9f60f4ba7e4dd03a2f534f)
  [GROOVY-6919](https://github.com/groovy/groovy-eclipse/commit/4dd0ccc2f243014bfe9394a372f5bfd4d10d2762)
  [GROOVY-6954](https://github.com/groovy/groovy-eclipse/commit/c66e026a8f4aa5acb8be6eac89c66dd4f97ad550)
  [GROOVY-7300](https://github.com/groovy/groovy-eclipse/commit/0fcd98359200e87abb7a8dabdf4811024e87b266)
  [GROOVY-7439](https://github.com/groovy/groovy-eclipse/commit/8144a708ce2726e44f7191cdbf9cbd4abf621416)
  [GROOVY-7473](https://github.com/groovy/groovy-eclipse/commit/bc05754a9f4f2ae8986fb1ec9dfd78d8ae3bca19)
  [GROOVY-7473 (pt.2)](https://github.com/groovy/groovy-eclipse/commit/e2743d47904726657b8dba866a02b347b1dbac6d)
  [GROOVY-7490](https://github.com/groovy/groovy-eclipse/commit/607112d917183e6256931b49e6f28c8d7ec468f4)
  [GROOVY-7890](https://github.com/groovy/groovy-eclipse/commit/b8a747ff3eb562ee9a235ead0071afa0abbec280)
  [GROOVY-7924](https://github.com/groovy/groovy-eclipse/commit/0fcd98359200e87abb7a8dabdf4811024e87b266)
  [GROOVY-8050](https://github.com/groovy/groovy-eclipse/commit/6a018e0b4e6c52720aaef88e72093d94cbd31484)
  [GROOVY-8389](https://github.com/groovy/groovy-eclipse/commit/607112d917183e6256931b49e6f28c8d7ec468f4)
  [GROOVY-8693](https://github.com/groovy/groovy-eclipse/commit/222874267abb88b6a65479eebd975bc4aab68613)
  [GROOVY-9006](https://github.com/groovy/groovy-eclipse/commit/f4c4abfcc38e0349cdcf0d8240ac019f44108d7d)
  [GROOVY-9127](https://github.com/groovy/groovy-eclipse/commit/32933fa37425a1ab9bd9fcfa3460cc540710a4cc)
  [GROOVY-9272](https://github.com/groovy/groovy-eclipse/commit/3c41c37dc3615122f0089c774dabc31987bb9926)
  [GROOVY-9391](https://github.com/groovy/groovy-eclipse/commit/fe8f02d5f3892906da0b2cef476cb0c4e51fe893)
  [GROOVY-9500](https://github.com/groovy/groovy-eclipse/commit/c0a885034a50ced00555d39931fb309d57c2101c)
  [GROOVY-9851](https://github.com/groovy/groovy-eclipse/commit/f35ca2b2873addb5797e7a443eb9451a322a1670)
  [GROOVY-10055](https://github.com/groovy/groovy-eclipse/commit/5077522b69bdbf58bec6d08a23ba89e8cb2e1b44)
  [GROOVY-10166](https://github.com/groovy/groovy-eclipse/commit/5077522b69bdbf58bec6d08a23ba89e8cb2e1b44)
  [GROOVY-10218](https://github.com/groovy/groovy-eclipse/commit/bbf178ad26102cc254ca666079dc027b878cef3e)
  [GROOVY-10228](https://github.com/groovy/groovy-eclipse/commit/59193b36bc4ee44d72f29159725fd8fe0f022a22)
  [GROOVY-10229](https://github.com/groovy/groovy-eclipse/commit/39e19d5dbd6315b8705c57d1caeb2ebe10bd1d97)
  [GROOVY-10230](https://github.com/groovy/groovy-eclipse/commit/a0d11412d97ab885e72724a93ac0a09cd6f3e0f2)
  [GROOVY-10249](https://github.com/groovy/groovy-eclipse/commit/97e2b0f726a2a033333e550d262d6d3ba7c02bad)
  [GROOVY-10269](https://github.com/groovy/groovy-eclipse/commit/267a782220919547c9ff322a08b34dac03759f87)
  [GROOVY-10277](https://github.com/groovy/groovy-eclipse/commit/0d5285f3c9f5d40147409a4ef6a31e9ecacba4c9)
  [GROOVY-10280](https://github.com/groovy/groovy-eclipse/commit/12e7ac35a2c47c2d2a6b844492d8b2dfacde93e2)
  [GROOVY-10282](https://github.com/groovy/groovy-eclipse/commit/845f9fca620ee428e960f9b2b7ded6d965ebbb9a)
  [GROOVY-10283](https://github.com/groovy/groovy-eclipse/commit/12e7ac35a2c47c2d2a6b844492d8b2dfacde93e2)
  [GROOVY-10289](https://github.com/groovy/groovy-eclipse/commit/2b8eff54eb90913b4f008065b18fdaf479017845)
  [GROOVY-10291](https://github.com/groovy/groovy-eclipse/commit/8ca4d13c284fabe38d9b8f87582b07ebc5ae4422)
  [GROOVY-10294](https://github.com/groovy/groovy-eclipse/commit/d1a6999d664af6d8d0fb2f6cdc13c06da5f77f83)
  [GROOVY-10295](https://github.com/groovy/groovy-eclipse/commit/904bb93e23caf7acc60cf4a4bbc7f5442f068f76)
  [GROOVY-10306](https://github.com/groovy/groovy-eclipse/commit/bbf178ad26102cc254ca666079dc027b878cef3e)
  [GROOVY-10308](https://github.com/groovy/groovy-eclipse/commit/bd6db5259079839508af636bfb5a365ca18cef13)
  [GROOVY-10309](https://github.com/groovy/groovy-eclipse/commit/a08a8f2d899976725367f2b4a4d6b77f0a6609fe)
  [GROOVY-10310](https://github.com/groovy/groovy-eclipse/commit/59193b36bc4ee44d72f29159725fd8fe0f022a22)
  [GROOVY-10312](https://github.com/groovy/groovy-eclipse/commit/7bec9d242a55f5d21b50b135282a93f43da4e454)
  [GROOVY-10315](https://github.com/groovy/groovy-eclipse/commit/a08a8f2d899976725367f2b4a4d6b77f0a6609fe)
  [GROOVY-10317](https://github.com/groovy/groovy-eclipse/commit/a08a8f2d899976725367f2b4a4d6b77f0a6609fe)
  [GROOVY-10319](https://github.com/groovy/groovy-eclipse/commit/aea831c4d89a4bcef3e8223251ab35a5ffd78fdb)
  [GROOVY-10320](https://github.com/groovy/groovy-eclipse/commit/8dd19b876068629fcf4af8e2ea62801edee9b7d9)
  [GROOVY-10323](https://github.com/groovy/groovy-eclipse/commit/2132dfd03e8bec842e5dc00537e5cd20bb4940bc)
  [GROOVY-10324](https://github.com/groovy/groovy-eclipse/commit/41556b2731403bfe97969248cf835fa946bc9c19)
  [GROOVY-10325](https://github.com/groovy/groovy-eclipse/commit/bcb563904fda2840d380bae0ab64c0bc8efbfb31)
  [GROOVY-10326](https://github.com/groovy/groovy-eclipse/commit/323bf1817e78f10f2da17b453adccdb993574504)
  [GROOVY-10328](https://github.com/groovy/groovy-eclipse/commit/62910e52072126af8f96fe344e508e44e3d6470c)
  [GROOVY-10329](https://github.com/groovy/groovy-eclipse/commit/607112d917183e6256931b49e6f28c8d7ec468f4)
  [GROOVY-10330](https://github.com/groovy/groovy-eclipse/commit/0a77b5e4e11099168b9491756e5808f7731a9bc3)
  [GROOVY-10336](https://github.com/groovy/groovy-eclipse/commit/d47b4aa20404c6f85a6db623105becf4e48ecb17)
  [GROOVY-10337](https://github.com/groovy/groovy-eclipse/commit/f4a0f02ae6fc5043c64212a2ed9e5cca98203891)
  [GROOVY-10339](https://github.com/groovy/groovy-eclipse/commit/d51ff5262ef31a6febedc5de739e8c6cb685b461)
  [GROOVY-10339 (pt.2)](https://github.com/groovy/groovy-eclipse/commit/39e19d5dbd6315b8705c57d1caeb2ebe10bd1d97)
  [GROOVY-10341](https://github.com/groovy/groovy-eclipse/commit/dfe32b0a5f4fc68ae4279b5a4e887f46bb537d8f)
  [GROOVY-10344](https://github.com/groovy/groovy-eclipse/commit/a0d11412d97ab885e72724a93ac0a09cd6f3e0f2)
  [GROOVY-10347](https://github.com/groovy/groovy-eclipse/commit/3e5aebd525f6d6a67612024466b859c652aa782a)
  [GROOVY-10347 (pt.2)](https://github.com/groovy/groovy-eclipse/commit/39e19d5dbd6315b8705c57d1caeb2ebe10bd1d97)
  [GROOVY-10351](https://github.com/groovy/groovy-eclipse/commit/54e560aca65e4ec9b87134bc58f35d004b385b7e)
  [GROOVY-10372](https://github.com/groovy/groovy-eclipse/commit/0b1d2793d2325ae79a057208aea7b0af9197c5bf)
  [GROOVY-10375](https://github.com/groovy/groovy-eclipse/commit/a1c8e2a0f647457db70b8822a4a77793b81de273)
  [GROOVY-10377](https://github.com/groovy/groovy-eclipse/commit/bc05754a9f4f2ae8986fb1ec9dfd78d8ae3bca19)
  [GROOVY-10379](https://github.com/groovy/groovy-eclipse/commit/363d64053cf0374b4c12e4c5bb4f62d5a0ec8c6a)
  [GROOVY-10380](https://github.com/groovy/groovy-eclipse/commit/222874267abb88b6a65479eebd975bc4aab68613)
  [GROOVY-10381](https://github.com/groovy/groovy-eclipse/commit/222874267abb88b6a65479eebd975bc4aab68613)
  [GROOVY-10383](https://github.com/groovy/groovy-eclipse/commit/e2743d47904726657b8dba866a02b347b1dbac6d)
  [GROOVY-10394](https://github.com/groovy/groovy-eclipse/commit/01289d08c5fc44240f453031bcc3af1c50514ede)
  [GROOVY-10395](https://github.com/groovy/groovy-eclipse/commit/a31702cca3d8dca966a136875d144dbee633d6e0)
  [GROOVY-10396](https://github.com/groovy/groovy-eclipse/commit/7be85a9ed96c9a2e8430a35cf3de8df38e3dd887)
  [GROOVY-10414](https://github.com/groovy/groovy-eclipse/commit/c869670f4a9231dbf5c09e40b3f1637963dfa594)
  [GROOVY-10419](https://github.com/groovy/groovy-eclipse/commit/93eea14edfa61fb108ca141bb1c2e4bc7fa890a8)
  [GROOVY-10424](https://github.com/groovy/groovy-eclipse/commit/f21db4836271209deacea0944dcf620a08013aac)
  [GROOVY-10433](https://github.com/groovy/groovy-eclipse/commit/7e58b8c665910209f28f8c0b22a668c95b052397)

### Content Assist

- Format Source (Ctrl+Shift+F) curly brace handling in the presence of single-line comment(s)

- Organize Imports (Ctrl+Shift+O) title-case variables handling

### Syntax Highlighting and Type Inferencing

- yield within `switch` expression

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/135893162-5db0d637-2f65-4f26-8258-85e1c5b81556.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/135890282-911bbae2-d75e-44f1-8ad7-0d676ece1ea0.png)

- `sealed`, `non-sealed` and `permits` restricted identifiers

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/147613613-ae9cabe4-cfb0-46fb-98e1-6e9f78b2d9d0.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/135893939-dc01de8e-352e-4566-8868-af941019efa7.png)

- compact constructor component references

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/147710513-34511ca3-a873-4962-8f6b-698372913a06.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/147704092-d64f1e2e-beb2-4341-aefe-06bcdc66a0ae.png)

- compact constructor folding control

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/147793097-8a4403d8-2aea-4aa3-9fb6-052f80f3ed35.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/147791558-fc493dd7-f7a7-4946-b3f5-d1f8bbfa09b0.png)

- `constructor` and `static` metaclass properties

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/136594151-aabf5274-8afd-4462-8c92-0a2a6457e362.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/136582669-533d3188-0037-4ec8-94ec-4d42c8740d99.png)

- implicit constructor call of static inner class

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/136630004-a14d6efd-94a2-4576-966a-a0a06c8cb229.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/136629609-e8e5f62f-dc1a-46e7-9c6e-e31846606a11.png)

- static import of callable property

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/138970660-56c9b547-e99b-4116-9c09-657e1678ffe8.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/138921151-86221a58-51e4-4492-ab25-9c124e76d9ea.png)

- `this.name` within map-based type

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/139492137-06a0741d-4fc4-45be-8bf9-e86d2794dbb7.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/139491047-ffd3e913-c9c2-41d5-85ec-f7abd204332d.png)


## Resolved Issues

- [1299](https://github.com/groovy/groovy-eclipse/issues/1299): Run as Groovy Script does not refresh classpath of existing launch config
- [1300](https://github.com/groovy/groovy-eclipse/issues/1300): "refers to the missing type" error in Greclipse (not Groovy)
- [1302](https://github.com/groovy/groovy-eclipse/issues/1302): Add support for Eclipse 4.22 (2021-12)
- [1303](https://github.com/groovy/groovy-eclipse/issues/1303): Add support for Java 17
- [1304](https://github.com/groovy/groovy-eclipse/issues/1304): Fix syntax highlighting for yield within `switch` expression
- [1305](https://github.com/groovy/groovy-eclipse/issues/1305): Fix syntax highlighting for `sealed`, `non-sealed` and `permits` restricted identifiers
- [1306](https://github.com/groovy/groovy-eclipse/issues/1306): Fix type inferencing and syntax highlighting for `constructor` and `static` metaclass properties
- [1307](https://github.com/groovy/groovy-eclipse/issues/1307): Fix syntax highlighting for implicit constructor call of static inner class
- [1309](https://github.com/groovy/groovy-eclipse/issues/1309): Fix type inferencing, syntax highlighting and import organization for static import of callable property
- [1311](https://github.com/groovy/groovy-eclipse/issues/1311): Fix type inferencing and syntax highlighting for `this.name` within map-based type
- [1313](https://github.com/groovy/groovy-eclipse/issues/1313): Add support for Groovy 4.0b2
- [1314](https://github.com/groovy/groovy-eclipse/issues/1314): Add support of JDK17 for `groovy-eclipse-compiler`
- [1315](https://github.com/groovy/groovy-eclipse/issues/1315): Add support for Groovy 4.0rc1
- [1316](https://github.com/groovy/groovy-eclipse/issues/1316): Add `record` support to New Groovy Type wizard
- [1317](https://github.com/groovy/groovy-eclipse/issues/1317): Organize Imports reports missing type for title-case variables
- [1318](https://github.com/groovy/groovy-eclipse/issues/1318): Formatter - curly bracket is not moved to same line
- [1320](https://github.com/groovy/groovy-eclipse/issues/1320): Elvis assignment causes stack overflow in editor
- [1324](https://github.com/groovy/groovy-eclipse/issues/1324): Add support for Groovy 4.0rc2
- [1325](https://github.com/groovy/groovy-eclipse/issues/1325): Fix type inferencing and syntax highlighting for compact constructor component references
- [1327](https://github.com/groovy/groovy-eclipse/issues/1327): Static type checking fails in Greclipse within closure (closure declared argument types ignored)
- [1328](https://github.com/groovy/groovy-eclipse/issues/1328): Fix folding and syntax highlighting for compact constructor


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.22
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.4.0.v202112311714-e2112-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.22/org.codehaus.groovy-4.4.0.v202112311714-e2112-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311604-e2109-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.21/org.codehaus.groovy-4.4.0.v202112311604-e2109-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311605-e2106-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.20/org.codehaus.groovy-4.4.0.v202112311605-e2106-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311606-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.19/org.codehaus.groovy-4.4.0.v202112311606-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311617-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.18/org.codehaus.groovy-4.4.0.v202112311617-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311618-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.17/org.codehaus.groovy-4.4.0.v202112311618-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311619-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.16/org.codehaus.groovy-4.4.0.v202112311619-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311621-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.15/org.codehaus.groovy-4.4.0.v202112311621-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311725-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.14/org.codehaus.groovy-4.4.0.v202112311725-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311738-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.13/org.codehaus.groovy-4.4.0.v202112311738-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311744-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.12/org.codehaus.groovy-4.4.0.v202112311744-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311752-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.11/org.codehaus.groovy-4.4.0.v202112311752-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311800-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.10/org.codehaus.groovy-4.4.0.v202112311800-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.4.0.v202112311806-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.4.0/e4.9/org.codehaus.groovy-4.4.0.v202112311806-e1809-RELEASE-updatesite.zip)



# 4.3.0

Greclipse 4.3.0 was released on September 30th 2021.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0b1
- Groovy 3.0.9
- Groovy 2.5.15

The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.21 (2021-09)

### Compatibility Improvements

- [resolved compatibility issue](https://github.com/groovy/groovy-eclipse/commit/c0907a176aa40af71d6dabf9d3a2f216ae50df00) with m2e Maven Console

- improved [Remote Project](https://projects.eclipse.org/projects/tools.tm) support

### Compiler Fixes

- backport fixes and tests

  [GROOVY-8917](https://github.com/groovy/groovy-eclipse/commit/c1c4fefd7e687d3e7914bc4eca43f905f873c446)
  [GROOVY-8947](https://github.com/groovy/groovy-eclipse/commit/1ae3081bd43ff4816170ced9175c16bebee5fb7b)
  [GROOVY-9347](https://github.com/groovy/groovy-eclipse/commit/c1c4fefd7e687d3e7914bc4eca43f905f873c446)
  [GROOVY-9678](https://github.com/groovy/groovy-eclipse/commit/8965faaf6789ba84c6c83bfbc2481776dae08a6d)
  [GROOVY-9790](https://github.com/groovy/groovy-eclipse/commit/c51fb47eaffb811e0ae62cee06a7740dde7fc6ea)
  [GROOVY-10049](https://github.com/groovy/groovy-eclipse/commit/c1c4fefd7e687d3e7914bc4eca43f905f873c446)
  [GROOVY-10089](https://github.com/groovy/groovy-eclipse/commit/c51fb47eaffb811e0ae62cee06a7740dde7fc6ea)
  [GROOVY-10094](https://github.com/groovy/groovy-eclipse/commit/29ebe973cddebc5999ab068c988c24a82557037a)
  [GROOVY-10104](https://github.com/groovy/groovy-eclipse/commit/29ebe973cddebc5999ab068c988c24a82557037a)
  [GROOVY-10107](https://github.com/groovy/groovy-eclipse/commit/5255a655280d2f7880b9b2070aa12a17c9e65bf8)
  [GROOVY-10121](https://github.com/groovy/groovy-eclipse/commit/fea931509e1bad0979eeca55e541db556ca5249c)
  [GROOVY-10159](https://github.com/groovy/groovy-eclipse/commit/01cc9acb967652ea6276ab577ebccfb5a537f57f)
  [GROOVY-10166](https://github.com/groovy/groovy-eclipse/commit/23a8af4a1d67b03fd2a8a8b8cda0c0386be8170b)
  [GROOVY-10178](https://github.com/groovy/groovy-eclipse/commit/97a285d6ab00047c067e58aab91107f25c986566)
  [GROOVY-10179](https://github.com/groovy/groovy-eclipse/commit/ef0931bf71a1884b878aa05ad1c84ba64c77a734)
  [GROOVY-10180](https://github.com/groovy/groovy-eclipse/commit/ef0931bf71a1884b878aa05ad1c84ba64c77a734)
  [GROOVY-10188](https://github.com/groovy/groovy-eclipse/commit/463ecb7f0f5b13a33a72d7103608fd90435768f4)
  [GROOVY-10191](https://github.com/groovy/groovy-eclipse/commit/c094959f07ae26dd52e84db20a905078ebafef70)
  [GROOVY-10197](https://github.com/groovy/groovy-eclipse/commit/248b14e1a3dc84a280c05981dd847266af809389)
  [GROOVY-10199](https://github.com/groovy/groovy-eclipse/commit/0db55ae52575048f1d941afea3a4d27e085a3daf)
  [GROOVY-10200](https://github.com/groovy/groovy-eclipse/commit/5a0f8f7de1b3b04a4ba3e112266afdba1196ab4f)
  [GROOVY-10217](https://github.com/groovy/groovy-eclipse/commit/c51fb47eaffb811e0ae62cee06a7740dde7fc6ea)
  [GROOVY-10220](https://github.com/groovy/groovy-eclipse/commit/5255a655280d2f7880b9b2070aa12a17c9e65bf8)
  [GROOVY-10225](https://github.com/groovy/groovy-eclipse/commit/65042d1b971c07f3fcd1ae7c8224bd21312834dd)
  [GROOVY-10229](https://github.com/groovy/groovy-eclipse/commit/cbfdfe9ea5898dee596f530f1de7bc97b6cb7bde)
  [GROOVY-10234](https://github.com/groovy/groovy-eclipse/commit/8328da8a6f0fe83b2b009c1d9e44d74ba175a99c)
  [GROOVY-10235](https://github.com/groovy/groovy-eclipse/commit/5255a655280d2f7880b9b2070aa12a17c9e65bf8)
  [GROOVY-10236](https://github.com/groovy/groovy-eclipse/commit/d4984062511e3cf8ff5b6cd4dd76008a74848667)
  [GROOVY-10239](https://github.com/groovy/groovy-eclipse/commit/4665fa138aea9a5e418169a50e34a3854b034b76)
  [GROOVY-10249](https://github.com/groovy/groovy-eclipse/commit/c51f96d5dd86c0a27f1e348e4fce49fcd4c1c585)
  [GROOVY-10254](https://github.com/groovy/groovy-eclipse/commit/d0ef1facf6c77f862702a104b779d3a0dcafdf20)
  [GROOVY-10256](https://github.com/groovy/groovy-eclipse/commit/5255a655280d2f7880b9b2070aa12a17c9e65bf8)

- `BigDecimal` and `BigInteger` references in source with no imports

- `ResolveVisitor` and `VariableScopeVisitor` applied in [single pass](https://github.com/groovy/groovy-eclipse/commit/e9b3d70f6e9c3467af4fa97af361e4a64d7defb7)

### Content Assist

- "Replace method call with property expression" supports setter with named argument

- "Replace method call with property expression" inserts qualifier to maintain semantics of property

### Syntax Highlighting and Type Inferencing

- \[Bb\]oolean properties

  - "is" method is preferred over "get" method for `boolean`
  - "is" mehtod is not considered accessor for `Boolean` -- [GROOVY-10133](https://issues.apache.org/jira/browse/GROOVY-10133)
  - "super.name" is hard-wired to "get" method for `boolean` -- [GROOVY-6097](https://issues.apache.org/jira/browse/GROOVY-6097)

- dynamic closure parameter

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/126400199-891b9b23-6ea7-449c-aec5-425f4ea0c964.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/126396335-bebfdf55-69f9-4804-bfb1-1356e7af905d.png)

- method call with `Map` delegate

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/125483401-d94aea58-646b-4ac5-af9f-23f65fff7b94.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/125474178-9379a5fb-044c-43c4-9653-b8bc1ef12a37.png)

- `instanceof` and parameterized types

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/135716474-fa0e9af3-f3fd-4f3f-a62e-a2dd02231c5f.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/126511507-12c5dd37-a9bc-4d95-94fe-a41e8027761f.png)


## Resolved Issues

- [1275](https://github.com/groovy/groovy-eclipse/issues/1275): Groovy-Eclipse 4.2.0 <-> m2e console
- [1276](https://github.com/groovy/groovy-eclipse/issues/1276): Add support for Eclipse 4.21 (2021-09)
- [1277](https://github.com/groovy/groovy-eclipse/issues/1277): Fix type inferencing, syntax highlighting and code navigation for method call with `Map` delegate
- [1278](https://github.com/groovy/groovy-eclipse/issues/1278): Quick Assist "Replace method call with property expression" does not work on setter with named argument(s)
- [1281](https://github.com/groovy/groovy-eclipse/issues/1281): Type inferencing error (only in Eclipse, not in `groovyc`)
- [1282](https://github.com/groovy/groovy-eclipse/issues/1282): Fix type inferencing for dynamic closure parameter
- [1283](https://github.com/groovy/groovy-eclipse/issues/1283): `NullPointerException` on Remote Project
- [1286](https://github.com/groovy/groovy-eclipse/issues/1286): Can't install groovy-eclipse and web-developer tools at the same time
- [1288](https://github.com/groovy/groovy-eclipse/issues/1288): Quick Assist "Replace method call with property expression" inserts qualifier to maintain semantics of property
- [1289](https://github.com/groovy/groovy-eclipse/issues/1289): Improve support for `BigDecimal` and `BigInteger`
- [1295](https://github.com/groovy/groovy-eclipse/issues/1295): Add support for Groovy 2.5.15
- [1296](https://github.com/groovy/groovy-eclipse/issues/1296): Add support for Groovy 3.0.9
- [1297](https://github.com/groovy/groovy-eclipse/issues/1297): Add support for Groovy 4.0b1


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.21
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.3.0.v202109301420-e2109-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.21/org.codehaus.groovy-4.3.0.v202109301420-e2109-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301428-e2106-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.20/org.codehaus.groovy-4.3.0.v202109301428-e2106-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301431-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.19/org.codehaus.groovy-4.3.0.v202109301431-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301435-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.18/org.codehaus.groovy-4.3.0.v202109301435-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301800-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.17/org.codehaus.groovy-4.3.0.v202109301800-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301504-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.16/org.codehaus.groovy-4.3.0.v202109301504-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301615-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.15/org.codehaus.groovy-4.3.0.v202109301615-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301621-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.14/org.codehaus.groovy-4.3.0.v202109301621-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301633-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.13/org.codehaus.groovy-4.3.0.v202109301633-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301638-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.12/org.codehaus.groovy-4.3.0.v202109301638-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301640-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.11/org.codehaus.groovy-4.3.0.v202109301640-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301651-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.10/org.codehaus.groovy-4.3.0.v202109301651-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.3.0.v202109301656-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.3.0/e4.9/org.codehaus.groovy-4.3.0.v202109301656-e1809-RELEASE-updatesite.zip)



# 4.2.0

Greclipse 4.2.0 was released on June 30th 2021.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0a3
- Groovy 3.0.8

The new antlr4-based Parrot Parser is disabled by default.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.20 (2021-06)

### Support for Java 16

As of Eclipse 4.20, [Java 16 is supported](https://www.eclipse.org/eclipse/news/4.20/jdt.php#Java_16).  It can be combined with Groovy 3 (or greater).

### Conflict with `logback-classic` raised during installation

When installing Groovy Development Tools, you may now be presented with this dialog:

![image](https://user-images.githubusercontent.com/18193802/115299253-2e24f280-a124-11eb-98f1-6a618ed75d43.png)

If you choose to proceed, the resulting eclipse install should not have an issue with multiple Groovy Compiler bundles.

### Compiler Fixes

- backport fixes and tests

  [GROOVY-3421](https://github.com/groovy/groovy-eclipse/commit/81aa7e3d41dd116ef26071b5421246a33e8de495)
  [GROOVY-4320](https://github.com/groovy/groovy-eclipse/commit/50e0e979d318657c81ad4804433562481f5891d7)
  [GROOVY-4516](https://github.com/groovy/groovy-eclipse/commit/50e0e979d318657c81ad4804433562481f5891d7)
  [GROOVY-5239](https://github.com/groovy/groovy-eclipse/commit/a1041c7ab9e52ecce6349fe4e958d42ee0515424)
  [GROOVY-5278](https://github.com/groovy/groovy-eclipse/commit/3a033f0122c4bb4bea42adf4344b8ea94fb9404d)
  [GROOVY-5364](https://github.com/groovy/groovy-eclipse/commit/359b06c16b10486801a60fee5d5a20c65c0b17d6)
  [GROOVY-5441](https://github.com/groovy/groovy-eclipse/commit/0060908f4d62536344d1c8530b37e01368474567)
  [GROOVY-5523](https://github.com/groovy/groovy-eclipse/commit/a35832dc02aec9aeff6be80706402096042de622)
  [GROOVY-5692](https://github.com/groovy/groovy-eclipse/commit/94bf735b4a11ad604ca74f378fe07735448675f8)
  [GROOVY-6747](https://github.com/groovy/groovy-eclipse/commit/3a033f0122c4bb4bea42adf4344b8ea94fb9404d)
  [GROOVY-6782](https://github.com/groovy/groovy-eclipse/commit/ca900fbd37e95a2786e7f43041f414103dced479)
  [GROOVY-6851](https://github.com/groovy/groovy-eclipse/commit/30802926bc1e28cfabddb327127bb02b2d31f392)
  [GROOVY-6912](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-7106](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-7128](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-7274](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-7363](https://github.com/groovy/groovy-eclipse/commit/c70339dc123fdf1f2f2654f9bcb6f5a9f0afc4e3)
  [GROOVY-7686](https://github.com/groovy/groovy-eclipse/commit/3a033f0122c4bb4bea42adf4344b8ea94fb9404d)
  [GROOVY-7753](https://github.com/groovy/groovy-eclipse/commit/a35832dc02aec9aeff6be80706402096042de622)
  [GROOVY-8001](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-8111](https://github.com/groovy/groovy-eclipse/commit/c5ca6a445b647e8f3ab14c64b5f5b1edaa9ad01d)
  [GROOVY-8202](https://github.com/groovy/groovy-eclipse/commit/3c7b1b38bab90ecb4ecd7e6eaa6eb2225006eea0)
  [(pt.2)](https://github.com/groovy/groovy-eclipse/commit/bff147bc8ee007f53c4d63a48c9289ecc2cff820)
  [GROOVY-8304](https://github.com/groovy/groovy-eclipse/commit/74e24d8fd5aa45e3ec694fab2b42aec48b6d851c)
  [GROOVY-8310](https://github.com/groovy/groovy-eclipse/commit/e66f8fba05c5255d3b9be037ecea0d23ee205393)
  [GROOVY-8409](https://github.com/groovy/groovy-eclipse/commit/74e24d8fd5aa45e3ec694fab2b42aec48b6d851c)
  [GROOVY-8638](https://github.com/groovy/groovy-eclipse/commit/c70339dc123fdf1f2f2654f9bcb6f5a9f0afc4e3)
  [GROOVY-8909](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-8946](https://github.com/groovy/groovy-eclipse/commit/058310cb700473827fbeb120e56cb1b43d868b45)
  [GROOVY-8974](https://github.com/groovy/groovy-eclipse/commit/e50f68f697948cbc6a5970456f4e9bfd54343052)
  [(pt.2)](https://github.com/groovy/groovy-eclipse/commit/ca900fbd37e95a2786e7f43041f414103dced479)
  [GROOVY-8983](https://github.com/groovy/groovy-eclipse/commit/f863d7eb0d2052e4ab301405f2cbc18ecda90b3d)
  [GROOVY-8984](https://github.com/groovy/groovy-eclipse/commit/f863d7eb0d2052e4ab301405f2cbc18ecda90b3d)
  [GROOVY-9033](https://github.com/groovy/groovy-eclipse/commit/724f552b00967bdf540cb20e5cbdd958c47798ea)
  [(pt.2)](https://github.com/groovy/groovy-eclipse/commit/ca900fbd37e95a2786e7f43041f414103dced479)
  [GROOVY-9151](https://github.com/groovy/groovy-eclipse/commit/30802926bc1e28cfabddb327127bb02b2d31f392)
  [GROOVY-9800](https://github.com/groovy/groovy-eclipse/commit/cb5e3a80379c2c693d812d56b047003259db3fb9)
  [GROOVY-9803](https://github.com/groovy/groovy-eclipse/commit/74e24d8fd5aa45e3ec694fab2b42aec48b6d851c)
  [GROOVY-9844](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-9902](https://github.com/groovy/groovy-eclipse/commit/74e24d8fd5aa45e3ec694fab2b42aec48b6d851c)
  [GROOVY-9971](https://github.com/groovy/groovy-eclipse/commit/d58fda309113c6d14b4f7f15cc6dd6b331c03a07)
  [(pt.2)](https://github.com/groovy/groovy-eclipse/commit/bff147bc8ee007f53c4d63a48c9289ecc2cff820)
  [GROOVY-9972](https://github.com/groovy/groovy-eclipse/commit/a35832dc02aec9aeff6be80706402096042de622)
  [GROOVY-9983](https://github.com/groovy/groovy-eclipse/commit/a35832dc02aec9aeff6be80706402096042de622)
  [GROOVY-9985](https://github.com/groovy/groovy-eclipse/commit/0f77c7444126b4a0dd3f1b554f3ca9e1da922419)
  [GROOVY-10002](https://github.com/groovy/groovy-eclipse/commit/81f32c2f7e2c779a0825a861b41178c43ce99680)
  [GROOVY-10006](https://github.com/groovy/groovy-eclipse/commit/94bf735b4a11ad604ca74f378fe07735448675f8)
  [GROOVY-10010](https://github.com/groovy/groovy-eclipse/commit/47e107eceec086eb5d1365e917e1889f918fddeb)
  [GROOVY-10011](https://github.com/groovy/groovy-eclipse/commit/d6c6b54cb29f60eb77dfc0e8ab6726f4b1cca484)
  [GROOVY-10027](https://github.com/groovy/groovy-eclipse/commit/9d6d7ee529aa11d2ff9cb193f5fcf328c78b6dee)
  [GROOVY-10031](https://github.com/groovy/groovy-eclipse/commit/9d6d7ee529aa11d2ff9cb193f5fcf328c78b6dee)
  [GROOVY-10033](https://github.com/groovy/groovy-eclipse/commit/4c7d8adb0ec8d9c847c562bc7d80d6f28b224d31)
  [(pt.2)](https://github.com/groovy/groovy-eclipse/commit/6d200a4028afbe2bc536d9c3b4a057f1b4f0e482)
  [(pt.3)](https://github.com/groovy/groovy-eclipse/commit/b8b8cbe9de0aa620c3ade22da2a9694f48c80d30)
  [GROOVY-10036](https://github.com/groovy/groovy-eclipse/commit/51e7349e25d2f43537c8d848244cee9df21e6777)
  [GROOVY-10047](https://github.com/groovy/groovy-eclipse/commit/6d200a4028afbe2bc536d9c3b4a057f1b4f0e482)
  [GROOVY-10049](https://github.com/groovy/groovy-eclipse/commit/47fc4ae6366ced8e1c413d1d32ef0858f751cdd0)
  [GROOVY-10051](https://github.com/groovy/groovy-eclipse/commit/0eb2a0f9ceb4e648f4e7169bfa7613522c1c1198)
  [GROOVY-10052](https://github.com/groovy/groovy-eclipse/commit/040a09ce33428ff4b3f046185e219b8a9417481a)
  [GROOVY-10053](https://github.com/groovy/groovy-eclipse/commit/9615572cea77e371852201799ca961ae36fa41be)
  [GROOVY-10056](https://github.com/groovy/groovy-eclipse/commit/2730f3af5b17f57bafb885f257ae7e22e0a608d9)
  [GROOVY-10062](https://github.com/groovy/groovy-eclipse/commit/2730f3af5b17f57bafb885f257ae7e22e0a608d9)
  [GROOVY-10063](https://github.com/groovy/groovy-eclipse/commit/aa1935a07c9dd9e178ecea791c76240ee1906625)
  [GROOVY-10067](https://github.com/groovy/groovy-eclipse/commit/8d80199e1deba00642cb3d24cab873c142df560d)
  [(pt.2)](https://github.com/groovy/groovy-eclipse/commit/74e24d8fd5aa45e3ec694fab2b42aec48b6d851c)
  [GROOVY-10071](https://github.com/groovy/groovy-eclipse/commit/ee8e9e4044cfa3a919a4b7d2d456399fe66f979c)
  [GROOVY-10072](https://github.com/groovy/groovy-eclipse/commit/ee8e9e4044cfa3a919a4b7d2d456399fe66f979c)
  [GROOVY-10075](https://github.com/groovy/groovy-eclipse/commit/940303c5c153a1dcd7d5435c16677ed2d3920887)
  [GROOVY-10080](https://github.com/groovy/groovy-eclipse/commit/bff147bc8ee007f53c4d63a48c9289ecc2cff820)
  [GROOVY-10082](https://github.com/groovy/groovy-eclipse/commit/ee73f400cf55c33ba35aab134b7ca32767569808)
  [(pt.2)](https://github.com/groovy/groovy-eclipse/commit/e66f8fba05c5255d3b9be037ecea0d23ee205393)
  [GROOVY-10086](https://github.com/groovy/groovy-eclipse/commit/08a300c4717f267c93d92ff776f6a61bc0c42609)
  [GROOVY-10088](https://github.com/groovy/groovy-eclipse/commit/a05d0593a0e8fc67d8f43f4dd1a06f9ae0f34e83)
  [GROOVY-10089](https://github.com/groovy/groovy-eclipse/commit/ca900fbd37e95a2786e7f43041f414103dced479)
  [GROOVY-10091](https://github.com/groovy/groovy-eclipse/commit/e66f8fba05c5255d3b9be037ecea0d23ee205393)
  [GROOVY-10093](https://github.com/groovy/groovy-eclipse/commit/75b94061da6711ff78b2ca3d297a1083686a47e2)
  [GROOVY-10098](https://github.com/groovy/groovy-eclipse/commit/d6dfd8b17beb7924b447a34ff229c878826a16fe)
  [GROOVY-10102](https://github.com/groovy/groovy-eclipse/commit/236d19159752c5fabdf3272a23a453ebe255e98b)
  [GROOVY-10104](https://github.com/groovy/groovy-eclipse/commit/30802926bc1e28cfabddb327127bb02b2d31f392)
  [GROOVY-10106](https://github.com/groovy/groovy-eclipse/commit/02b40ca27ffaed364028edd201dd1718b763c9db)
  [GROOVY-10107](https://github.com/groovy/groovy-eclipse/commit/848fd1c4bcd8240e3ecaf7be834e206b17e3eea7)
  [GROOVY-10111](https://github.com/groovy/groovy-eclipse/commit/0f77c7444126b4a0dd3f1b554f3ca9e1da922419)
  [GROOVY-10125](https://github.com/groovy/groovy-eclipse/commit/bf6d32b132e1ac1dbc42027ee88fab903e33ae08)
  [GROOVY-10133](https://github.com/groovy/groovy-eclipse/commit/2cd10d4f438a7ca50b7305b921f1e12d136ed604)
  [GROOVY-10141](https://github.com/groovy/groovy-eclipse/commit/5423f47aa54ed208ac136eff2140c8573c248666)

- multi-dimensional array initializer

  ```groovy
  int[][] array = new int[][]{ new int[]{1}, new int[]{2} }
  assert array.length == 2 // was cast exception at runtime
  assert array[0][0] == 1
  assert array[1][0] == 2
  ```

- missing annotations in JDT model not added to Groovy AST

  Running with JDK 9+ and targeting 8 can introduce `jdk.Profile+Annotation` that cannot be found in JDK 8.

- public, non-static, non-abstract trait methods in JDT model

  Implemented trait methods for source and binary references will not be seen as abstract, prompting editor problem markers and quick fixes.

### Content Assist

- auto-complete template for `def` keyword

  ![](https://user-images.githubusercontent.com/18193802/123679712-6ecc7680-d80d-11eb-80ae-0979a7a44dcb.png)

- method completion proposals vs. method context proposals

  ![](https://user-images.githubusercontent.com/18193802/114588652-86538480-9c4c-11eb-83df-389d6dc7ac0c.png)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/114620144-e9efa900-9c70-11eb-80d0-779928262735.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/114588758-a5521680-9c4c-11eb-97be-7c545e295052.png)

- editor support for dynamic property syntax

  `a.(b.c())` is a lesser-used style where the name of the property is determined by the evaluation of the expression `b.c()`.  Quick fixes and refactorings were failing due to the assumption that a property expression is a sequence of constant expressions.

- Groovy Console and Groovy Shell errors for Groovy 3 and 4

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/119237105-cbe35700-bb00-11eb-9140-52b3df651884.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/119236867-51fe9e00-baff-11eb-888b-cf10f2f3468c.png)

- Organize Imports keeps static imports for default-package types

- Organize Imports keeps static imports for unknown types

### Syntax Highlighting and Type Inferencing

- multi-catch types

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/123340271-8fe14e80-d511-11eb-8cea-33391cdc2370.png)

  ![](https://user-images.githubusercontent.com/18193802/123340249-8b1c9a80-d511-11eb-9648-167436319318.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/123311382-be006780-d4ec-11eb-9ac8-1577c622e50d.png)

- property name beginning with $

  ![](https://user-images.githubusercontent.com/18193802/115078410-33d0cd00-9ec5-11eb-9dba-676c718bc594.png)

- non-delegated method

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/120396428-27c98f00-c2fc-11eb-9c64-d35038f5b281.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/120393688-f64ec480-c2f7-11eb-91e5-7d4f5653bcde.png)

- variadic category methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/121259745-17726080-c876-11eb-85dd-dbf47bdb193e.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/121250528-7088c700-c86b-11eb-8edc-de664447d2b4.png)

- non-public methods in category class

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/117524142-e30f3a00-af81-11eb-8f69-0b6df147030a.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/117522208-9cb4dd80-af77-11eb-8ba8-f340abe64f6a.png)

- super reference to primitive boolean property

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/122459166-365bab80-cf76-11eb-91ce-68a403c687fc.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/122439460-487f1f00-cf61-11eb-89ad-df12d4647f6b.png)

- static methods and properties that hide Class members

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/117729537-965d7600-b1b0-11eb-8f8c-4d1d26b2db84.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/117725394-b427dc80-b1aa-11eb-8800-366658bcc407.png)

- method call with too few type arguments

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/115299154-10578d80-a124-11eb-8408-fb5ff27c8046.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/115283298-c9ac6800-a110-11eb-82bb-841b7d88b98f.png)

- unresolved type parameter in method return type

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/121586909-d440fa80-c9f9-11eb-8776-2b7e1858e229.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/121564222-d5b1f900-c9e0-11eb-9b5d-1c865a9c88a3.png)

- `use` method call with at least one argument plus a trailing closure

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/113746501-05d0d900-96cc-11eb-92ff-6d325dd52fd2.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/113745417-f0a77a80-96ca-11eb-99fd-f37b9ffae7d6.png)


## Resolved Issues

- [1231](https://github.com/groovy/groovy-eclipse/issues/1231): Compile error - No such class: `jdk.Profile+Annotation`
- [1233](https://github.com/groovy/groovy-eclipse/issues/1233): Add support for Eclipse 4.20 (2021-06)
- [1234](https://github.com/groovy/groovy-eclipse/issues/1234): Add support for Java 16
- [1240](https://github.com/groovy/groovy-eclipse/issues/1240): Fix type inferencing and syntax highlighting for `use` method call with at least one argument plus a trailing closure
- [1241](https://github.com/groovy/groovy-eclipse/issues/1241): Parrot Parser: GroovyCastException for multi-dimensional array initializer
- [1242](https://github.com/groovy/groovy-eclipse/issues/1242): Difference in method completion proposals versus method context proposals
- [1243](https://github.com/groovy/groovy-eclipse/issues/1243): Organize imports drops static imports of unknown types
- [1244](https://github.com/groovy/groovy-eclipse/issues/1244): Organize imports drops static imports for default-package types
- [1245](https://github.com/groovy/groovy-eclipse/issues/1245): Add support for Groovy 4.0.0-alpha-3
- [1246](https://github.com/groovy/groovy-eclipse/issues/1246): Add support for Groovy 3.0.8
- [1247](https://github.com/groovy/groovy-eclipse/issues/1247): SC: Fix code select for property name beginning with $
- [1249](https://github.com/groovy/groovy-eclipse/issues/1249): ArrayIndexOutOfBoundsException for method call with too few type arguments
- [1253](https://github.com/groovy/groovy-eclipse/issues/1253): ClassCastException in groovy editor for dynamic property syntax
- [1255](https://github.com/groovy/groovy-eclipse/issues/1255): Add autocomplete support for `def` keyword
- [1256](https://github.com/groovy/groovy-eclipse/issues/1256): Fix type inferencing and syntax highlighting for non-public methods in category class
- [1257](https://github.com/groovy/groovy-eclipse/issues/1257): Fix type inferencing and syntax highlighting for static methods and properties that hide Class members
- [1260](https://github.com/groovy/groovy-eclipse/issues/1260): Groovy Console and Groovy Shell errors for Groovy 3 and 4
- [1262](https://github.com/groovy/groovy-eclipse/issues/1262): Fix type inferencing and code navigation for non-delegated method
- [1265](https://github.com/groovy/groovy-eclipse/issues/1265): Fix type inferencing, syntax highlighting and code navigation for variadic category methods
- [1266](https://github.com/groovy/groovy-eclipse/issues/1266): Fix type inferencing and syntax highlighting for unresolved type parameter in method return type
- [1267](https://github.com/groovy/groovy-eclipse/issues/1267): Groovy-Eclipse sees `trait` as `interface` and urges to implement its methods
- [1268](https://github.com/groovy/groovy-eclipse/issues/1268): Groovy compiler error: exception in phase 'semantic analysis' in source unit 'xxx.groovy' unexpected NullPointerException
- [1269](https://github.com/groovy/groovy-eclipse/issues/1269): Fix type inferencing and syntax highlighting for super reference to primitive boolean property
- [1273](https://github.com/groovy/groovy-eclipse/issues/1273): Fix type inferencing and code navigation for multi-catch types


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.20
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.2.0.v202106301814-e2106-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.20/org.codehaus.groovy-4.2.0.v202106301814-e2106-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301418-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.19/org.codehaus.groovy-4.2.0.v202106301418-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301425-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.18/org.codehaus.groovy-4.2.0.v202106301425-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301433-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.17/org.codehaus.groovy-4.2.0.v202106301433-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301446-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.16/org.codehaus.groovy-4.2.0.v202106301446-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301457-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.15/org.codehaus.groovy-4.2.0.v202106301457-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301504-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.14/org.codehaus.groovy-4.2.0.v202106301504-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301526-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.13/org.codehaus.groovy-4.2.0.v202106301526-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301612-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.12/org.codehaus.groovy-4.2.0.v202106301612-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301618-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.11/org.codehaus.groovy-4.2.0.v202106301618-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301623-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.10/org.codehaus.groovy-4.2.0.v202106301623-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.2.0.v202106301628-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.2.0/e4.9/org.codehaus.groovy-4.2.0.v202106301628-e1809-RELEASE-updatesite.zip)



# 4.1.0

Greclipse 4.1.0 was released on March 31st 2021.

## New and Noteworthy

### Support for new version of Eclipse
- Eclipse 4.19 (2021-03)

### Compiler Fixes

- backport bug fixes

  [GROOVY-6183](https://github.com/groovy/groovy-eclipse/commit/9d28ea6cc490ebbc7a7e8162dc9899f1b0bbb569)
  [GROOVY-6610](https://github.com/groovy/groovy-eclipse/commit/1f25ee5ad3c1c0abf0c05b89653fcaf8418257db)
  [GROOVY-6938](https://github.com/groovy/groovy-eclipse/commit/625858c8310d15ab5bdba8f0d9d797569f6e781e)
  [GROOVY-7945](https://github.com/groovy/groovy-eclipse/commit/91c08da96e1ccc2ba1d66cf652577da68087df27)
  [GROOVY-7996](https://github.com/groovy/groovy-eclipse/commit/559ca2c31415700218c8429e6080ca8b8f3c1cb0)
  [GROOVY-8034](https://github.com/groovy/groovy-eclipse/commit/8a5c8fff3ad7055962d54832b8a9c12530a614e9)
  [GROOVY-8104](https://github.com/groovy/groovy-eclipse/commit/b4e715c50333a11bbfe127d48ab4748e1c71cb21)
  [GROOVY-9524](https://github.com/groovy/groovy-eclipse/commit/f803e4a49fa75909686c1dbc023a4f6b072e1725)
  [GROOVY-9707](https://github.com/groovy/groovy-eclipse/commit/9a8c8d8d94ac532ae1eb3c501855423ca72b521b)
  [GROOVY-9737](https://github.com/groovy/groovy-eclipse/commit/9647879a7de0e4d1731d834e0f594e9541877d0b)
  [GROOVY-9880](https://github.com/groovy/groovy-eclipse/commit/7ebaf4a276de567d9eeeb568ae7b99f10906bf2b)
  [GROOVY-9881](https://github.com/groovy/groovy-eclipse/commit/eda295892f903797fd89a8e6fcd6b40d7d88d672)
  [GROOVY-9882](https://github.com/groovy/groovy-eclipse/commit/ed493332566b819a4a270bbe7994dcadd68903ad)
  [GROOVY-9885](https://github.com/groovy/groovy-eclipse/commit/b84587b09b2a7a400140148151513056a25b52d3)
  [GROOVY-9890](https://github.com/groovy/groovy-eclipse/commit/36020024556a7b102db73c64267636b41d795a8f)
  [GROOVY-9891](https://github.com/groovy/groovy-eclipse/commit/d1022ea871543d7c02f905cde52f9a597f6a4223)
  [GROOVY-9892](https://github.com/groovy/groovy-eclipse/commit/3bf39d8e61f82de324a95cb2ca13fb942c04f682)
  [GROOVY-9893](https://github.com/groovy/groovy-eclipse/commit/89341d0a12c32cbbd4e6a5f4c351537976326922)
  [GROOVY-9896](https://github.com/groovy/groovy-eclipse/commit/7ebaf4a276de567d9eeeb568ae7b99f10906bf2b)
  [GROOVY-9901](https://github.com/groovy/groovy-eclipse/commit/5f81782802ef8be6aa3904aaeb01691d344c3410)
  [GROOVY-9902](https://github.com/groovy/groovy-eclipse/commit/8311a93f3fc69a49f2e08c1a36ade4b1a96668c5)
  [GROOVY-9903](https://github.com/groovy/groovy-eclipse/commit/9c2f0264e53e1a88d9329ec07a0ddf3c234ab8e0)
  [GROOVY-9905](https://github.com/groovy/groovy-eclipse/commit/1b4760f0cb5ff743601b9ca553246ff5f2667d8a)
  [GROOVY-9906](https://github.com/groovy/groovy-eclipse/commit/623da1da449704c0ebbd50e27e4e840000c3aec4)
  [GROOVY-9907](https://github.com/groovy/groovy-eclipse/commit/b9cfd0acf66ad367bf779d61522ec70027a4d6b6)
  [GROOVY-9915](https://github.com/groovy/groovy-eclipse/commit/2d684e9c7339e19ed9f02ba6da9b3cdbca3a34c7)
  [GROOVY-9918](https://github.com/groovy/groovy-eclipse/commit/3e8474d89042123672c8daff7f5b2691f2046123)
  [GROOVY-9935](https://github.com/groovy/groovy-eclipse/commit/49c989ec359f2cfefc6822fe970f1ac749142d83)
  [GROOVY-9938](https://github.com/groovy/groovy-eclipse/commit/ac96a1c910f5c5f714a91bfb98c89965ae07318b)
  [GROOVY-9945](https://github.com/groovy/groovy-eclipse/commit/412a64fba2c57308a5475e2f3917379ab52db982)
  [GROOVY-9948](https://github.com/groovy/groovy-eclipse/commit/fc4caf4a09e6f92c56702cb7e5a873f18b473bfb)
  [GROOVY-9953](https://github.com/groovy/groovy-eclipse/commit/f15b79e3844bf474d50d884d178d916113e1642d)
  [GROOVY-9955](https://github.com/groovy/groovy-eclipse/commit/e6dfebce660c55be6dc30598a3a41f424033042b)
  [GROOVY-9956](https://github.com/groovy/groovy-eclipse/commit/cf4c88add9bd1d93e525e4451359526b97572993)
  [GROOVY-9963](https://github.com/groovy/groovy-eclipse/commit/783164f544814220203353e5362ef2424bc7ce40)
  [GROOVY-9966](https://github.com/groovy/groovy-eclipse/commit/ccc389697e475d5f4df7ddd87d9c679937665d99)
  [GROOVY-9967](https://github.com/groovy/groovy-eclipse/commit/4aaf8f744a6254dc738df869cf6ca84bbaccd043)
  [GROOVY-9968](https://github.com/groovy/groovy-eclipse/commit/26b4c8e3517cfb1504f3cb035893765a97fca631)
  [GROOVY-9970](https://github.com/groovy/groovy-eclipse/commit/06f7e59e1578cbade80696f2dd2af4570ffb25fc)
  [GROOVY-9972](https://github.com/groovy/groovy-eclipse/commit/f3a1511891637265c9b51a33d508d05e742400a7)
  [GROOVY-9973](https://github.com/groovy/groovy-eclipse/commit/009ed382dac418840572d47528c806b244ca4ae1)
  [GROOVY-9974](https://github.com/groovy/groovy-eclipse/commit/a8c2423872308ff6176bc8b94f28aa918615468d)
  [GROOVY-9977](https://github.com/groovy/groovy-eclipse/commit/b4549480f45eb6137d041cda30f0fafcde45cc3f)
  [GROOVY-9982](https://github.com/groovy/groovy-eclipse/commit/8859b2413456c8a091cb9790da13ec7c8c55c10f)
  [GROOVY-9984](https://github.com/groovy/groovy-eclipse/commit/35b49a1109738e24a9cfbf67f7de282009cd5ef4)
  [GROOVY-9985](https://github.com/groovy/groovy-eclipse/commit/eb24b0cf45032c6d6a348773a7d202c27ffe8e9a)
  [GROOVY-9991](https://github.com/groovy/groovy-eclipse/commit/833779497607682a57577a3ffb0bb9fd8dd5fd3c)
  [GROOVY-9995](https://github.com/groovy/groovy-eclipse/commit/a513d635bd6cac094b6b8bbcc1479fb3226e5d4b)
  [GROOVY-9996](https://github.com/groovy/groovy-eclipse/commit/fcbfaabd100359737c46281e9c0e96854d82e7cb)
  [GROOVY-9997](https://github.com/groovy/groovy-eclipse/commit/07adab7a87f3de25dc2a4999d603842a477abed9)
  [GROOVY-9998](https://github.com/groovy/groovy-eclipse/commit/202b94e2cad118a4f9ef9dddcf5d18b155c593c6)

### Code Formatter

- `expect` checks (Spock)

- `if`, `for` and `while` blocks

### Syntax Highlighting and Type Inferencing

- general property access

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/109513309-93386200-7a6a-11eb-8cbe-95cf56460ce8.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/109172518-7c330080-7748-11eb-9225-9ade5cc555b0.png)

- method with recursive generics

  ![](https://user-images.githubusercontent.com/18193802/103601115-954ccd00-4ece-11eb-9c96-2632d721a023.png)

  Hovering over `comparing` failed to display javadoc due to error in binding key for `static <T, U extends Comparable<? super U>> Comparator<T> comparing(Function<? super T, ? extends U>)`.

- method call with complex argument expression

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/103710343-69872100-4f7a-11eb-86a2-c1a54aef8c04.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/103708741-c7196e80-4f76-11eb-8997-c9c9d2f0ee55.png)

- interface default method with overload(s)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/104853054-f5c30d80-58c3-11eb-8931-168d47702dc6.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/104850693-2dc35400-58b6-11eb-8788-50bbef60816f.png)

- unresolvable type parameter(s)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/106811980-b707b400-6634-11eb-835d-fed320e398ac.png)
  ![](https://user-images.githubusercontent.com/18193802/106811987-bb33d180-6634-11eb-8602-023051c4fc03.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/106785884-89f6d980-6613-11eb-877e-875e24a4138b.png)
  ![](https://user-images.githubusercontent.com/18193802/106785893-8d8a6080-6613-11eb-81eb-953cfa94e23e.png)


## Resolved Issues
- [903](https://github.com/groovy/groovy-eclipse/issues/903): Global AST Transforms from test dependencies should not be applied to main sources
- [1213](https://github.com/groovy/groovy-eclipse/issues/1213): Fix code hover for methods with recursive generics
- [1214](https://github.com/groovy/groovy-eclipse/issues/1214): Fix type inferencing, syntax highlighting and code navigation for method call with complex argument expression
- [1216](https://github.com/groovy/groovy-eclipse/issues/1216): Non-cosmetic failures using @TupleConstructor on nested class
- [1217](https://github.com/groovy/groovy-eclipse/issues/1217): Add support for Eclipse 4.19 (2021-03)
- [1219](https://github.com/groovy/groovy-eclipse/issues/1219): Formatting spock test damages the file
- [1220](https://github.com/groovy/groovy-eclipse/issues/1220): Fix type inferencing and code navigation for interface default method with overload(s)
- [1221](https://github.com/groovy/groovy-eclipse/issues/1221): Formatter ignores indent for if, for, while expressions
- [1226](https://github.com/groovy/groovy-eclipse/issues/1226): Fix type inferencing for method with unresolvable type parameter(s)
- [1230](https://github.com/groovy/groovy-eclipse/issues/1230): Fix type inferencing and syntax highlighting of general property access


## Update Sites
Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.19
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.1.0.v202103311613-e2103-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.19/org.codehaus.groovy-4.1.0.v202103311613-e2103-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103311613-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.18/org.codehaus.groovy-4.1.0.v202103311613-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103311613-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.17/org.codehaus.groovy-4.1.0.v202103311613-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312300-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.16/org.codehaus.groovy-4.1.0.v202103312300-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312300-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.15/org.codehaus.groovy-4.1.0.v202103312300-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312300-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.14/org.codehaus.groovy-4.1.0.v202103312300-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312300-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.13/org.codehaus.groovy-4.1.0.v202103312300-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312200-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.12/org.codehaus.groovy-4.1.0.v202103312200-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312200-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.11/org.codehaus.groovy-4.1.0.v202103312200-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312200-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.10/org.codehaus.groovy-4.1.0.v202103312200-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.1.0.v202103312200-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.1.0/e4.9/org.codehaus.groovy-4.1.0.v202103312200-e1809-RELEASE-updatesite.zip)



# 4.0.0

Greclipse 4.0.0 was released on December 31st 2020.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 4.0a2 *new*
- Groovy 3.0.7
- Groovy 2.5.14

*Note:* Support for Groovy 2.4 has been dropped.

The new antlr4-based Parrot Parser is disabled by default for Groovy 3+.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.18 (2020-12)

### Support for Java 15

As of Eclipse 4.18, [Java 15 is supported](https://www.eclipse.org/eclipse/news/4.17/jdt.php#Java15).  It can be combined with Groovy 3 (or greater).

*Note:* Support for Java 7 (and below) has been dropped.

### Groovy AST Viewer

Toolbar buttons for focusing on part of the tree have been restored.  Linking with the active editor has been fixed.  Labels have been made more consistent.  And "has" methods are now shown like "is" properties.

  ![](https://user-images.githubusercontent.com/18193802/103106172-da345200-45f8-11eb-8d27-53989d6889e8.png)

  ![](https://user-images.githubusercontent.com/18193802/97926382-a5a6c700-1d28-11eb-8d66-318d42cf260b.png)

  ![](https://user-images.githubusercontent.com/18193802/97926756-4ac19f80-1d29-11eb-9bfd-58671a928322.png)

### Compiler Fixes

- backport bug fixes

  [GROOVY-9855](https://github.com/groovy/groovy-eclipse/commit/7ff963816d2e5b577eb84dc2a3bf9566602a20b0)
  [GROOVY-9860](https://github.com/groovy/groovy-eclipse/commit/807f93f94a1254489d138f9c09c9358478c32282)
  [GROOVY-9863](https://github.com/groovy/groovy-eclipse/commit/84aa1def4f06d5b07c675d55e415ebb1fc339da1)
  [GROOVY-9076](https://github.com/groovy/groovy-eclipse/commit/29f00a5c77638f5201241e0089df850b4ffe264c)
  [GROOVY-9373](https://github.com/groovy/groovy-eclipse/commit/6ae52cf684dcb67b2c35428d66409da6f9a7c3cb)
  [GROOVY-9791](https://github.com/groovy/groovy-eclipse/commit/5200dce753ee25410608c8e78656854f0a876a68)
  [GROOVY-6882](https://github.com/groovy/groovy-eclipse/commit/745d01fab4d7a57a2afce573cd7b07dcdb8a1312)
  [GROOVY-6882](https://github.com/groovy/groovy-eclipse/commit/e37db10a4cd0db179545dcc20c6c23e6d6839b58)
  [GROOVY-9825](https://github.com/groovy/groovy-eclipse/commit/6187e12acf4c91283cadac8a92b14bfa36a16a59)
  [GROOVY-9821](https://github.com/groovy/groovy-eclipse/commit/31c63d21edfd3825c9c6138f8526bc7981e696e6)
  [GROOVY-9821](https://github.com/groovy/groovy-eclipse/commit/01a76c6087251c1d43977e3b97b832383b3918a1)
  [GROOVY-9822](https://github.com/groovy/groovy-eclipse/commit/789df425dac715cd5f94eeb3f96ffeae8daabcb5)
  [GROOVY-9816](https://github.com/groovy/groovy-eclipse/commit/568b3ae5be9ecb85c7cf43bb5bd973cb60ea1880)
  [GROOVY-9803](https://github.com/groovy/groovy-eclipse/commit/465f3e0f2e93bb3bddbb39b3e7635b08cde77c49)
  [GROOVY-9799](https://github.com/groovy/groovy-eclipse/commit/c9f17482beb1311da1264bb0a7f64f00be428b8b)
  [GROOVY-9786](https://github.com/groovy/groovy-eclipse/commit/af3c944a0810301a6487d1a2c130941d9ce352af)
  [GROOVY-9771](https://github.com/groovy/groovy-eclipse/commit/116dc8044ddbdd423a70a16325aea5c453df1caf)
  [GROOVY-9763](https://github.com/groovy/groovy-eclipse/commit/632e2bd60de006c401c300820ffbedef6b671564)
  [GROOVY-9762](https://github.com/groovy/groovy-eclipse/commit/9ddae89520d921f900e5c9b27b55a3d84933bbf5)
  [GROOVY-9769](https://github.com/groovy/groovy-eclipse/commit/b141d4e8d3205246d2d05e525b96a9d07e340e70)

- preview features enabled

  When preview features are enabled in the compiler options, expression evaluation works normally -- no incompatible class file version errors -- even when Eclipse is run in JVM without preview features enabled.

- annotation attribute string concat

  ![](https://user-images.githubusercontent.com/18193802/103106519-d8b85900-45fb-11eb-969c-8a28eece5906.png)

- closure expression used as annotation attribute value for `Class<? extends SAMType>`

  ![](https://user-images.githubusercontent.com/18193802/99889276-1569ec80-2c19-11eb-9b41-5e3f43018019.png)

- `@CompileStatic` errors for compare equals and compare to null

  ![](https://user-images.githubusercontent.com/138868/101269224-c3040080-37c0-11eb-83e0-b045ed902565.png)

  ![](https://user-images.githubusercontent.com/138868/101269242-0494ab80-37c1-11eb-9742-eb5524fd462b.png)

### Content Assist

- code hover for type disjunction

  ![](https://user-images.githubusercontent.com/18193802/95516935-acd6f100-0985-11eb-848b-54f193a162d1.png)

- code hover for static method with type parameter(s) in class with type parameter(s)

  ![](https://user-images.githubusercontent.com/18193802/99010177-17dc9000-250f-11eb-9d50-b8d753c6a309.png)

- code hover for single-character identifier at start of script

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/95507319-ddfbf500-0976-11eb-8d16-75302ecb909d.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/95494315-59ec4200-0963-11eb-94d5-a90ea52ea6d4.png)

- invalid method references

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98717619-eae37e00-2352-11eb-9a39-bdf973ebddc7.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98710482-4f99db00-2349-11eb-8db7-193f3271b773.png)

- organize imports for inner class of super class

  ```groovy
  package p
  import p.A.B
  
  abstract class A {
    protected static class B {
    }
  }
  
  class C extends A {
    def m(B b) {
    }
  }
  ```
  Ctrl+Shift+O now removes the spurious import statement.

- Quick Assist "Add Import" (Ctrl+Shift+M) fixed for script outside of project source folder

- Quick Assist "Convert Accessor call to Property read/write" (Ctrl+Shift+,) fixed for script outside of project source folder

### Syntax Highlighting and Type Inferencing

- class that indirectly implements `Map`

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98064442-f0533c80-1e17-11eb-972a-556e9fd100e5.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98046929-b3278400-1df0-11eb-8b04-7f19fa53d7fd.png)

- static reference to extension method

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98873464-1000eb00-243e-11eb-863e-111bf942e7ab.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98719790-cd63e380-2355-11eb-9901-ec954db2670d.png)

- method references as method call arguments

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99310355-875cc300-2820-11eb-80e6-a395f97cd1ab.png)
  ![](https://user-images.githubusercontent.com/18193802/99320349-0fe35f80-2831-11eb-80cf-4356f1113f88.png)
  ![](https://user-images.githubusercontent.com/18193802/100907876-7783e680-3490-11eb-87f9-d802015a457a.png)
  ![](https://user-images.githubusercontent.com/18193802/101220564-8367d800-364b-11eb-8857-e3310b5608d9.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99303288-42339380-2816-11eb-8209-29fc57566d7d.png)
  ![](https://user-images.githubusercontent.com/18193802/98951026-58acb880-24bf-11eb-8ab2-25e07777f204.png)

- expression lambda expression

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99329557-1cbd7e80-2844-11eb-98da-d61af8f246ff.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99320457-4ae59300-2831-11eb-81e3-3da2a1073962.png)

- generic method assignment

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99594941-7e532980-29b9-11eb-9a87-e51a54c52617.png)
  ![](https://user-images.githubusercontent.com/18193802/99586484-6d9cb680-29ad-11eb-8b81-bf06571faec4.png)
  ![](https://user-images.githubusercontent.com/18193802/99612165-ad2dc780-29da-11eb-953b-b846066dd23f.png)
  ![](https://user-images.githubusercontent.com/18193802/100918749-81144b00-349e-11eb-95ca-74e112da3fc8.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99421975-96954c80-28c4-11eb-8b4d-f5107cc5944d.png)
  ![](https://user-images.githubusercontent.com/18193802/99422011-a57bff00-28c4-11eb-8687-7b0ac2cdd386.png)

- switch case closure parameter

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/103107402-8aa75380-4603-11eb-8ed8-3dc632313967.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/103107382-52a01080-4603-11eb-93f6-cee1e43fe213.png)

- `@AutoImplement` code block

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99201508-f084fd80-2770-11eb-8ca6-b31a555d600e.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/99196741-f7514780-2753-11eb-8218-9a78e1ac8d62.png)

- `@BaseScript` references

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98373591-1689ff80-2005-11eb-84ef-8cfd575ae811.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/98373501-f22e2300-2004-11eb-8389-50a2a0299bad.png)


## Resolved Issues
- [1161](https://github.com/groovy/groovy-eclipse/issues/1161): Add support for Eclipse 4.18 (2020-12)
- [1162](https://github.com/groovy/groovy-eclipse/issues/1162): Add support for Java 15
- [1167](https://github.com/groovy/groovy-eclipse/issues/1167): JDK 14 + preview-features not working correctly
- [1169](https://github.com/groovy/groovy-eclipse/issues/1169): Fix code hover for single-character identifier at start of script
- [1170](https://github.com/groovy/groovy-eclipse/issues/1170): Fix code hover for type disjunction
- [1184](https://github.com/groovy/groovy-eclipse/issues/1184): Fix organize imports for inner class of super class
- [1186](https://github.com/groovy/groovy-eclipse/issues/1186): Groovy AST Viewer unlinks from active editor when other views gain focus
- [1187](https://github.com/groovy/groovy-eclipse/issues/1187): Groovy AST Viewer displays inconsistent labels and types
- [1189](https://github.com/groovy/groovy-eclipse/issues/1189): Fix type inferencing for class that indirectly implements Map
- [1190](https://github.com/groovy/groovy-eclipse/issues/1190): Hover help/intellisense broken with @BaseScript
- [1191](https://github.com/groovy/groovy-eclipse/issues/1191): SC: invalid method reference produces NPE
- [1192](https://github.com/groovy/groovy-eclipse/issues/1192): Fix type inferencing, syntax highlighting, code navigation and content assist for static reference to extension method
- [1194](https://github.com/groovy/groovy-eclipse/issues/1194): Fix type inferencing and syntax highlighting for method references as method call arguments
- [1195](https://github.com/groovy/groovy-eclipse/issues/1195): Fix code hover for static method with type parameter(s) in class with type parameter(s)
- [1197](https://github.com/groovy/groovy-eclipse/issues/1197): Fix type inferencing, syntax highlighting and code navigation for AutoImplement code block
- [1198](https://github.com/groovy/groovy-eclipse/issues/1198): Fix type inferencing for expression lambda expression
- [1199](https://github.com/groovy/groovy-eclipse/issues/1199): Fix type inferencing for generic method assignment
- [1200](https://github.com/groovy/groovy-eclipse/issues/1200): Convert accessor call to property name fails for file not on build path
- [1201](https://github.com/groovy/groovy-eclipse/issues/1201): JDT error when closure expression used as annotation attribute value for Class<? extends SAMType>
- [1202](https://github.com/groovy/groovy-eclipse/issues/1202): Provide shading for extra lambda stack frame in debugger
- [1205](https://github.com/groovy/groovy-eclipse/issues/1205): Add support for Groovy 2.5.14
- [1206](https://github.com/groovy/groovy-eclipse/issues/1206): Add support for Groovy 3.0.7
- [1209](https://github.com/groovy/groovy-eclipse/issues/1209): CompileStatic: Spurious errors on equals method shown in eclipse editor and not in Problems
- [1211](https://github.com/groovy/groovy-eclipse/issues/1211): Add support for Groovy 4.0.0-alpha-2
- [1212](https://github.com/groovy/groovy-eclipse/issues/1212): Add import for selection fails for file not on build path


## Update Sites
Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.18
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-4.0.0.v202012311456-e2012-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.18/org.codehaus.groovy-4.0.0.v202012311456-e2012-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311505-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.17/org.codehaus.groovy-4.0.0.v202012311505-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311520-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.16/org.codehaus.groovy-4.0.0.v202012311520-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311536-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.15/org.codehaus.groovy-4.0.0.v202012311536-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311551-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.14/org.codehaus.groovy-4.0.0.v202012311551-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311604-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.13/org.codehaus.groovy-4.0.0.v202012311604-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311622-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.12/org.codehaus.groovy-4.0.0.v202012311622-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311634-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.11/org.codehaus.groovy-4.0.0.v202012311634-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311639-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.10/org.codehaus.groovy-4.0.0.v202012311639-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-4.0.0.v202012311647-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/4.0.0/e4.9/org.codehaus.groovy-4.0.0.v202012311647-e1809-RELEASE-updatesite.zip)



# 3.9.0

Greclipse 3.9.0 was released on September 30th 2020.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 3.0.6
- Groovy 2.5.13
- Groovy 2.4.20

The new Parrot Parser is disabled by default for Groovy 3.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.17 (2020-09)

### Compiler Config

- `CompilerConfiguration#setTargetBytecode(String)` now accepts "5", "6", "7", "8", "9" and "10" properly

- Config Script: optimization option "indy" is no longer overridden by project sensing "indy" from core jar

### Content Assist

- Added parser recovery for incomplete path expression followed by variable declaration

  ``` groovy
  void test() {
    a.b.c.|
    def x = null
  }
  ```

- Improved ordering and de-duplication of category method completion proposals

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/90292063-c99fee00-de46-11ea-8a31-046af76c7fef.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/90286146-df0f1b00-de3a-11ea-9824-36796194f468.png)

- Added proposals and fixed completion for trait super methods

  ![](https://user-images.githubusercontent.com/18193802/90714327-0b78cc00-e26d-11ea-89fb-d3bdfd4659e0.png)

  ![](https://user-images.githubusercontent.com/18193802/90714370-22b7b980-e26d-11ea-8b03-8b54e6bbd37d.png)

### Miscellaneous

- Fixed *Run As > Groovy Script* for script outside of project's classpath

- Improved suport for `Jenkinsfile` (and other Groovy Source types with no file extension)

- Improved Call Hierarchy and Find References support for methods with default arguments

  ![](https://user-images.githubusercontent.com/18193802/96158256-f4ef9980-0ed8-11eb-8c87-75001994ca97.png)

- Added support for setting breakpoints in annotation closure

  ![](https://user-images.githubusercontent.com/18193802/90962463-d12e4b00-e475-11ea-8a9c-73701d87cb7e.png)

- Improved suport for `ASTTest` transform

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/90991932-42532880-e572-11ea-88ee-e457b4263832.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/90964420-fd51c800-e485-11ea-8349-c0f89e04561a.png)

### Syntax Highlighting and Type Inferencing

- field reference with accessor declared in super class (1130)
- super-qualified reference to field (1131)
- outer class member references (1132)
- outer class of parent class references (1133)
- methods with ternary expression arguments (1140)
- private member references from nested closure (1141)
- static import of inner class (1142)
- overloaded extension methods (1143)
- methods that use @DelegatesTo.Target (1147)
- fields, methods and properties of Map-based types (1148)
- final trait methods (1151)
- static trait methods (1152)
- members defined in multiple inherited traits (1158)
- qualified trait super property (1159)
- Object vs Object[] method overloads (1160)
<!--
  Current:<br/>
  ![]()

  Previous:<br/>
  ![]()
-->


## Resolved Issues
- [437](https://github.com/groovy/groovy-eclipse/issues/437): Not formatting files without *.groovy extension
- [760](https://github.com/groovy/groovy-eclipse/issues/760): Code completion does not add necessary qualifier for method implemented by multiple traits
- [794](https://github.com/groovy/groovy-eclipse/issues/794): Default arguments: wrong Call Hiearchy results found for method call in Java class
- [1129](https://github.com/groovy/groovy-eclipse/issues/1129): Autocomplete / proposals incorrect when followed by variable declaration
- [1130](https://github.com/groovy/groovy-eclipse/issues/1130): Fix type inferencing, syntax highlighting and code navigation for field reference with accessor declared in super class
- [1131](https://github.com/groovy/groovy-eclipse/issues/1131): Fix type inferencing, syntax highlighting and code navigation for super-qualified reference to field
- [1132](https://github.com/groovy/groovy-eclipse/issues/1132): Fix type inferencing, syntax highlighting and code navigation for outer class member references
- [1133](https://github.com/groovy/groovy-eclipse/issues/1133): Fix type inferencing, syntax highlighting and code navigation for outer class of parent class references
- [1136](https://github.com/groovy/groovy-eclipse/issues/1136): Config Script: explicit "indy" setting is overridden by project sensing "indy" from core jar
- [1139](https://github.com/groovy/groovy-eclipse/issues/1139): Add support for Eclipse 4.17 (2020-09)
- [1140](https://github.com/groovy/groovy-eclipse/issues/1140): Fix type inferencing, syntax highlighting and code navigation for methods with ternary expression arguments
- [1141](https://github.com/groovy/groovy-eclipse/issues/1141): Fix type inferencing and syntax highlighting for private member references from nested closure
- [1142](https://github.com/groovy/groovy-eclipse/issues/1142): Fix type inferencing, syntax highlighting and code navigation for static import of inner class
- [1143](https://github.com/groovy/groovy-eclipse/issues/1143): Fix type inferencing for overloaded extension methods
- [1144](https://github.com/groovy/groovy-eclipse/issues/1144): Add support for Groovy 2.4.20
- [1145](https://github.com/groovy/groovy-eclipse/issues/1145): Add support for Groovy 2.5.13
- [1146](https://github.com/groovy/groovy-eclipse/issues/1146): Add support for Groovy 3.0.5
- [1147](https://github.com/groovy/groovy-eclipse/issues/1147): Fix type inferencing, syntax highlighting and code navigation for methods that use @DelegatesTo.Target
- [1148](https://github.com/groovy/groovy-eclipse/issues/1148): Fix type inferencing, syntax highlighting and code navigation for fields, methods and properties of Map-based types
- [1151](https://github.com/groovy/groovy-eclipse/issues/1151): Fix support for final trait methods
- [1152](https://github.com/groovy/groovy-eclipse/issues/1152): Fix support for static trait methods
- [1153](https://github.com/groovy/groovy-eclipse/issues/1153): Improve ordering and de-duplication of category method completion proposals
- [1154](https://github.com/groovy/groovy-eclipse/issues/1154): Cannot set breakpoints within annotation closure body
- [1155](https://github.com/groovy/groovy-eclipse/issues/1155): ASTTest transform produces improper compiler error
- [1158](https://github.com/groovy/groovy-eclipse/issues/1158): Fix type inferencing, syntax highlighting and code navigation for members defined in multiple inherited traits
- [1159](https://github.com/groovy/groovy-eclipse/issues/1159): Fix syntax highlighting and code navigation for qualified trait super property
- [1160](https://github.com/groovy/groovy-eclipse/issues/1160): Fix type inferencing and code navigation for Object vs Object[] method overloads
- [1163](https://github.com/groovy/groovy-eclipse/issues/1163): Run As > Groovy Script fails when script is not part of project classpath
- [1166](https://github.com/groovy/groovy-eclipse/issues/1166): Add support for Groovy 3.0.6


## Update Sites
Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.17
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-3.9.0.v202009301344-e2009-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.17/org.codehaus.groovy-3.9.0.v202009301344-e2009-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301404-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.16/org.codehaus.groovy-3.9.0.v202009301404-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301418-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.15/org.codehaus.groovy-3.9.0.v202009301418-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301430-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.14/org.codehaus.groovy-3.9.0.v202009301430-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301450-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.13/org.codehaus.groovy-3.9.0.v202009301450-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301500-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.12/org.codehaus.groovy-3.9.0.v202009301500-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301514-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.11/org.codehaus.groovy-3.9.0.v202009301514-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301524-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.10/org.codehaus.groovy-3.9.0.v202009301524-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.9.0.v202009301529-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.9.0/e4.9/org.codehaus.groovy-3.9.0.v202009301529-e1809-RELEASE-updatesite.zip)


# 3.8.0

Greclipse 3.8.0 was released on June 30th 2020.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 3.0.4
- Groovy 2.5.12

The new Parrot Parser is disabled by default for Groovy 3.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.16 (2020-06)

### Support for Java 14

As of Eclipse 4.16, [Java 14 is supported](https://www.eclipse.org/eclipse/news/4.16/jdt.php#Java14) within the IDE.  It can be combined with Groovy 2.5 (or greater).

### Content Assist

- Code select disabled for method reference

  ![](https://user-images.githubusercontent.com/18193802/81432384-71ab6a00-9128-11ea-92eb-eae041ebc47e.png)

- Code navigation for overloaded constructors and methods has been improved, especially for generics and varargs

- Support for asynchronous computation of content assist proposals has been enabled

  ![](https://user-images.githubusercontent.com/7923164/83662123-6896a700-a5c7-11ea-8370-2bbe8493cfd3.png)
  <br/>This warning is no more; the checkbox will work as intended

- Option "Place trailing closure arguments after closing parenthesis" is not considered when typing `{` after comma or colon

### Quick Assist and Quick Fix

- Add import on selection fixed for nearly empty scripts

- Change modifier to final quick assist should not be proposed for Groovy script

  ![](https://user-images.githubusercontent.com/18193802/77773581-cd59e200-7017-11ea-8c76-3a4e3f950791.png)

- Quick Assist "Replace method call with property expression" now works on static method call

- Save action "Remove unnecessary semicolons" no longer removes `;` followed by `(`, `{` or `[`

### Searching and Refactoring

- Improve results for Find References and Call Hierarchy with constructor overloading

- Spurious matches for accessor methods removed when finding declarations for property

- Rename includes and can be started from implicit-this property reference within closure

### Syntax Highlighting and Type Inferencing

- extension methods that override Object methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/78846674-22abd100-79d2-11ea-8bc4-23577dd090e9.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/78834118-aefacb80-79b3-11ea-9d75-1fc3c7d3648c.png)

- primitive array does not match Object[] or T[] parameter

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/78859125-0d479e80-79f4-11ea-9acd-aa19da83da7d.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/78858007-bb514980-79f0-11ea-803e-d9ebc67cf1fa.png)

- dynamic field or property assigned in constructor or initialization method

  ![](https://user-images.githubusercontent.com/18193802/79143361-b8ed4780-7d82-11ea-9d94-ec787dabb7aa.png)
  <br/>
  ![](https://user-images.githubusercontent.com/18193802/79591928-d67e2200-809e-11ea-8339-29eb94b30e03.png)

- dynamic variable set within if/else blocks or switch cases

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/80171933-46b20980-85b1-11ea-9ba6-f85176a006b7.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/79290092-c7c22000-7e90-11ea-99ae-66fe59acf2ce.png)

- parameters of closure constructor arguments

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/79936471-36692580-841d-11ea-80a5-5608c31c0406.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/79918052-4b2fc400-83f1-11ea-9701-45dbb9b43f6f.png)

- parameters of closure static method arguments

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/79995930-76f88b80-847d-11ea-87aa-55948131e7ee.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/79979056-87513c00-8466-11ea-8e7d-4b678746e9ff.png)

- method call with static method call argument

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/83366177-18270b80-a373-11ea-91b1-02ddf2112e31.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/83363607-523ae200-a360-11ea-8a8f-349bed6aa65a.png)

- enum constant private methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/85992764-f5603500-b9ba-11ea-864d-0179764c97de.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/85992557-aadeb880-b9ba-11ea-8a20-4eb1873cd03c.png)

- `x.class == Type` or `x in Type` (like `x instanceof Type`)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/81214671-cbcbf400-8f9d-11ea-8234-dcef5d5ffbbd.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/80262947-ad3c3380-8654-11ea-930a-b64eb7758fe7.png)

- `&&` followed by `instanceof`

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/84820479-53fed980-afdf-11ea-878f-06617324849e.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/83660237-33b82f00-a58a-11ea-81af-27dcc4c14a62.png)

- SAM-type parameter to array return type (ex: `Stream#toArray(IntFunction)`)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/82352162-32e8a000-99c3-11ea-94a8-d5c488784deb.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/81432843-3eb5a600-9129-11ea-9fd3-44149387a458.png)

- class argument that does not match functional interface parameter

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/82476099-26cc1380-9a93-11ea-80f7-4e57c2616325.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/81433247-e0d58e00-9129-11ea-80ce-226e18e1dfd9.png)

- trait property references

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/82124596-b5742400-9765-11ea-914d-dfaa6ea1447c.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/82122161-85be1f80-9757-11ea-902f-570d1194e426.png)

- type of unknown property

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/80512692-7e1f0e00-8943-11ea-8fa4-7aef7e88fe62.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/80496756-3c846800-892f-11ea-8f84-468ef8457dcc.png)

- dynamic variable used in method call expression

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/82759944-02837600-9db6-11ea-9bcd-c0b22efde34b.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/82759232-a6b6ee00-9db1-11ea-9866-dbf094d92537.png)

- script fields set within closure

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/84717987-1f3a4600-af3d-11ea-8095-73b2e8144ea9.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/84713646-1c395880-af31-11ea-849c-3fb560a3ba81.png)

- ternary expression with closure expressions

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/83363129-a6dc5e00-a35c-11ea-85b4-3954480f3a54.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/83361022-2d883f80-a34b-11ea-845e-a1a109512944.png)

### DSLD

 - Added support for read-only property contributions

  ```groovy
  contribute(currentType(annos: annotatedBy(Singleton))) {
    AnnotationNode node = annos[0]
    String propertyName = node.getMember('property')?.text ?: 'instance'
    property name: propertyName, type: currentType, isStatic: true, readOnly: true
  }
  ```

 - Script fields and variables can be used within contribution block

  ```groovy
  NAME = 'bar'
  contribute(currentType('Foo')) {
    property name:NAME
  }
  ```


## Resolved Issues
- [1061](https://github.com/groovy/groovy-eclipse/issues/1061): Add support for Java 14
- [1069](https://github.com/groovy/groovy-eclipse/issues/1069): Change modifier to final quick assist should not be proposed for Groovy script
- [1072](https://github.com/groovy/groovy-eclipse/issues/1072): Add support for Groovy 2.5.11
- [1073](https://github.com/groovy/groovy-eclipse/issues/1073): Add support for Groovy 3.0.3
- [1074](https://github.com/groovy/groovy-eclipse/issues/1074): Indexing fails when config script adds static import of field or method
- [1075](https://github.com/groovy/groovy-eclipse/issues/1075): Add support for Eclipse 4.16 (2020-06)
- [1076](https://github.com/groovy/groovy-eclipse/issues/1076): Fix type inferencing, syntax highlighting and code navigation for extension methods that override Object methods
- [1077](https://github.com/groovy/groovy-eclipse/issues/1077): Primitive array should not match Object[] or T[] parameter
- [1079](https://github.com/groovy/groovy-eclipse/issues/1079): Quick Assist "Replace method call with property expression" does not work on static method call expr
- [1080](https://github.com/groovy/groovy-eclipse/issues/1080): Extend type inferencing of dynamic field or property assigned in constructor or initialization method
- [1086](https://github.com/groovy/groovy-eclipse/issues/1086): Fix type inferencing and syntax highlighting for dynamic variable set within if and else blocks
- [1087](https://github.com/groovy/groovy-eclipse/issues/1087): Error message when building a Groovy project or changing a Groovy source in it
- [1089](https://github.com/groovy/groovy-eclipse/issues/1089): Find declarations on Groovy property results in spurious matches for accessor methods
- [1090](https://github.com/groovy/groovy-eclipse/issues/1090): Wrong result in "Search for references" and "Call Hierarchy" with constructor overloading
- [1091](https://github.com/groovy/groovy-eclipse/issues/1091): Property reference in with { } closure not renamed
- [1092](https://github.com/groovy/groovy-eclipse/issues/1092): Cannot start refactoring from within with { } closure
- [1093](https://github.com/groovy/groovy-eclipse/issues/1093): Option "Place trailing closure arguments after closing parenthesis" should not apply to constructor calls
- [1095](https://github.com/groovy/groovy-eclipse/issues/1095): Fix type inferencing and syntax highlighting for parameters of closure constructor arguments
- [1096](https://github.com/groovy/groovy-eclipse/issues/1096): Fix type inferencing and syntax highlighting for parameters of closure static method arguments
- [1099](https://github.com/groovy/groovy-eclipse/issues/1099): StackOverflowError when placing a "static" keyword
- [1100](https://github.com/groovy/groovy-eclipse/issues/1100): Unrecognized method call with @CompileDynamic
- [1101](https://github.com/groovy/groovy-eclipse/issues/1101): Enhance type inferencing and syntax highlighting for x.class == Type (like x instanceof Type)
- [1103](https://github.com/groovy/groovy-eclipse/issues/1103): Wrong navigation for constructor call
- [1105](https://github.com/groovy/groovy-eclipse/issues/1105): Fix type inferencing for unknown property
- [1109](https://github.com/groovy/groovy-eclipse/issues/1109): Fix code select for method reference
- [1110](https://github.com/groovy/groovy-eclipse/issues/1110): Fix type inferencing for Stream#toArray(IntFunction)
- [1111](https://github.com/groovy/groovy-eclipse/issues/1111): Fix type inferencing for class argument that does not match functional interface parameter
- [1113](https://github.com/groovy/groovy-eclipse/issues/1113): Fix type inferencing, syntax highlighting and code navigation for trait property references
- [1114](https://github.com/groovy/groovy-eclipse/issues/1114): Add support for Groovy 2.5.12
- [1115](https://github.com/groovy/groovy-eclipse/issues/1115): Add support for Groovy 3.0.4
- [1117](https://github.com/groovy/groovy-eclipse/issues/1117): Fix syntax highlighting for dynamic variable used in method call expression
- [1118](https://github.com/groovy/groovy-eclipse/issues/1118): DSLD: fix support for script fields and variables
- [1120](https://github.com/groovy/groovy-eclipse/issues/1120): Fix type inferencing and syntax highlighting for ternary expression with closure expressions
- [1121](https://github.com/groovy/groovy-eclipse/issues/1121): Fix type inferencing and syntax highlighting for method call with static method call argument
- [1122](https://github.com/groovy/groovy-eclipse/issues/1122): Fix type inferencing and syntax highlighting for && followed by instanceof
- [1123](https://github.com/groovy/groovy-eclipse/issues/1123): Support asynchronous computation of content assist proposals
- [1124](https://github.com/groovy/groovy-eclipse/issues/1124): Remove semicolons save action fails to identify necessary semicolon before closure expression
- [1126](https://github.com/groovy/groovy-eclipse/issues/1126): DSLD: add support for read-only property contributions
- [1127](https://github.com/groovy/groovy-eclipse/issues/1127): Fix type inferencing, syntax highlighting and code navigation for script fields written within closure
- [1128](https://github.com/groovy/groovy-eclipse/issues/1128): Add import on selection does nothing for very sparse scripts


## Update Sites
Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.16
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-3.8.0.v202006301451-e2006-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.16/org.codehaus.groovy-3.8.0.v202006301451-e2006-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.8.0.v202006301444-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.15/org.codehaus.groovy-3.8.0.v202006301444-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.8.0.v202006301437-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.14/org.codehaus.groovy-3.8.0.v202006301437-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.8.0.v202006301431-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.13/org.codehaus.groovy-3.8.0.v202006301431-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.8.0.v202006301425-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.12/org.codehaus.groovy-3.8.0.v202006301425-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.8.0.v202006301415-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.11/org.codehaus.groovy-3.8.0.v202006301415-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.8.0.v202006301407-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.10/org.codehaus.groovy-3.8.0.v202006301407-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.8.0.v202006301333-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.8.0/e4.9/org.codehaus.groovy-3.8.0.v202006301333-e1809-RELEASE-updatesite.zip)


# 3.7.0

Greclipse 3.7.0 was released on March 31st 2020.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 3.0.2
- Groovy 2.5.10
- Groovy 2.4.19

The new Parrot Parser is disabled by default in Groovy 3.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4()`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.15 (2020-03)

### Groovy Editor

- Added parse error for invisible (control/format) characters

  ![](https://user-images.githubusercontent.com/18193802/76793341-e13d5280-6792-11ea-8efe-2c2542862539.png)

- Fixed display of inaccessible type, unresolved indirect reference, and missing requires transitive errors

  ![](https://user-images.githubusercontent.com/18193802/77828430-5c82fa80-70e9-11ea-9b22-8fab1ab570d5.png)

- Fixed unit of record during batch compilation -- previously, the first source unit in a compilation unit would be listed as the origin of errors for `@AutoFinal` and similar.

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/71936141-3abf4a80-316e-11ea-94d5-b152088b3b62.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/71926375-c7f7a480-3158-11ea-9085-c05a8958890b.png)

- Fixed "this" expression checking which caused false STC error for direct call on closure member

  ```groovy
  @groovy.transform.TypeChecked
  class C {
    Closure action
    void test() {
      action() // [Static type checking] - Cannot find matching method C#action().
    }
  }
  ```

- Disabled legacy annotation collector search when requesting proposals for '@' to prevent content assist timeout

- Fixed rename of getter/setter but not property or setter/getter for compound assignment (+=, ++, etc.)

- Fixed search accuracy for references to static methods w/o overloads in static imports

- Fixed retention of imports after Organize Imports clean-up for bean-style use of static import method

  ```groovy
  import static p.Q.getBadName as getGoodName
  import static p.Q.getFineName
  def one = goodName
  def two = fineName
  ```

  Also works for *isser* and *setter* variations.

- Fixed resolution of Groovy Property during annotation-based null analysis to prevent false errors in the Java Editor

- Fixed handling of groovy source file in non-Groovy project to allow syntax coloring and prevent error logging

  ![](https://user-images.githubusercontent.com/18193802/75373581-2f47f000-5890-11ea-8376-d5340cce38f2.png)

- Fixed concurrency issues with DSLD Refresh job to prevent error logging and unresponsive editor

### Groovy Launches

- Added support for Coverage As > Groovy Script

  ![](https://user-images.githubusercontent.com/18193802/74887629-0cbe5000-5341-11ea-8d63-5abeba5dac08.png)

  ![](https://user-images.githubusercontent.com/18193802/74887921-fbc20e80-5341-11ea-94ee-96b9d2d0c02b.png)

- Fixed source lookup for Debug As > Groovy Script

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/74876072-eee4f100-5328-11ea-9cf8-5c12e0835e3d.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/74875396-c9a3b300-5327-11ea-8206-ab6ea1e70de1.png)

- Fixed dependency bootstrapping for Run As > Groovy Console/Shell

  *Run As > Groovy Console* and *Run As > Groovy Shell* can now be used without the need to provide any extra jars.

  ![](https://user-images.githubusercontent.com/18193802/57951813-d7b43700-78b0-11e9-89b4-41ddd005a7d9.png)

### Quick Assist and Quick Fix

- Quick Fixes for adding unimplemented methods to a type, adding Groovy Libraries to a project, and switching a Java source to Groovy have been restored

- Quick Assist "Assign statement to new local variable" no longer proposed for package and import statements

- Quick Fix "Add Groovy Libraries to classpath" includes *module=true* attribute if project is modular

- Quick Fix "Add 'requires *module.name*' to module-info.java" proposed for inaccessible type markers

### Syntax Highlighting and Type Inferencing

- closure argument to overloaded method with SAM type

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/75627933-31fd5a80-5b9a-11ea-97b3-04d4bab07785.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/75627878-aa175080-5b99-11ea-91df-7a428acb3833.png)

- method pointer or reference to "new" (Groovy 3)

  ![](https://user-images.githubusercontent.com/18193802/76635896-29037600-6516-11ea-90be-5deb98613aef.png)

- boolean category methods

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/73701037-da102880-46ad-11ea-875a-292921ad6c72.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/73700902-800f6300-46ad-11ea-946a-cd23b83c2106.png)

- switch with class cases

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/76147968-4b554980-6067-11ea-9dbe-e95d3bf74725.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/76147889-9589fb00-6066-11ea-9fe7-45373900ee8f.png)

- STC: !instanceof flow type

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/77831528-b5f52480-70fd-11ea-935e-118b4af22ec4.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/77831499-87774980-70fd-11ea-9f6c-fbeedfab6452.png)

- fully-qualified types in catch parameters and instanceof expressions

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/75374462-f3158f00-5891-11ea-8607-2f078f7074a3.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/75360906-12092680-587c-11ea-98f4-6259b66e1688.png)

- method call with named arguments of overloaded method

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/74969605-7b9fb580-53e2-11ea-8e31-44bc1513e405.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/74958817-227a5680-53cf-11ea-8c79-a38a716e1aa2.png)

- read/write property access (i.e. +=, ++, etc.)

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/72021820-9522de80-3234-11ea-95c5-b2b6dbb47b00.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/71595760-8fc1e780-2b02-11ea-8074-d51010ed947d.png)

- bean-style use of setter with non-void return type

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/73695919-b8f50b00-46a0-11ea-81f1-278594157eb5.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/73678812-c7cac600-467e-11ea-8fdf-2766f3af00c9.png)

- single-character bean-style reference to static import method

  Current:<br/>
  ![](https://user-images.githubusercontent.com/18193802/78140719-103d0080-73f0-11ea-87c5-7625cc4000a8.png)

  Previous:<br/>
  ![](https://user-images.githubusercontent.com/18193802/72282768-f49d3780-3602-11ea-9e1b-3891ff2c158e.png)


## Resolved Issues
- [890](https://github.com/groovy/groovy-eclipse/issues/890): Run As Groovy Console/Shell does not bootstrap its dependencies
- [994](https://github.com/groovy/groovy-eclipse/issues/994): Content assist times out
- [1001](https://github.com/groovy/groovy-eclipse/issues/1001): Parse error with shift operator in static field
- [1007](https://github.com/groovy/groovy-eclipse/issues/1007): Add support for Eclipse 4.15
- [1008](https://github.com/groovy/groovy-eclipse/issues/1008): Add support for Groovy 3.0rc3
- [1009](https://github.com/groovy/groovy-eclipse/issues/1009): Add support for Groovy 2.5.9
- [1010](https://github.com/groovy/groovy-eclipse/issues/1010): Add support for Groovy 2.4.18
- [1014](https://github.com/groovy/groovy-eclipse/issues/1014): Rename of getter/setter but not property or setter/getter can cause error for +=, ++, etc.
- [1015](https://github.com/groovy/groovy-eclipse/issues/1015): Fix type inferencing and syntax highlighting for read/write property access (i.e. +=, ++, etc.)
- [1016](https://github.com/groovy/groovy-eclipse/issues/1016): ConcurrentModificationException when refreshing DSLD scripts
- [1017](https://github.com/groovy/groovy-eclipse/issues/1017): STC: direct call on closure member indicated as error
- [1018](https://github.com/groovy/groovy-eclipse/issues/1018): Compiler errors recorded against incorrect source unit (first in compilation unit)
- [1019](https://github.com/groovy/groovy-eclipse/issues/1019): Search for static method w/o overloads should be exact match in static import
- [1020](https://github.com/groovy/groovy-eclipse/issues/1020): Fix code hover for bean-style reference to static import method
- [1022](https://github.com/groovy/groovy-eclipse/issues/1022): NPE in CompilerConfiguration
- [1024](https://github.com/groovy/groovy-eclipse/issues/1024): Fix type inferencing for method call with named arguments of overloaded method
- [1025](https://github.com/groovy/groovy-eclipse/issues/1025): Fix type inferencing and syntax highlighting for bean-style use of setter with non-void return type
- [1027](https://github.com/groovy/groovy-eclipse/issues/1027): Fix type inferencing and syntax highlighting for boolean category methods
- [1028](https://github.com/groovy/groovy-eclipse/issues/1028): Invalid Groovy compiler level: null when running eclipse plugin
- [1029](https://github.com/groovy/groovy-eclipse/issues/1029): Add support for Groovy 3.0.0
- [1030](https://github.com/groovy/groovy-eclipse/issues/1030): Add support for Groovy 3.0.1
- [1033](https://github.com/groovy/groovy-eclipse/issues/1033): Fix source lookup for Run As > Groovy Script
- [1034](https://github.com/groovy/groovy-eclipse/issues/1034): Add support for Coverage As > Groovy Script
- [1039](https://github.com/groovy/groovy-eclipse/issues/1039): Enabling annotation based null analysis on the project brings a wrong compiler error in editor for a Java class
- [1041](https://github.com/groovy/groovy-eclipse/issues/1041): Java Model Exception in error log
- [1042](https://github.com/groovy/groovy-eclipse/issues/1042): Fix syntax highlighting for fully-qualified types in catch parameters and instanceof expressions
- [1047](https://github.com/groovy/groovy-eclipse/issues/1047): Fix type inferencing for closure argument to overloaded method with SAM type
- [1048](https://github.com/groovy/groovy-eclipse/issues/1048): Fix type inferencing and syntax highlighting for method reference/pointer to "new"
- [1051](https://github.com/groovy/groovy-eclipse/issues/1051): Add support for Groovy 2.4.19
- [1055](https://github.com/groovy/groovy-eclipse/issues/1055): Add support for Groovy 2.5.10
- [1056](https://github.com/groovy/groovy-eclipse/issues/1056): Fix type inferencing and syntax highlighting for switch with class cases
- [1057](https://github.com/groovy/groovy-eclipse/issues/1057): Add support for Groovy 3.0.2
- [1058](https://github.com/groovy/groovy-eclipse/issues/1058): Quick Fix proposals missing for unimplemented abstract methods and other errors
- [1059](https://github.com/groovy/groovy-eclipse/issues/1059): Add quick fix(es) for modular project classpath/modulepath problems
- [1060](https://github.com/groovy/groovy-eclipse/issues/1060): Invisible unicode characters in source file do not raise any errors
- [1064](https://github.com/groovy/groovy-eclipse/issues/1064): Build Path > Add Libraries... > Groovy Runtime Libraries fails with duplicate entry error
- [1065](https://github.com/groovy/groovy-eclipse/issues/1065): Fix organize imports for static import alias used in bean-style reference
- [1066](https://github.com/groovy/groovy-eclipse/issues/1066): (apparent) Deadlock caused by RefreshDSLDJob
- [1068](https://github.com/groovy/groovy-eclipse/issues/1068): Assign statement to variable quick assist should not be proposed for package and import statements


## Update Sites
Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.15
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-3.7.0.v202003311247-e2003-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.15/org.codehaus.groovy-3.7.0.v202003311247-e2003-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.7.0.v202003311305-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.14/org.codehaus.groovy-3.7.0.v202003311305-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.7.0.v202003311308-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.13/org.codehaus.groovy-3.7.0.v202003311308-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.7.0.v202003311314-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.12/org.codehaus.groovy-3.7.0.v202003311314-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.7.0.v202003311319-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.11/org.codehaus.groovy-3.7.0.v202003311319-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.7.0.v202003311329-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.10/org.codehaus.groovy-3.7.0.v202003311329-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.7.0.v202003311333-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.7.0/e4.9/org.codehaus.groovy-3.7.0.v202003311333-e1809-RELEASE-updatesite.zip)


# 3.6.0

Greclipse 3.6.0 was released on December 31st 2019.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 3.0rc2

The new Parrot Parser is disabled by default in Groovy 3.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4(configuration)`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.14 (2019-12) [![](https://user-images.githubusercontent.com/18193802/69887782-476a9c00-12ae-11ea-811f-6b3df90681d6.png)](https://www.eclipse.org/eclipse/news/4.14/platform.php#show-markers-as-code-minings)

*Note:* Support for Eclipse 4.8 (Photon) has been dropped.

### Support for Java 13

As of Eclipse 4.14, [Java 13 is supported](https://www.eclipse.org/eclipse/news/4.14/jdt.php#Java_13) within the IDE.  It can be combined with Groovy 2.5 (or greater).

### Content Assist

- additional extension methods (DGMs)

  ![](https://user-images.githubusercontent.com/18193802/70738353-1ccf0900-1cda-11ea-879b-c67a3d948668.png)
  ![](https://user-images.githubusercontent.com/18193802/70749860-d3d77e80-1cf2-11ea-9455-52922ce67b83.png)
  ![](https://user-images.githubusercontent.com/18193802/70749868-d89c3280-1cf2-11ea-84e2-dbbd8808f969.png)
  ![](https://user-images.githubusercontent.com/18193802/70749872-db972300-1cf2-11ea-972d-c34c4592875f.png)

- annotation attribute class literal and property expressions

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/66768964-7e5d2d80-ee79-11e9-820b-02bbe29e64d8.png) | ![](https://user-images.githubusercontent.com/18193802/66777238-18c76c00-ee8e-11e9-8306-28020434b820.png)
![](https://user-images.githubusercontent.com/18193802/67023112-e608b800-f0c7-11e9-93f2-047beabf43fb.png) | ![](https://user-images.githubusercontent.com/18193802/67026214-f40d0780-f0cc-11e9-9a01-e8245d1dd39c.png)

- invalid implicit-this private method call

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/70355979-f96b1080-1838-11ea-80e1-98c430d08625.png) | ![](https://user-images.githubusercontent.com/18193802/70360840-41903000-1845-11ea-8b1e-e6bba89b576e.png)

### Call Hierarchy and Find References

- pseudo-property references to accessor method

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/68500767-1bfe0f80-0222-11ea-9bf5-d8c08f667391.png) | ![](https://user-images.githubusercontent.com/18193802/68505026-f0802280-022b-11ea-8f90-eb8bb284d8d7.png)
![](https://user-images.githubusercontent.com/18193802/68500709-f7099c80-0221-11ea-9764-f44dbec64439.png) | ![](https://user-images.githubusercontent.com/18193802/68505039-f544d680-022b-11ea-832d-393dcd108184.png)

### Type Inferencing and Syntax Highlighting

- meta-annotation attributes

  ![](https://user-images.githubusercontent.com/18193802/70072981-ad606780-15bd-11ea-90c5-c9573333f2e3.png)

- `@DelegatesTo(type="")` that references static inner class

  ![](https://user-images.githubusercontent.com/18193802/66075463-4b35a880-e521-11e9-801b-83cb13e70969.png)

- interface default methods

  ![](https://user-images.githubusercontent.com/18193802/66256627-70aaf800-e755-11e9-9222-a3ea3e9f9eac.png)

- method overloads with unqualified inner types

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/67235939-c944eb00-f40d-11e9-9f07-531122876740.png) | ![](https://user-images.githubusercontent.com/18193802/67248836-3fa41600-f42b-11e9-9015-b2b36478f9b2.png)

- instanceof followed by &&

  ![](https://user-images.githubusercontent.com/18193802/67438354-da7e2b00-f5b8-11e9-9c21-91af28832d28.png)
  ![](https://user-images.githubusercontent.com/18193802/67508070-e835be00-f655-11e9-9e43-cbb8e4f795d8.png)

- !instanceof

  ![](https://user-images.githubusercontent.com/18193802/67513206-00123f80-f660-11e9-8778-4bd591b0c5ff.png)
  ![](https://user-images.githubusercontent.com/18193802/67519627-d01d6900-f66c-11e9-8a61-cdfb448b355d.png)

- multi-assign of number wrapper type

  ![](https://user-images.githubusercontent.com/18193802/68552987-e48a9100-03e2-11ea-9a6c-033c5defeab6.png)
  ![](https://user-images.githubusercontent.com/18193802/68555164-e60f8580-03f1-11ea-96fc-7093dfaf8fec.png)

- abstract reference to static method

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/69497047-3da3fb80-0e9e-11ea-9d58-394d609b718f.png) | ![](https://user-images.githubusercontent.com/18193802/69498496-2ec54500-0eae-11ea-93e5-12d95c6cd30f.png)
![](https://user-images.githubusercontent.com/18193802/69497050-4563a000-0e9e-11ea-8e45-e46bc61c0d39.png) | ![](https://user-images.githubusercontent.com/18193802/69498498-32f16280-0eae-11ea-8112-26162fcd1314.png)

- DSLD constructor contributions

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/69809014-7699e400-11ae-11ea-9641-f3dfc3ea576e.png) | ![](https://user-images.githubusercontent.com/18193802/69809307-20797080-11af-11ea-9468-822bda0d6c34.png)

- super field direct access

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/69829436-8f71bc00-11e5-11ea-8e2a-5ac3ecb04d9f.png) | ![](https://user-images.githubusercontent.com/18193802/69830499-ad8deb00-11ea-11ea-9aa4-20c1516115b8.png)

- spread, spread map and multi-assignment expressions

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/70166898-3f827180-168b-11ea-8160-0d2dd0dab2a7.png) | ![](https://user-images.githubusercontent.com/18193802/70189135-0b717580-16b8-11ea-9bae-3a88847f2b13.png)

- lambdas with variable expression for parameter list

  ![](https://user-images.githubusercontent.com/18193802/70647296-415daf00-1c0e-11ea-8598-3dee832b1833.png)
  ![](https://user-images.githubusercontent.com/18193802/70648664-30626d00-1c11-11ea-8d88-950186e04cf0.png)
  ![](https://user-images.githubusercontent.com/18193802/70734709-5ac82f00-1cd2-11ea-8d0d-02ce6f415316.png)
  ![](https://user-images.githubusercontent.com/18193802/71564924-11b40100-2a6e-11ea-9830-85a4385dcaa4.png)

- compiler-supplied enum methods

  ![](https://user-images.githubusercontent.com/18193802/70746815-2cefe400-1cec-11ea-91b8-e557fdab5980.png)
  ![](https://user-images.githubusercontent.com/18193802/70752350-0d5eb880-1cf8-11ea-8183-da634ec666ac.png)
  ![](https://user-images.githubusercontent.com/18193802/70759409-eb6f3100-1d0b-11ea-8e0c-656ec4f88c79.png)


## Resolved Issues
- [959](https://github.com/groovy/groovy-eclipse/issues/959): Fix type inferencing and syntax highlighting for meta-annotation attributes
- [963](https://github.com/groovy/groovy-eclipse/issues/963): Add support for Java 13
- [964](https://github.com/groovy/groovy-eclipse/issues/964): Add support for Eclipse 4.14
- [966](https://github.com/groovy/groovy-eclipse/issues/966): Fix type inferencing for @DelegatesTo(type="") that references static inner class
- [967](https://github.com/groovy/groovy-eclipse/issues/967): Fix type inferencing and syntax highlighting for interface default methods
- [970](https://github.com/groovy/groovy-eclipse/issues/970): NullPointerException in RefreshDSLDJob
- [971](https://github.com/groovy/groovy-eclipse/issues/971): Fix error range for annotation attribute class literal and property expressions
- [972](https://github.com/groovy/groovy-eclipse/issues/972): Mark groovy-eclipse-compiler mojos threadsafe
- [974](https://github.com/groovy/groovy-eclipse/issues/974): Inner class of super class is not resolving without qualifier
- [975](https://github.com/groovy/groovy-eclipse/issues/975): Fix type inferencing and syntax highlighting for method overloads with unqualified inner types
- [976](https://github.com/groovy/groovy-eclipse/issues/976): Syntax highlight is broken after accessing field in grails config
- [977](https://github.com/groovy/groovy-eclipse/issues/977): Fix type inferencing and syntax highlighting for instanceof followed by &&
- [978](https://github.com/groovy/groovy-eclipse/issues/978): Improve flow typing support for !instanceof
- [979](https://github.com/groovy/groovy-eclipse/issues/979): Add support for Groovy 3.0rc1
- [981](https://github.com/groovy/groovy-eclipse/issues/981): Unable to switch groovy compiler version. Error in the UI (red elements)
- [985](https://github.com/groovy/groovy-eclipse/issues/985): Stack overflow for set super.property within getter override under @CompileStatic
- [986](https://github.com/groovy/groovy-eclipse/issues/986): SC: Mark Occurrences misses property-style access to accessor method
- [987](https://github.com/groovy/groovy-eclipse/issues/987): testCompile using groovy-eclipse-compiler fails with error about --patch-modules
- [988](https://github.com/groovy/groovy-eclipse/issues/988): Call Hierarchy and Find References missing pseudo-property references to accessor method
- [990](https://github.com/groovy/groovy-eclipse/issues/990): Fix type inferencing and syntax highlighting for multi-assign of number wrapper type
- [991](https://github.com/groovy/groovy-eclipse/issues/991): NPE on autocompletion
- [993](https://github.com/groovy/groovy-eclipse/issues/993): Fix type inferencing and syntax highlighting for abstract reference to static method
- [995](https://github.com/groovy/groovy-eclipse/issues/995): Fix type inferencing and syntax coloring for DSLD constructor contributions
- [996](https://github.com/groovy/groovy-eclipse/issues/996): Fix type inferencing and syntax coloring for super field direct access
- [997](https://github.com/groovy/groovy-eclipse/issues/997): Fix type inferencing and syntax highlighting for spread, spread map and multi-assignment expressions
- [998](https://github.com/groovy/groovy-eclipse/issues/998): Add support for Groovy 3.0rc2
- [999](https://github.com/groovy/groovy-eclipse/issues/999): Fix error reporting for invalid private method call
- [1000](https://github.com/groovy/groovy-eclipse/issues/1000): Fix type inferencing and syntax highlighting for lambdas with variable expression for parameter list
- [1002](https://github.com/groovy/groovy-eclipse/issues/1002): Fix type inferencing, syntax highlighting and code completion for more DGMs
- [1004](https://github.com/groovy/groovy-eclipse/issues/1004): Fix type inferencing and syntax highlighting for compiler-supplied enum methods
- [1013](https://github.com/groovy/groovy-eclipse/issues/1013): Rename of setter causes invalid rename to bean-style access


## Update Sites
Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.14
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.9

Archives of these update sites are also available:
- [org.codehaus.groovy-3.6.0.v201912311228-e1912-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.14/org.codehaus.groovy-3.6.0.v201912311228-e1912-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.6.0.v201912311228-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.13/org.codehaus.groovy-3.6.0.v201912311228-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.6.0.v201912311227-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.12/org.codehaus.groovy-3.6.0.v201912311227-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.6.0.v201912311223-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.11/org.codehaus.groovy-3.6.0.v201912311223-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.6.0.v201912311222-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.10/org.codehaus.groovy-3.6.0.v201912311222-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.6.0.v201912311210-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.6.0/e4.9/org.codehaus.groovy-3.6.0.v201912311210-e1809-RELEASE-updatesite.zip)


# 3.5.0

Greclipse 3.5.0 was released on September 29th 2019.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 2.5.8
- Groovy 3.0b3

The new Parrot Parser is disabled by default in Groovy 3.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4(configuration)`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.13 (2019-09)

*Note:* Support for Eclipse 4.7 (Oxygen) has been dropped.

### Groovy Libraries classpath container

Issues with javadoc and sources attchment have been fixed for jars within the Groovy Libraries classpath container.  Javadoc links for the built-in Groovy and Ivy libraries have been fixed so included javadoc is used.  Sources and/or Javadoc jars will be properly attached to main jars for `${user.home}/.groovy/lib` items:

![](images/3.5.0/user-libs.png)

Before | After
-------|------
![](images/3.5.0/classpath-container-old.png) | ![](images/3.5.0/classpath-container-new.png)

### Groovy Editor

#### Code Minings

Added in Eclipse 4.8 (Photon), Editor Code Minings (aka Inline Annotations) is the answer to VS Code's CodeLens.  This feature has been moved from prototype status to fully available and configurable.  Support for displaying references, implementations and parameter names is available.  Additional Code Minings can be added using the standard Eclipse API.

![](https://user-images.githubusercontent.com/18193802/60391132-4807c800-9aad-11e9-8d71-17fb52c5d566.png)

![](https://user-images.githubusercontent.com/18193802/60391130-3a524280-9aad-11e9-92d1-cb79fbc317b7.png)

![](https://user-images.githubusercontent.com/18193802/60391139-666dc380-9aad-11e9-8038-706dcd1b449b.png)

![](https://user-images.githubusercontent.com/18193802/60400516-68319880-9b3a-11e9-9419-b1a0cc227104.png)

#### Global AST Transforms

Sources opened in the Groovy Editor will now have global transforms applied (except `Spock`).  Previously, only `Grab` and `AstBuilder` were executed by default and a system property could be set to include others.  Now, like local transforms, global transforms are applied to give the most accurate representation of the AST.

The `Spock` transform is still excluded until some issues with the value recorder AST re-writes in the expect block can be addressed.

#### Outline View

Removing a field (or other element) using the Outline View no longer causes issues in the Groovy Editor when using Windows line endings (`\r\n`).

### Content Assist and Quick Fixes

- Code hover for fields and methods with wildcard generics

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/65791064-90736800-e126-11e9-8086-87e0fc13f04a.png) | ![image](https://user-images.githubusercontent.com/18193802/65791393-3fb03f00-e127-11e9-9070-c586248690ca.png)

- Code hover for Groovy property with generics referenced from Java source

![](https://user-images.githubusercontent.com/18193802/60626097-4e4cbb80-9daf-11e9-8f79-4d3af0d10040.png)

- Code hover for `java.lang.Object` anonymous inner classes

![](https://user-images.githubusercontent.com/18193802/65083099-3f68b480-d96d-11e9-81e3-9f2cf9e0d336.png)

- Content assist for static method as object expression

![](https://user-images.githubusercontent.com/18193802/65536539-3d50a980-dec9-11e9-89dd-4e57f40ab68f.png)

- Content assist for type arguments and parameters (aka generics)

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/64036687-67f15180-cb19-11e9-9d23-8fec17370cd1.png) | ![](https://user-images.githubusercontent.com/18193802/64041509-4007eb00-cb25-11e9-9f38-100f9bfa32af.png)
![](https://user-images.githubusercontent.com/18193802/64036696-6de73280-cb19-11e9-862b-354dd1b50467.png) | ![](https://user-images.githubusercontent.com/18193802/64041512-439b7200-cb25-11e9-9674-70a3abd28978.png)
![](https://user-images.githubusercontent.com/18193802/64036785-9c650d80-cb19-11e9-9951-0560172f4588.png) | ![](https://user-images.githubusercontent.com/18193802/64041517-472ef900-cb25-11e9-9637-bf7b1e38ae7e.png)

- Organize Imports removes inner class imports for qualified references

```groovy
// will be removed by Ctrl+Shift+O
import java.util.Map.Entry

void meth(Map.Entry entry) {
  ...
}
```

- Convert to method creates valid syntax for no-param closure with arrow

### Call Hierarchy and Find Occurrences

Call Hierarchy (Ctrl+Alt+H), Find References (Ctrl+Shift+G), etc. for Groovy properties produce more accurate matches for bean-style (idiomatic), direct-field and accessor-method uses under static compilation.  Previously some of these kinds of references were marked as potential matches, which can be confusing and hampers refactorings like rename.

```groovy
class Pogo {
  Number number
}
```

```groovy
class Groovy {
  @groovy.transform.CompileStatic
  void meth(Pogo pogo) {
    pogo.number
    pogo.@number
    pogo.number = 0
    pogo.getNumber()
    pogo.setNumber(42)
  }
}
```

```java
public class Java {
  public void meth(Pogo pogo) {
    Number n = pogo.getNumber();
    pogo.setNumber(42);
  }
}
```

### Java Interoperability / Joint Compilation

Compatibility has been improved for annotation attribute default and static final field initial values.

- handle default initializers (primitive with no value expression)
- handle character literals/casts
- handle negative number literals

```groovy
interface Groovy {
  int ZERO
  char SPACE = ' '
  long LOWER_BOUND = -1
}
```

### Type Inferencing and Syntax Highlighting
- Fully-qualified constructor call expression
- Fully-qualified static method call expression
- Anonymous inner class within a closure expression
- Anonymous inner class in default argument expression
- Anonymous inner class assigned to dynamic-typed local variable

![](https://user-images.githubusercontent.com/18193802/65083061-28c25d80-d96d-11e9-8fbe-f3e5eb79cb44.png)

- Anonymous inner with object initializer and further nested anonymous types
- Source reference to meta-annotation (`@AnnotationCollector`)
- Import alias of inner class used in method overloads
- Static import alias under static compilation (#962)

#### Traits

- Fix type inferencing of public trait method called from implementing class

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/65792488-7f782600-e129-11e9-9c54-4ceb6e4ff855.png) | ![](https://user-images.githubusercontent.com/18193802/65535480-1c875480-dec7-11e9-93eb-a47987133767.png)

- Fix type inferencing and syntax highlighting for super call in trait

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/65442983-d2cd3a00-ddf2-11e9-9cd5-77740a4cc434.png) | ![](https://user-images.githubusercontent.com/18193802/65448800-41b09000-ddff-11e9-90d5-5068efed8d22.png)

- Fix type inferencing and syntax highlighting for trait property references

Before | After
-------|------
![](https://user-images.githubusercontent.com/18193802/65438230-bfb66c00-ddea-11e9-8aa1-26d21ae2d29c.png) | ![](https://user-images.githubusercontent.com/18193802/65439644-22a90280-dded-11e9-9af9-b9226c7bd191.png)
![](https://user-images.githubusercontent.com/18193802/65393227-c211bb00-dd43-11e9-84ac-7111e753ba5d.png) | ![](https://user-images.githubusercontent.com/18193802/65794771-7f2e5980-e12e-11e9-9508-0c70ca256622.png)

- Fix type inferencing and syntax highlighting for super trait method and property references

Before

![](https://user-images.githubusercontent.com/18193802/64984964-782f5d80-d889-11e9-868c-5f51cfeb149c.png)

After

![](https://user-images.githubusercontent.com/18193802/65394301-98f82700-dd51-11e9-83b4-43debd25e7ae.png)

![](https://user-images.githubusercontent.com/18193802/65394304-a9a89d00-dd51-11e9-862b-e24ff23a94f7.png)

![](https://user-images.githubusercontent.com/18193802/65394306-add4ba80-dd51-11e9-9a3f-ee30d492a0d7.png)

![](https://user-images.githubusercontent.com/18193802/65462489-89ddab80-de1b-11e9-8d1b-f26542b86cb0.png)


## Resolved Issues
- [642](https://github.com/groovy/groovy-eclipse/issues/642): Can new Code Mining or Inline Annotations editor features be leveraged or exposed to DSLD
- [814](https://github.com/groovy/groovy-eclipse/issues/814): Remove system-property-based filtering of global AST transforms
- [901](https://github.com/groovy/groovy-eclipse/issues/901): Scripts that match project filters generate problem markers for compiler errors in Problems view
- [913](https://github.com/groovy/groovy-eclipse/issues/913): Leverage some Java code minings in the Groovy editor
- [918](https://github.com/groovy/groovy-eclipse/issues/918): Add support for Eclipse 4.13
- [919](https://github.com/groovy/groovy-eclipse/issues/919): Enable code minings for references, implementations and method parameters
- [920](https://github.com/groovy/groovy-eclipse/issues/920): Fix code hover for fields and methods with wildcard generics
- [921](https://github.com/groovy/groovy-eclipse/issues/921): Improve code hover for Groovy property with generics referenced from Java source
- [923](https://github.com/groovy/groovy-eclipse/issues/923): Organize Imports fails to remove inner class import for qualified reference
- [924](https://github.com/groovy/groovy-eclipse/issues/924): Fix support for anonymous inner class in default argument expression
- [925](https://github.com/groovy/groovy-eclipse/issues/925): Add support for Groovy 3.0b2
- [926](https://github.com/groovy/groovy-eclipse/issues/926): Fix support for anon. inner with object initializer and further nested anon. types
- [927](https://github.com/groovy/groovy-eclipse/issues/927): Fix type inferencing and syntax highlighting for anon. inner in with block
- [929](https://github.com/groovy/groovy-eclipse/issues/929): Fix syntax coloring for fully-qualified constructor call expression
- [930](https://github.com/groovy/groovy-eclipse/issues/930): Fix syntax coloring for fully-qualified static method call expression
- [931](https://github.com/groovy/groovy-eclipse/issues/931): NPE happens in Java Builder with enabled annotation-based analysis and groovy
- [933](https://github.com/groovy/groovy-eclipse/issues/933): Add support for Groovy 2.5.8
- [934](https://github.com/groovy/groovy-eclipse/issues/934): Add support for Groovy 3.0b3
- [935](https://github.com/groovy/groovy-eclipse/issues/935): Search for references: potential matches?
- [937](https://github.com/groovy/groovy-eclipse/issues/937): SC: search for references of Groovy property as part of path expression finds 1 exact and 1 potential match for same location
- [939](https://github.com/groovy/groovy-eclipse/issues/939): Code select and find references on implicit-this field or property in closure fails
- [940](https://github.com/groovy/groovy-eclipse/issues/940): Exception in phase 'semantic analysis' in source unit 'builder_transform.dsld' zip file closed during DSLD scripts refresh
- [942](https://github.com/groovy/groovy-eclipse/issues/942): Sources and/or Javadoc jars not attached to main jars for ${user.home}/.groovy/lib items
- [943](https://github.com/groovy/groovy-eclipse/issues/943): Outline View not updated after field removal from the Outline View itself
- [944](https://github.com/groovy/groovy-eclipse/issues/944): Editor contents disappear after removing field from the Outline View
- [945](https://github.com/groovy/groovy-eclipse/issues/945): Convert to method creates invalid syntax for no-param closure with arrow
- [946](https://github.com/groovy/groovy-eclipse/issues/946): Missing code assist in static method calling another static method
- [949](https://github.com/groovy/groovy-eclipse/issues/949): Improve completion proposals for type arguments and parameters (aka generics)
- [950](https://github.com/groovy/groovy-eclipse/issues/950): Source reference to meta-annotation causes errors in editor
- [951](https://github.com/groovy/groovy-eclipse/issues/951): Import alias of inner class and method overloads can cause type inferencing breakdown
- [953](https://github.com/groovy/groovy-eclipse/issues/953): Fix type inferencing and syntax highlighting for super trait method and property references
- [954](https://github.com/groovy/groovy-eclipse/issues/954): Fix type inferencing for anon. inner class assigned to dynamic-typed local variable
- [956](https://github.com/groovy/groovy-eclipse/issues/956): Fix type inferencing of public trait method called from implementing class
- [957](https://github.com/groovy/groovy-eclipse/issues/957): Meta-annotation attributes cause errors in compiler/editor
- [960](https://github.com/groovy/groovy-eclipse/issues/960): Fix type inferencing and syntax highlighting for trait property references
- [961](https://github.com/groovy/groovy-eclipse/issues/961): Fix type inferencing and syntax highlighting for super call in trait
- [962](https://github.com/groovy/groovy-eclipse/issues/962): Fix syntax highlighting for static import alias under static compilation


## Update Sites
Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.13
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.9
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.8

Archives of these update sites are also available:
- [org.codehaus.groovy-3.5.0.v201909291620-e1909-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.13/org.codehaus.groovy-3.5.0.v201909291620-e1909-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.5.0.v201909291613-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.12/org.codehaus.groovy-3.5.0.v201909291613-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.5.0.v201909291608-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.11/org.codehaus.groovy-3.5.0.v201909291608-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.5.0.v201909291557-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.10/org.codehaus.groovy-3.5.0.v201909291557-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.5.0.v201909291548-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.9/org.codehaus.groovy-3.5.0.v201909291548-e1809-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.5.0.v201909291357-e48-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.5.0/e4.8/org.codehaus.groovy-3.5.0.v201909291357-e48-RELEASE-updatesite.zip)


# 3.4.0

Greclipse 3.4.0 was released on June 29th 2019.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 2.4.17
- Groovy 2.5.7
- Groovy 3.0b1

The new Parrot Parser is disabled by default in Groovy 3.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4(configuration)`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

#### Pre-release Groovy compiler fixes

- [GROOVY-4438](https://issues.apache.org/jira/browse/GROOVY-4438): PR #940
- [GROOVY-8955](https://issues.apache.org/jira/browse/GROOVY-8955): PR #946
- [GROOVY-9074](https://issues.apache.org/jira/browse/GROOVY-9074): PR #945
- [GROOVY-9100](https://issues.apache.org/jira/browse/GROOVY-9100): backport to Groovy 2.4
- [GROOVY-9115](https://issues.apache.org/jira/browse/GROOVY-9115): fixed for 2.5.8, 3.0b2
- [GROOVY-9127](https://issues.apache.org/jira/browse/GROOVY-9127): PR #936 -- merged for 3.0b2
- [GROOVY-9136](https://issues.apache.org/jira/browse/GROOVY-9136): fixed for 2.5.8, 3.0b2
- [GROOVY-9141](https://issues.apache.org/jira/browse/GROOVY-9141): PR #933 -- merged for 2.5.8, 3.0b2
- [GROOVY-9153](https://issues.apache.org/jira/browse/GROOVY-9153): PR #947 -- merged for 2.5.8, 3.0b2

### Support for new version of Eclipse
- Eclipse 4.12 (2019-06)

### Support for Java 12

As of Eclipse 4.12, [Java 12 is fully supported](https://www.eclipse.org/eclipse/news/4.12/jdt.php#Java12) within the IDE.  It can be combined with any supported version of Groovy.  Modulepath entries are not yet supported for Groovy sources; classpath entries work as expected.

### Groovy Libraries preferences dialog

![Add library wizard page](images/3.4.0/add-library-after.png)

![Groovy Libraries prefs page](images/3.4.0/classpath-container-after.png)

Before:

![Groovy Libraries prefs page (before)](images/3.4.0/classpath-container-before.png)

### Run As > Groovy Script - config script handling

Two paths exist when running a Groovy Script from a project that supplies a compiler configuration script:

1. If script is part of project's classpath (in source folder and does not match a script filter), config script is applied
1. If script is not part of project's classpath (not in source folder or matches a script filter), config script is *not* applied

This matches the general handling of Groovy scripts with respect to compiler configuration within the project.  So, for example, if you added an import in your config script and your script is expecting this import to resolve a referenced type, the config script is applied at runtime and the script should execute properly.

### Content Assist and Quick Fixes

Completing the type on a new field or property declaration has been improved.

```groovy
class Pogo {
  String foo
  Tree|
}
```

Applying one of the type completion proposals at `|` now respects the user's import/qualifer preferences.

If "Tree" is preceded by a modifier and a "Tree" type proposal is applied, there is still an open issue: https://github.com/groovy/groovy-eclipse/issues/873

### Call Hierarchy and Find Occurrences

Implicit-this (no object expression) field references in sources with `@CompileStatic` are now resolved correctly.

```groovy
@CompileStatic
class Pogo {
  boolean flag
  Pogo(Pogo that) {
    flag = that.flag // 2 occurrences
  }
  void setFlag(boolean value) {
    if (condition()) {
      flag = false // 1 occurrence
    } else {
      flag = value // 1 occurrence
    }
  }
  private boolean condition() { ... }
}
```

When searching for references of the field `flag`, only `that.flag` was producing a match within the class.

### Type Inferencing and Syntax Highlighting
- Repeated annotations
- Constructor declarations
- Deprecated `this`/`super` constructor calls
- Overloaded methods and property expression argument(s)
- Static final property accessed from outside of declaring class
- Static reference to instance method in Groovy 3 (Parrot Parser enabled)

#### Syntax Highlighting of type references

As seen in the Java editor, the Groovy editor has been enhanced to provide separate preferences for highlighting:
- Classes
- Abstract classes
- Interfaces
- Annotations
- Enumerations
- Traits
- Type parameters

![Semantic highlighting of Types (after)](images/3.4.0/types-after.png)

![Semantic highlighting of Types (before)](images/3.4.0/types-before.png)

#### Color/style fallbacks for disabled preferences

If a syntax highlighting group on the left is disabled, it will fall back to the designated group on the right.  These match the Java editor's behavior and should increase flexibility when setting up color/style profiles.

- Abstract class -> class
- Method declaration -> method
- Static method invocation -> method
- Static final field -> static field -> field
- Parameter declaration -> local variable declaration

In addition, any disabled color/style group that does not have an enabled fall back will properly fall back on Other (the default non-brace, non-operator color/style).

NOTE: Unlike the Java editor, the color choice for Deprecated is ignored by the Groovy editor.  Only the style (strikethrough by default) is applied.

#### Reference to Groovy property from Java source

In the Java editor, code hover (F2) and code select (F3 or Ctrl+click) over `getString` used to refer to class `Pogo` and not property `string`, which made quick determination of expression type a pain.

![](images/3.4.0/groovy-property-reference-before.png)

Now the reference is resolved as it is within the Groovy editor and navigation works as expected:

![](images/3.4.0/groovy-property-reference-after.png)

#### Error ranges for annotations

An off-by-one error was fixed for source elements on the first line of a source unit.  And the leading `@` is now included in the source range of annotations, which matches the Java editor.

![](images/3.4.0/annotation-error-range.png)

Before (does not include `@`):

![](images/3.2.0/content-assist-annotation2.png)


## Resolved Issues
- [727](https://github.com/groovy/groovy-eclipse/issues/727): Add semantic highlighting (aka syntax coloring) of Types
- [757](https://github.com/groovy/groovy-eclipse/issues/757): Run As Groovy Script: fix config script handling
- [838](https://github.com/groovy/groovy-eclipse/issues/838): Add support for Java 12
- [839](https://github.com/groovy/groovy-eclipse/issues/839): Add support for Eclipse 4.12
- [863](https://github.com/groovy/groovy-eclipse/issues/863): Compiler error on code that compiles with groovyc
- [864](https://github.com/groovy/groovy-eclipse/issues/864): Transfer more Java project settings to Groovy compiler configuratuion
- [865](https://github.com/groovy/groovy-eclipse/issues/865): CompilationUnit always outputs class files (and I never want class files)
- [866](https://github.com/groovy/groovy-eclipse/issues/866): Fully-qualified type name inserted in field declaration instead of import + simple name (disregarding workspace preference)
- [867](https://github.com/groovy/groovy-eclipse/issues/867): Include the fix for Eclipse 4.11 bug 545293
- [871](https://github.com/groovy/groovy-eclipse/issues/871): NPE for super in anon. inner method within static method
- [872](https://github.com/groovy/groovy-eclipse/issues/872): Static Type Checking on Map Iteration Shows Incorrect Compile Errors
- [875](https://github.com/groovy/groovy-eclipse/issues/875): Fix syntax highlighting of static final property accessed from outside of declaring class
- [876](https://github.com/groovy/groovy-eclipse/issues/876): Fix mapping of @PackageScope for source references
- [877](https://github.com/groovy/groovy-eclipse/issues/877): Refresh the Groovy Libraries classpath container prefs page
- [878](https://github.com/groovy/groovy-eclipse/issues/878): Fix type inferencing of static reference to instance method in Groovy 3
- [881](https://github.com/groovy/groovy-eclipse/issues/881): Error range indicators are off on line 1 and do not include '@' for annotations
- [883](https://github.com/groovy/groovy-eclipse/issues/883): Add support for Groovy 2.4.17
- [884](https://github.com/groovy/groovy-eclipse/issues/884): Add support for Groovy 2.5.7
- [885](https://github.com/groovy/groovy-eclipse/issues/885): Add support for Groovy 3.0b1
- [886](https://github.com/groovy/groovy-eclipse/issues/886): Annotation with missing attribute value shows no error when used on local variable
- [887](https://github.com/groovy/groovy-eclipse/issues/887): Support boolean value annotations
- [888](https://github.com/groovy/groovy-eclipse/issues/888): Improve code hover and select for Groovy property referenced from Java source
- [891](https://github.com/groovy/groovy-eclipse/issues/891): Search for references of field within @CompileStatic class misses occurrences
- [892](https://github.com/groovy/groovy-eclipse/issues/892): Fix type inferencing of overloaded methods and property expression argument(s)
- [895](https://github.com/groovy/groovy-eclipse/issues/895): Missing curly brace causes OOM in parser
- [905](https://github.com/groovy/groovy-eclipse/issues/905): Fix semantic highlighting of constructor declarations
- [907](https://github.com/groovy/groovy-eclipse/issues/907): Fix semantic highlighting of deprecated this or super constructor calls
- [908](https://github.com/groovy/groovy-eclipse/issues/908): Import alias and method overloads can cause type inferencing breakdown
- [914](https://github.com/groovy/groovy-eclipse/issues/914): Streamline compiler config script processing
- [915](https://github.com/groovy/groovy-eclipse/issues/915): Fix semantic highlighting of repeated annotations
- [916](https://github.com/groovy/groovy-eclipse/issues/916): Fix syntax coloring fallbacks for disabled preferences
- [917](https://github.com/groovy/groovy-eclipse/issues/917): Improve type inferencing for Spock expect block


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.12
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.9
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.8
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.7

Archives of these update sites are also available:
- [org.codehaus.groovy-3.4.0.v201906292136-e1906-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.12/org.codehaus.groovy-3.4.0.v201906292136-e1906-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.4.0.v201906292038-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.11/org.codehaus.groovy-3.4.0.v201906292038-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.4.0.v201906291946-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.10/org.codehaus.groovy-3.4.0.v201906291946-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.4.0.v201906291851-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.9/org.codehaus.groovy-3.4.0.v201906291851-e1809-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.4.0.v201906291646-e48-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.8/org.codehaus.groovy-3.4.0.v201906291646-e48-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.4.0.v201906291455-e47-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.4.0/e4.7/org.codehaus.groovy-3.4.0.v201906291455-e47-RELEASE-updatesite.zip)



# 3.3.0

Greclipse 3.3.0 was released on March 29th 2019.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 2.5.6
- Groovy 3.0a4 *new*

![Groovy 3 examples](images/3.3.0/parrot-parser-support.png)

The new Parrot Parser is disabled by default in Groovy 3.  To enable it, add `-Dgroovy.antlr4=true` to your *eclipse.ini* file after the `-vmargs` line or add a compiler config script to your project with `configuration.pluginFactory = org.codehaus.groovy.control.ParserPluginFactory.antlr4(configuration)`.  Please note that parser recovery is not implemented for the Parrot Parser, so your editing experience may be sub-par in this mode.

### Support for new version of Eclipse
- Eclipse 4.11 (2019-03)

![empty workspace](images/3.3.0/empty-workspace.png)

### Security of build process and external references

References in metadata and maven builds have been changed to https where possible.

### Preference dialogs

![Groovy prefs panel](images/3.3.0/prefs-panel-groovy.png)

![Editor prefs panel](images/3.3.0/prefs-panel-editor.png)

![Project Compiler prefs panel](images/3.3.0/prefs-panel-project-compiler.png)

![Worksapce Compiler prefs panel](images/3.3.0/prefs-panel-compiler.png)

### Content Assist and Quick Fixes
- closures within closures
- filtering for new accessor methods
- quick fixes for correcting modifier issues
- `@groovy.transform.NamedParam` on constructors

### Call Hierarchy and Find Occurrences
- constructor and methods with default parameter(s)
- anonymous inner class constructor calls
- `@groovy.lang.Newify` constructor calls

### Type Inferencing and Syntax Highlighting
- Closure-specific methods and properties
- extension methods used in type that implements Iterable, etc.
- Spock test method with data table
- private field of super type
- bounded generics as method return type
- category method pointer
- overloaded property setter
- missing properties that look like method references


## Resolved Issues

- [413](https://github.com/groovy/groovy-eclipse/issues/413): Add support for Groovy 3.0
- [611](https://github.com/groovy/groovy-eclipse/issues/611): Add quick fixes for fixing modifiers when attempting to reduce visibility of override method
- [612](https://github.com/groovy/groovy-eclipse/issues/612): Add quick fix for attempt to override final method
- [637](https://github.com/groovy/groovy-eclipse/issues/637): Add @NamedParam support for constructors
- [721](https://github.com/groovy/groovy-eclipse/issues/721): Want a way to disable "combining closures with only one statement into one line"
- [723](https://github.com/groovy/groovy-eclipse/issues/723): Improper constructor name on Groovy class after copy-and-paste
- [742](https://github.com/groovy/groovy-eclipse/issues/742): Add support for Eclipse 4.11
- [773](https://github.com/groovy/groovy-eclipse/issues/773): Default parameters: wrong Call Hiearchy results found for method call
- [775](https://github.com/groovy/groovy-eclipse/issues/775): Default parameters: constructor call not found by Call Hierarchy
- [776](https://github.com/groovy/groovy-eclipse/issues/776): Default parameters: wrong signature considered when invoking Call Hierarchy from a method/constructor call omitting optional parameters
- [784](https://github.com/groovy/groovy-eclipse/issues/784): Missing reference to setter when in with { }
- [786](https://github.com/groovy/groovy-eclipse/issues/786): DSLD: missing content assist proposals for isThisType pointcut
- [787](https://github.com/groovy/groovy-eclipse/issues/787): Outer references proposed before self references in Code Assist within 'with' closure
- [788](https://github.com/groovy/groovy-eclipse/issues/788): No references found for members of Groovy class referenced within 'with' closure
- [789](https://github.com/groovy/groovy-eclipse/issues/789): No code assist for 'super(' and 'this('
- [790](https://github.com/groovy/groovy-eclipse/issues/790): Constructor with defaulted parameter is interfering with breakpoint location
- [792](https://github.com/groovy/groovy-eclipse/issues/792): the 'org.codehaus.groovy.eclipse.codeassist.completion' plug-in and throw a runtime exception when type "0."
- [796](https://github.com/groovy/groovy-eclipse/issues/796): Call Hierarchy and Find References support for @Newify constructor call expressions
- [797](https://github.com/groovy/groovy-eclipse/issues/797): Call Hierarchy and Find References support for @Newify(Type) constructor call expressions
- [798](https://github.com/groovy/groovy-eclipse/issues/798): Call Hierarchy and Find References support for anonymous inner constructor call expressions
- [801](https://github.com/groovy/groovy-eclipse/issues/801): Type inferencing of overloaded property setter
- [802](https://github.com/groovy/groovy-eclipse/issues/802): Type inferencing of missing properties that look like method references
- [803](https://github.com/groovy/groovy-eclipse/issues/803): Missing field completion in nested with closure
- [804](https://github.com/groovy/groovy-eclipse/issues/804): Type inferencing of category method pointer
- [805](https://github.com/groovy/groovy-eclipse/issues/805): Add support for Groovy 2.5.6
- [808](https://github.com/groovy/groovy-eclipse/issues/808): ArrayIndexOutOfBoundsException using content assist
- [809](https://github.com/groovy/groovy-eclipse/issues/809): Fix type inferencing for Closure-specific methods and properties
- [810](https://github.com/groovy/groovy-eclipse/issues/810): Fix type inferencing for extension methods used in type that implements Iterable, etc.
- [812](https://github.com/groovy/groovy-eclipse/issues/812): Fix type inferencing for Spock test method with data table
- [815](https://github.com/groovy/groovy-eclipse/issues/815): Fix type inferencing for private field of super type
- [825](https://github.com/groovy/groovy-eclipse/issues/825): Fix type inferencing for bounded generics as method return type
- [826](https://github.com/groovy/groovy-eclipse/issues/826): ArrayIndexOutOfBoundsException - Type Inference
- [827](https://github.com/groovy/groovy-eclipse/issues/827): Fix code select for method call with named and positional arguments
- [836](https://github.com/groovy/groovy-eclipse/issues/836): Fix type inferencing for indirect static method under CompileStatic
- [837](https://github.com/groovy/groovy-eclipse/issues/837): Content assist missing proposals for indirect static members
- [840](https://github.com/groovy/groovy-eclipse/issues/840): Fix organize imports for indirect static-star imports
- [850](https://github.com/groovy/groovy-eclipse/issues/850): Infinite compile time and tons of errors
- [851](https://github.com/groovy/groovy-eclipse/issues/851): System ClassLoader getting closed by the GroovyParser.clearCache()
- [862](https://github.com/groovy/groovy-eclipse/issues/862): Improve code assist in field declaration


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.11
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.9
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.8
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.7

Archives of these update sites are also available:
- [org.codehaus.groovy-3.3.0.xx-201903290242-e1903-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.11/org.codehaus.groovy-3.3.0.xx-201903290242-e1903-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.3.0.xx-201903290056-e1812-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.10/org.codehaus.groovy-3.3.0.xx-201903290056-e1812-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.3.0.xx-201903282310-e1809-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.9/org.codehaus.groovy-3.3.0.xx-201903282310-e1809-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.3.0.xx-201903282124-e48-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.8/org.codehaus.groovy-3.3.0.xx-201903282124-e48-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.3.0.xx-201903281935-e47-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.3.0/e4.7/org.codehaus.groovy-3.3.0.xx-201903281935-e47-RELEASE-updatesite.zip)



# 3.2.0

Greclipse 3.2.0 was released on December 29th 2018.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 2.5.5
- Groovy 2.4.16

### Support for new version of Eclipse
- Eclipse 4.10 (2018-12)

### Support for Java 11

As of Eclipse 4.10, [Java 11 is fully supported](https://www.eclipse.org/eclipse/news/4.10/jdt.php#Java11) within the IDE.  It can be combined with any supported version of Groovy.  Modulepath entries are not yet supported for Groovy sources; classpath entries work as expected.  Lambdas, method references and `var` keyword support is available in Groovy 2.6+.

### New Type Wizard

JDT has separate wizards for creating classes, interfaces, etc.  If GDT followed this pattern, there would be quite a few items in the New context menu.  Instead, the _New Groovy Class_ wizard has been enhanced to support selection of other Groovy archetypes.  This reduces clutter and makes room for additional Groovy-specific controls.

![Groovy Type wizard](images/wizard-new-groovy-type.png)

![Groovy Class wizard](images/3.2.0/wizard-new-groovy-class.png)

![Groovy Trait wizard](images/3.2.0/wizard-new-groovy-trait.png)

![Groovy Script wizard](images/3.2.0/wizard-new-groovy-script.png)

![Groovy Interface wizard](images/3.2.0/wizard-new-groovy-interface.png)

![Groovy Annotation wizard](images/3.2.0/wizard-new-groovy-annotation.png)

![Groovy Enumeration wizard](images/3.2.0/wizard-new-groovy-enumeration.png)

### Improvements to Content Assist

Support for "Completion overwrites" has been fixed and "Hide deprecated references" has been added for fields, methods, properties, etc.

![Java Content Assist prefs](images/3.2.0/prefs-content-assist.png)

#### Annotation attributes

Support for completion of multiple annotation attributes has been fixed.

![Content Assist for annotation](images/3.2.0/content-assist-annotation1.png)

![Content Assist for annotation](images/3.2.0/content-assist-annotation2.png)

![Content Assist for annotation](images/3.2.0/content-assist-annotation3.png)

#### Closure delegate and owner members

When engaging content assist (Ctrl+Space) within a closure, delegate and owner property completions are proposed.  In case of a conflicting name, a qualifier may be added depending on the closure's resolve strategy.  In this case, `DefaultGroovyMethods.with` is defined with a strategy of `DELEGATE_FIRST`, so delegate properties can be used unqualified, but owner properties may require a qualifier.

    public static <T,U> T with(
        @DelegatesTo.Target("self") U self,
        @DelegatesTo(target="self", strategy=Closure.DELEGATE_FIRST)
        @ClosureParams(FirstParam.class) Closure<T> closure)

![Content Assist for closure](images/3.2.0/content-assist-closure1.png)

![Content Assist for closure](images/3.2.0/content-assist-closure2.png)

#### Special constructor calls

Support for completion of `this` and `super` constructor call expressions has been added.  Find occurrences and open declaration should work as expected for complete expressions.

![Content Assist in constructor](images/3.2.0/special-constructors1.png)

![Content Assist in constructor](images/3.2.0/special-constructors2.png)

![Content Assist in constructor](images/3.2.0/special-constructors3.png)

![Content Assist in constructor](images/3.2.0/special-constructors4.png)


#### Incomplete `switch` statements

Parser error recovery has been added to support completion proposals on incomplete `case` labels.

![Content Assist in case label](images/3.2.0/content-assist-switch1.png)

![Content Assist in case label](images/3.2.0/content-assist-switch2.png)

![Content Assist in case label](images/3.2.0/content-assist-switch3.png)

#### Named arguments for supertype properties

![Content Assist for map constructor](images/3.2.0/content-assist-named-arguments.png)

### Improvements to Call Hierarchy and Find Occurrences

Call Hierarchy (Ctrl+Alt+H), Find Declarations (Ctrl+G) and Find References (Ctrl+Shift+G) have been improved for multiple constructors, including constructor variants generated by default parameter values.

### Improvements to Type Inferencing, Syntax Coloring, etc.

- spread-dot operator
- trait fields and methods
- methods w/ parameter defaults
- compiler configuration scripts

### Quick assist "Inline local variable"

A new quick assist (Ctrl+1) was created for replacing each occurrence of a local variable name with its initialization expression.  Parenthesis are added for low-precedence expressions like unary minus, bitwise negation, pre- and post-increment, and so on.

![before Inline Local Variable](images/3.2.0/inline-local-variable1.png)
![after Inline Local Variable](images/3.2.0/inline-local-variable2.png)

<!--
753 trait fields
![](images/3.2.0/content-assist-traits.png)
439 name conflicts within invocation scope

### Override annotation warnings shown on all methods
previously seen only on anonymous inner classes
### Improvements to Debugger
step over or out of if/else or try/catch...
749 DSLD support for annotations and generics
  -->


## Resolved Issues

- [364](https://github.com/groovy/groovy-eclipse/issues/364): Code assist does not add necessary "owner" qualifier when accepting owner property suggestions within 'with' closure
- [439](https://github.com/groovy/groovy-eclipse/issues/439): When code completion includes an import, conflicting names are not considered
- [471](https://github.com/groovy/groovy-eclipse/issues/471): Ctrl triggering of constructor proposal inserts arguments and parentheses
- [516](https://github.com/groovy/groovy-eclipse/issues/516): Add quick assist "Inline local variable" like Java editor provides
- [671](https://github.com/groovy/groovy-eclipse/issues/671): Add support for "Hide deprecated references" content assist preference for fields, methods and properties
- [686](https://github.com/groovy/groovy-eclipse/issues/686): Add support for Java 11
- [706](https://github.com/groovy/groovy-eclipse/issues/706): Warning about "missing @Override" only shown for anonymous inner classes
- [741](https://github.com/groovy/groovy-eclipse/issues/741): Add support for Eclipse 4.10
- [749](https://github.com/groovy/groovy-eclipse/issues/749): DSLD: Add support for method parameter type annotations like @ClosureParams and @DelegatesTo
- [750](https://github.com/groovy/groovy-eclipse/issues/750): Fix type inferencing for this and super trait method calls
- [751](https://github.com/groovy/groovy-eclipse/issues/751): Fix type inferencing for static trait fields
- [752](https://github.com/groovy/groovy-eclipse/issues/752): Do not propose synthetic variables $self and $static$self within trait methods
- [753](https://github.com/groovy/groovy-eclipse/issues/753): Propose private trait fields and methods within trait and implementers
- [754](https://github.com/groovy/groovy-eclipse/issues/754): Add support for folding of private trait methods
- [755](https://github.com/groovy/groovy-eclipse/issues/755): Fix code hover and code select for static method call in trait
- [756](https://github.com/groovy/groovy-eclipse/issues/756): Fix open declaration for trait field and static method references in trait implementer
- [758](https://github.com/groovy/groovy-eclipse/issues/758): Quick fix for adding @Override annotation inserts at wrong position if method has annotation(s)
- [761](https://github.com/groovy/groovy-eclipse/issues/761): Code assist not working in annotation when one attribute is already specified
- [762](https://github.com/groovy/groovy-eclipse/issues/762): No code assist on enum value while typing a switch statement
- [763](https://github.com/groovy/groovy-eclipse/issues/763): Fix type inferencing for spread on list of lists
- [765](https://github.com/groovy/groovy-eclipse/issues/765): Constructor call of nested class not found by neither call hierarchy nor find references
- [766](https://github.com/groovy/groovy-eclipse/issues/766): Code assist for map constructors does not propose fields of super class(es)
- [768](https://github.com/groovy/groovy-eclipse/issues/768): Overloading not properly handled for constructor calls
- [769](https://github.com/groovy/groovy-eclipse/issues/769): Irrelevant suggestions given when invoking code assist for annotation attributes
- [770](https://github.com/groovy/groovy-eclipse/issues/770): No code assist at all for this(...) and super(...)
- [771](https://github.com/groovy/groovy-eclipse/issues/771): Groovy compiler error: exception in phase 'class generation' in source unit
- [772](https://github.com/groovy/groovy-eclipse/issues/772): Code assist proposes completions for delegate or owner regardless of strategy set by DelegatesTo
- [774](https://github.com/groovy/groovy-eclipse/issues/774): Default parameters: wrong navigation on constructor call
- [777](https://github.com/groovy/groovy-eclipse/issues/777): Add support for Groovy 2.4.16
- [779](https://github.com/groovy/groovy-eclipse/issues/779): @GrabConfig(systemClassLoader=true) Causing exception: No suitable ClassLoader found for grab
- [781](https://github.com/groovy/groovy-eclipse/issues/781): Add support for Groovy 2.5.5
- [782](https://github.com/groovy/groovy-eclipse/issues/782): Add support for trait, script, etc. in New Type Wizard


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.10
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.9
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.8
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.7

Archives of these update sites are also available:
- [org.codehaus.groovy-3.2.0.xx-201812291959-e2018-12-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.10/org.codehaus.groovy-3.2.0.xx-201812291959-e2018-12-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.2.0.xx-201812291956-e49-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.9/org.codehaus.groovy-3.2.0.xx-201812291956-e49-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.2.0.xx-201812291815-e48-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.8/org.codehaus.groovy-3.2.0.xx-201812291815-e48-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.2.0.xx-201812291804-e47-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.2.0/e4.7/org.codehaus.groovy-3.2.0.xx-201812291804-e47-RELEASE-updatesite.zip)



# 3.1.0

Greclipse 3.1.0 was released on October 22nd 2018.

## New and Noteworthy

### Support for new version of Groovy
- Groovy 2.5.3

### Support for new version of Eclipse
- Eclipse 4.9 (2018-09)

### Support for Java 11

Eclipse 4.9 does have a patch available that adds Java 11 support.  However, since it patches some of the same bundles that Greclipse does, both cannot be applied together.  Therefore, Groovy and Java 11 support together will have to wait until Eclipse 4.10 (2018-12) is available.

### Problem marker decorations in Project Explorer

Problem marker label decorations were missing for compilation unit nodes (Groovy sources) in the Project Explorer.  This has been fixed.

![Project Explorer markers](images/3.1.0/project-explorer-markers.png)

### Support for Eclipse Dark Theme

Syntax colors were updated or inherited from Java to make the Dark Theme in the Groovy Editor look and feel like the Java Editor does.  Also, the Groovy Event Console colors were updated to show better contrast in Dark Theme mode.

![editor colors](images/3.1.0/dark-theme.png)

![editor color prefs](images/3.1.0/preferences-groovy-editor.png)

Keyword color prefs were reorganized so `def`, `var` and `void` are highlighted the same as primive type keywords.  A separate preference was added for `assert`, as this might be a keyword you want to highlight differently from the others.  Clicking the "Copy Java Color Preferences" properly copies the bold preferences, which are typically off for Dark Theme and on for Light Theme.

### Improvements to Type Inferencing, Syntax Coloring, and Refactoring

- star imports (code hover/select of type and package)
- @Transactional, et al. methods
- @Deprecated types and members
- static/object initializers
- static accessor methods
- anonymous inner classes
- GString sub-expressions
  ![GString coloring](images/3.1.0/gstring-syntax-coloring.png)
- Java 10 var keyword
  ![Java 10 var keyword](images/3.1.0/var-keyword.png)

### Improvements to Call Hierarchy and Type Hierarchy

Type Hierarchy (Ctrl+T or F4) now supports anonymous inner types.

Call Hierarchy (Ctrl+Alt+H) now supports property-style use of methods and method pointers.

### Improvements to Content Assist

- range expressions
- substring match ordering
- image for keyword proposals
- unimplemented abstract methods

#### Annotation method default values in Javadoc hovers

" : boolean.class" was added to annotation attribute hover below to match Java Editor's support.
![Annotation attribute default value in hover](images/3.1.0/annotation-default-hovers.png)

#### Generics in Content Assist proposals

Current:
![Content Assist proposals with generics](images/3.1.0/assist-proposals-after.png)
Previous:
![Content Assist proposals without generics](images/3.1.0/assist-proposals-before.png)

### Improvements to AST Viewer

- initial population
- boolean properties
- reduced ASTNode and ClassNode redundancies


## Resolved Issues

- [384](https://github.com/groovy/groovy-eclipse/issues/384): Some expression parts not highlighted in GString expressions
- [389](https://github.com/groovy/groovy-eclipse/issues/389): Error when renaming overridden method in enum constant
- [394](https://github.com/groovy/groovy-eclipse/issues/394): Argument names missing in code assist proposals for implementing missing methods
- [395](https://github.com/groovy/groovy-eclipse/issues/395): Missing code assist proposals to implement missing methods in anonymous inner class
- [411](https://github.com/groovy/groovy-eclipse/issues/411): Inconsistent list of suggestions when trying to complete List.with
- [417](https://github.com/groovy/groovy-eclipse/issues/417): Add support for annotation method default values in Javadoc hovers
- [477](https://github.com/groovy/groovy-eclipse/issues/477): Inconsistent code assist behaviour depending on how it is invoked (partially qualified inner classes)
- [491](https://github.com/groovy/groovy-eclipse/issues/491): Missing prefix suggestion for map-style constructor invocation when inserting a parameter in the middle
- [500](https://github.com/groovy/groovy-eclipse/issues/500): Wrong insertion of guessed argument when "Completion overwrites" is chosen
- [501](https://github.com/groovy/groovy-eclipse/issues/501): Missing suggestions for static methods in code assist when parser recovery involved
- [508](https://github.com/groovy/groovy-eclipse/issues/508): Implicit getter and setter accesses not shown in Call Hierarchy
- [509](https://github.com/groovy/groovy-eclipse/issues/509): Method pointers not shown in Call Hiearchy
- [630](https://github.com/groovy/groovy-eclipse/issues/630): Add import highlighting of deprecated types and members when type used as qualifier
- [640](https://github.com/groovy/groovy-eclipse/issues/640): Add support for code hover/select of type in star import
- [654](https://github.com/groovy/groovy-eclipse/issues/654): Add quick fix for unimplemented abstract methods in anonymous inner class
- [660](https://github.com/groovy/groovy-eclipse/issues/660): Fix type inferencing for closure parameter default values
- [661](https://github.com/groovy/groovy-eclipse/issues/661): Fix content assist for raw Class references
- [662](https://github.com/groovy/groovy-eclipse/issues/662): Content assist in free-variable position includes a number of low value proposals
- [663](https://github.com/groovy/groovy-eclipse/issues/663): Completion proposals for property showing visibility of backing field
- [664](https://github.com/groovy/groovy-eclipse/issues/664): Quick assist produces error in scopes with no containing method
- [666](https://github.com/groovy/groovy-eclipse/issues/666): Improve support for Dark Theme
- [667](https://github.com/groovy/groovy-eclipse/issues/667): Add support for Java 10 var keyword
- [670](https://github.com/groovy/groovy-eclipse/issues/670): Missing DSLD code assist proposals at start of non-empty closure block for delegate type
- [672](https://github.com/groovy/groovy-eclipse/issues/672): NullPointerException while refactoring a field name in a Java class
- [673](https://github.com/groovy/groovy-eclipse/issues/673): Error reported on subclass of a class implementing trait
- [675](https://github.com/groovy/groovy-eclipse/issues/675): Code assist fails when missing optional dependency in your project
- [676](https://github.com/groovy/groovy-eclipse/issues/676): Cannot easily type a range when "Enable auto activation" for code assist is enabled
- [677](https://github.com/groovy/groovy-eclipse/issues/677): Fix type inferencing and syntax coloring of method calls in class implementing trait
- [678](https://github.com/groovy/groovy-eclipse/issues/678): Rename of accessor method improperly renames property-style accesses
- [679](https://github.com/groovy/groovy-eclipse/issues/679): Fix type inferencing and syntax coloring of static property access within class of property
- [683](https://github.com/groovy/groovy-eclipse/issues/683): Fix type inferencing and syntax coloring of static property access outside class of property
- [684](https://github.com/groovy/groovy-eclipse/issues/684): Add parser recovery for incomplete range expression
- [685](https://github.com/groovy/groovy-eclipse/issues/685): Add support for Eclipse 4.9
- [687](https://github.com/groovy/groovy-eclipse/issues/687): Fix content assist for number expression
- [689](https://github.com/groovy/groovy-eclipse/issues/689): Fix content assist for void return type from methods
- [690](https://github.com/groovy/groovy-eclipse/issues/690): Inconsistent code assist suggestions for range expression
- [691](https://github.com/groovy/groovy-eclipse/issues/691): Fix content assist proposal image for keyword proposals
- [695](https://github.com/groovy/groovy-eclipse/issues/695): Anonymous inner class: wrong "override method" result when a space is present
- [696](https://github.com/groovy/groovy-eclipse/issues/696): IllegalArgumentException on code assist invocation
- [700](https://github.com/groovy/groovy-eclipse/issues/700): Add content assist proposals to implement missing methods in anonymous inner classes (pt.2)
- [701](https://github.com/groovy/groovy-eclipse/issues/701): NullPointerException in some code completion
- [705](https://github.com/groovy/groovy-eclipse/issues/705): "Override method in" implemented trait not proposed
- [706](https://github.com/groovy/groovy-eclipse/issues/706): Warning about missing @Override only shown for anonymous inner classes
- [708](https://github.com/groovy/groovy-eclipse/issues/708): No error mark on Groovy code that does not compile
- [709](https://github.com/groovy/groovy-eclipse/issues/709): Organize imports adds config script alias import
- [710](https://github.com/groovy/groovy-eclipse/issues/710): Add support for generics in content assist proposals
- [711](https://github.com/groovy/groovy-eclipse/issues/711): "Override method" code assist: wrong result when generics are involved but unspecified
- [712](https://github.com/groovy/groovy-eclipse/issues/712): Grails method-decorating transforms impact type inferencing and syntax highlighting
- [714](https://github.com/groovy/groovy-eclipse/issues/714): Error compiling class that implements trait (binary reference from grails-testing-support)
- [716](https://github.com/groovy/groovy-eclipse/issues/716): Fix syntax highlighting of property-style access of method (no backing field)
- [717](https://github.com/groovy/groovy-eclipse/issues/717): Missing field, method, property proposals within constructor call expression
- [718](https://github.com/groovy/groovy-eclipse/issues/718): Inner static block is causing compilation error
- [720](https://github.com/groovy/groovy-eclipse/issues/720): Open declaration on default param(s) method variant goes to top of source
- [724](https://github.com/groovy/groovy-eclipse/issues/724): Import all does not work for long packages
- [725](https://github.com/groovy/groovy-eclipse/issues/725): Problem marker decorations missing in Project Explorer
- [729](https://github.com/groovy/groovy-eclipse/issues/729): Groovy AST Viewer does not populate with current editor's AST when initially opened
- [731](https://github.com/groovy/groovy-eclipse/issues/731): Organize imports drops static alias when static star is also present
- [732](https://github.com/groovy/groovy-eclipse/issues/732): Organize imports drops same-named static imports from separate types/packages
- [733](https://github.com/groovy/groovy-eclipse/issues/733): Trait applied to interface with generic cause compile error
- [736](https://github.com/groovy/groovy-eclipse/issues/736): Cannot run all spock tests in a directory
- [737](https://github.com/groovy/groovy-eclipse/issues/737): With eclispe groovy plugin 3.x we can't compile our project anymore
- [738](https://github.com/groovy/groovy-eclipse/issues/738): Convert to property action generates incorrect property names for getABCXyz() style methods
- [744](https://github.com/groovy/groovy-eclipse/issues/744): Error visiting method with type annotation
- [745](https://github.com/groovy/groovy-eclipse/issues/745): DSLD does not support array class literals for param and return types
- [746](https://github.com/groovy/groovy-eclipse/issues/746): DSLD improve support for generics in method param and return types


## Update Sites

Use one of the following update sites depending on your version of Eclipse:
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.1.0/e4.9
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.1.0/e4.8
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.1.0/e4.7

Archives of these update sites are also available:
- [org.codehaus.groovy-3.1.0.xx-201810221923-e49-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.1.0/e4.9/org.codehaus.groovy-3.1.0.xx-201810221923-e49-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.1.0.xx-201810221859-e48-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.1.0/e4.8/org.codehaus.groovy-3.1.0.xx-201810221859-e48-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.1.0.xx-201810221704-e47-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.1.0/e4.7/org.codehaus.groovy-3.1.0.xx-201810221704-e47-RELEASE-updatesite.zip)



# 3.0.0

Greclipse 3.0.0 was released on August 2nd 2018.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 2.6a4 *new*
- Groovy 2.5.1
- Groovy 2.4.15

Java 8 is the new minimum supported runtime.  Support for Groovy 1.8 through 2.3 has been dropped.

The new Parrot Parser is part of Groovy 2.6+; it can be enabled in 2.6 by setting the `groovy.antlr4` system property to `true`.  Error recovery is not yet implemented in the new parser, so edited sources may generate more errors than usual and features like content assist may fail on incomplete expressions.

#### Support for Ant, Groovy Shell and Groovy Console

Groovy 2.5+ has replaced the monolithic `groovy-all` jar with a modular approach.  This has forced the hand of GDT a bit; built-in support for Ant, Groovy Shell and Groovy Console have taken a bit of a step back.  Support remains unchanged if the Groovy 2.4 compiler is used.  Otherwise, the required libraries must be supplied on the project classpath.  This can be accomplished using Ivy/Maven/Gradle, `~/.groovy/lib` or by other means.
- Ant - [groovy-ant](https://search.maven.org/#artifactdetails%7Corg.codehaus.groovy%7Cgroovy-ant%7C2.5.1%7Cjar) and its dependencies
- Groovy Shell - [groovy-groovysh](https://search.maven.org/#artifactdetails%7Corg.codehaus.groovy%7Cgroovy-groovysh%7C2.5.1%7Cjar) and its dependencies
- Groovy Console - [groovy-console](https://search.maven.org/#artifactdetails%7Corg.codehaus.groovy%7Cgroovy-console%7C2.5.1%7Cjar) and its dependencies

### Support for new versions of Eclipse
- Eclipse Photon (4.8.0)
- Eclipse Oxygen (4.7.3a)

Support for Eclipse 3.7 through 4.6 has been dropped.

### Support for Java 10

As of Eclipse [Oxygen SR3a](http://www.eclipse.org/eclipse/news/4.7.3a/#JDT) and [Photon](https://www.eclipse.org/eclipse/news/4.8/jdt.php#Java10), Java 10 is fully supported within the IDE.  It can be combined with any supported version of Groovy.  Modulepath entries are not yet supported for Groovy sources; classpath entries work as expected.  `var` keyword support is coming in Groovy 3.

### Support for [test sources](https://www.eclipse.org/photon/noteworthy/index.php#java-views-and-dialogs) classpath attributes in Photon

Within the *Groovy Libraries* classpath container, the `groovy-test` jar from Groovy 2.5+ is marked as "Visible only for test sources".  Maven support (m2e) marks `src/test/groovy` as "Contains test sources".

![test sources](images/3.0.0/test-attribute.png)

The test sources feature offers an interesting opportunity for Groovy AST transforms, extension methods, etc. -- since a two-stage build process now exists within a single project.  In the past, if you wanted to create and use AST transforms, it was recommended to use 2 separate projects.  In Eclipse Photon, AST transforms could be defined in a non-test source folder and applied in a test source folder of the same project.

### Move "Groovy Type Checking" submenu items to "Groovy" submenu

The project context menu has been consolidated, reorganized and updated.

![Groovy submenu](images/3.0.0/groovy-submenu.png)

In previous releases, the two separate submenus looked like this:

![Groovy submenu (old)](images/3.0.0/groovy-old-submenu.png)

![Groovy Type Checking submenu (old)](images/3.0.0/groovy-stc-submenu.png)

### Improvements to Compiler Configuration support

Compiler config script is no longer applied to project resources outside of source folders as well as non-compiled sources (see *Groovy > Compiler > Groovy Script Folders*).  By default, this means any *.dsld and *.gradle scripts will not have the project's config script applied.  And it should mean the config script is not applied to itself any longer, making editing of the script much easier.  Content Assist and Organize Imports also show improved support for the addition of imports through compiler configuration.

### Improvements to Debugger perspective

Several usability improvements have been made for debugging.  Class creation breakpoints and field read/write watchpoints have been implemented.  Breakpoints can be set for Groovy classes in the Class File Viewer.  Method enter/exit breakpoints have been fixed.  Debug commands Run to Line (Ctrl+R) and Step into Selection (Ctrl+F5) have been fixed.

![Breakpoint types](images/3.0.0/breakpoints.png)

### Improvements to code completion of constructors and methods

Each of the Groovy content assist preferences and the most popular/relevant Java content assist preferences have been tried in combination to ensure support in the Groovy editor is on par with the JDT.  The two-state preference "Use guessed arguments for method calls" has been replaced by three-state preference "Fill method arguments and show guessed arguments" provided by JDT.  A convenient link has been added to the *Groovy > Editor > Content Assist* preference page to get to Java's *Content Assist* preferences.

Constructors can now be completed with or without argument insertion or guessing.  Necessary import statements or qualifiers are inserted.  And anonymous inner classes can be started quickly by triggering a constructor proposal with `{`.  Methods that have a SAM type for their last parameter can be completed with a Closure literal that includes parameters matching the SAM signature by triggering a proposal with `{`.  Named argument completions do not include trailing ", " any more.  The tables below summarize Java and Groovy behavior with different preference and triggering combinations.

![Completions for construtors](images/3.0.0/content-assist-constructors.png)

![Completions for sort method](images/3.0.0/content-assist-methods1.png)

![Completions for sort method](images/3.0.0/content-assist-methods2.png)

#### Improvements to code completion of `groovy.lang.Closure` parameters

Methods with a trailing closure received a code completion boost as well.  In more cases, a closure literal is inserted in idiomatic fashion -- "Place trailing closure arguments after closing parenthesis" is now on by default -- to encourage Groovy coding practices.  The "it" parameter has been removed and replaced with smarter cursor positioning and selection, saving keystrokes and supporting the builder pattern.

![Completions for collect method](images/3.0.0/content-assist-collect1.png)

![Completions for collect method](images/3.0.0/content-assist-collect2.png)

### Improvements to `groovy.lang.DelegatesTo` and `groovy.transform.stc.ClosureParams` support

Support for `@DelegatesTo(type='pack.Type')` was completed.  All forms of this annotation should work properly now.

![Completions for DelegatesTo annotation](images/3.0.0/delegates-to-type.png)

Support for `@ClosureParams(value=SomeHint, options=[...])` has been added.  The `conflictResolutionStrategy` attribute is not yet supported.

![Completions for ClosureParams annotation](images/3.0.0/closure-params-simple-type.png)

![Completions for ClosureParams annotation](images/3.0.0/closure-params-generic-type.png)

### Improvements to Extension Method (aka DGM) discovery

In conjunction with the changes to use `@DelegatesTo` and `@ClosureParams` to replace static lists with runtime discovery of type information, Default Groovy Methods (DGMs) are now being discovered from each project's classpath.  This allows changes to DGMs between Groovy versions to be seen and leveraged.  And third-party DGMs now have first-class support in content assist and type inferencing.

### Improvements to DSLDs for built-in AST transforms

![DSLD suggestions for NamedVariant AST transform](images/3.0.0/dsld-for-named-variant.png)

![DSLD suggestions for Newify AST transform](images/3.0.0/dsld-for-newify-pattern.png)

### Improvements to type inferencing and semantic highlighting

#### Conditional or terminal blocks with assignments

```groovy
def m1(def x) {
  def cl = { ->
    x = 1
  }
  x // typeof(x) == Object because Closure is not executed
}
def m2(def x) {
  if (predicate()) {
    x = 1
    return 0
   }
  x // typeof(x) == Object because conditional block does not share path here
}
def m3(def x) {
  if (x instanceof CharSequence) {
    x = Integer.valueOf(x) // typeof(x) == CharSequence
  }
  x // typeof(x) == LUB(Object,Integer)
}
def m4(def x) {
  if (predicate()) {
    x = ''
  } else {
    x = new StringBuffer()
  }
  x // typeof(x) == LUB(String,StringBuffer)
}
```

#### Methods from `java.lang.Class` and `java.lang.Object`

Method `toString` was inferencing as `Class.toString()` in:
```groovy
String[] arr = ...
def str = Arrays.toString(arr)
```

Method `getMethod` was showing as unknown (underlined) in:
```groovy
def m = String.getMethod('toLowerCase')
```

Property `superclass` was showing as unknown (underlined) even though hover shows javadoc for `Class.getSuperclass` in:
```groovy
Class clazz = String
def parent = clazz.superclass
```

Method call `Chars.equals` was showing as unknown (underlined) and hover showed javadoc for `Object.equals` in:
```groovy
class Chars {
  static boolean equals(char[] a, char[] b) {
  }
  static void main(char[] x, char[] y) {
    if (Chars.equals(x, y)) {
    }
  }
}
```

#### SAM types and `groovy.lang.Closure` literals

SAM types in assignments, coercions and method parameters can be used to determine closure parameter types.

```groovy
@FunctionalInterface
interface Sam {
  int meth(int a, Long b, java.util.regex.Pattern c);
}

def util(Sam s) {}

// for each: typeof(a) == int, typeof(b) == Long, typeof(c) == Pattern
util { a, b, c -> ... }
Sam type = { a, b, c -> ... }
def type = { a, b, c -> ... } as Sam
```

#### Return type from `groovy.lang.Closure`

The type of `arr` is dependent on the return type of the closure expression. `length`, `group`, and `matches` were showing as unknown (underlined) in:
```groovy
Matcher[] meth() {}
def arr = with {
  return meth()
}
arr.length
arr[0].group(0)
arr[0].matches()
```

#### Traditional varargs and pseudo-varargs (last param is array) methods

Variadic method call with multiple overloads was showing as first overload, not best match in:

```groovy
Arrays.sort() // sort(Object[])
Arrays.sort(new Object()) // sort(Object[])
```

### Content assist for array length

Implicit "length" field for arrays is available as a code completion and correctly inferences as type `int`.

### Content assist for inner types and enum constants

Content assist for inner classes and enum constants has been improved, including discovery with or without outer-class qualifiers.  Code completion includes necessary imports or qualifiers depending on content assist preference.

### Content assist for catch and throws clauses

Throwable types received a relevance boost for content assist within `catch` and `throws` clauses.

### Content assist for assignment expressions

Content assist for non-declaration assignment expressions has been improved; parser error recovery has been added.  This includes the combined operation assignments like `+=`, `&=`, etc.  An assignment like `foo = |` or `foo += |` now supports correct code completion proposals.

### Content assist for ternary operator expressions

Content assist for ternary operator expressions (`? :`) has been improved to allow completion proposals for `def str = condition ? String.val|`.  Previously this would have caused an unrecoverable parser error, preventing content assist proposals.


## Resolved Issues
- [328](https://github.com/groovy/groovy-eclipse/issues/328): Formatter not wrapping function calls
- [359](https://github.com/groovy/groovy-eclipse/issues/359): Missing code assist while typing a ternary operator
- [365](https://github.com/groovy/groovy-eclipse/issues/365): Code assist does not add necessary qualifier for use of constant in type annotation
- [367](https://github.com/groovy/groovy-eclipse/issues/367): Guessed enum values proposed without qualification when invoking a method
- [369](https://github.com/groovy/groovy-eclipse/issues/369): Add import or organize imports choice dialog not restricted to annotation types when proposing choices for an annotation
- [370](https://github.com/groovy/groovy-eclipse/issues/370): Fix compatibility between Buildship/Gradle and Groovy 2.5
- [374](https://github.com/groovy/groovy-eclipse/issues/374): Code assist does not add necessary "this" qualifier when completing property proposals in static context
- [403](https://github.com/groovy/groovy-eclipse/issues/403): Import not added when using a nested class in current package
- [404](https://github.com/groovy/groovy-eclipse/issues/404): No map-style constructor code assist with nested class
- [405](https://github.com/groovy/groovy-eclipse/issues/405): Wrong code navigation with switch and def
- [409](https://github.com/groovy/groovy-eclipse/issues/409): No code assist on map-style constructor call for property values
- [410](https://github.com/groovy/groovy-eclipse/issues/410): Code assist completion with "{" and method with Closure as last argument
- [412](https://github.com/groovy/groovy-eclipse/issues/412): Add support for Groovy 2.6
- [414](https://github.com/groovy/groovy-eclipse/issues/414): Add support for @ClosureParams in type inferencing
- [415](https://github.com/groovy/groovy-eclipse/issues/415): Improve support for @DelegatesTo in type inferencing
- [418](https://github.com/groovy/groovy-eclipse/issues/418): Fix code completion for qualified elements in annotation
- [419](https://github.com/groovy/groovy-eclipse/issues/419): Limit type proposals for Class<T> annotation elements to T or subtypes of T
- [420](https://github.com/groovy/groovy-eclipse/issues/420): Fix code hover/select for anon. inner override of varargs method
- [426](https://github.com/groovy/groovy-eclipse/issues/426): Code completion proposals for Throwable types should have higher relevance within catch parameter
- [428](https://github.com/groovy/groovy-eclipse/issues/428): Content assist proposal that adds import fails if config script or AST transform adds imports
- [430](https://github.com/groovy/groovy-eclipse/issues/430): Incorrect organize imports result with config script or AST transform that adds static on-demand import
- [435](https://github.com/groovy/groovy-eclipse/issues/435): Import favorite completions do not respect some Content Assist preferences
- [438](https://github.com/groovy/groovy-eclipse/issues/438): Code completion for enum constant does not add necessary import or qualifier
- [442](https://github.com/groovy/groovy-eclipse/issues/442): Class rename does not update generic references
- [445](https://github.com/groovy/groovy-eclipse/issues/445): Named argument completion for methods with Closure as last parameter may produce syntax error
- [451](https://github.com/groovy/groovy-eclipse/issues/451): Closure completion proposals missing for method pointer expression
- [452](https://github.com/groovy/groovy-eclipse/issues/452): Code select missing for type in map constructor expression
- [455](https://github.com/groovy/groovy-eclipse/issues/455): Add support for argument guessing in constructor completions
- [456](https://github.com/groovy/groovy-eclipse/issues/456): Constructor and method context display not working
- [460](https://github.com/groovy/groovy-eclipse/issues/460): Add support for inner type completions on qualified name expressions
- [461](https://github.com/groovy/groovy-eclipse/issues/461): Add support for inner type completions on partially-qualified expressions w/o supporting import
- [468](https://github.com/groovy/groovy-eclipse/issues/468): Find type references missing coercion expression
- [470](https://github.com/groovy/groovy-eclipse/issues/470): Method context proposals not shown for static method call expressions
- [473](https://github.com/groovy/groovy-eclipse/issues/473): No warning for source unit with missing package statement
- [474](https://github.com/groovy/groovy-eclipse/issues/474): Add parser recovery for incomplete static import statement
- [475](https://github.com/groovy/groovy-eclipse/issues/475): Do not propose synthetic closure types
- [478](https://github.com/groovy/groovy-eclipse/issues/478): Code assist does not add necessary qualifier for use of inner type in type annotation
- [482](https://github.com/groovy/groovy-eclipse/issues/482): Do not propose non-static members in static imports
- [486](https://github.com/groovy/groovy-eclipse/issues/486): Move "Groovy Type Checking" submenu items to "Groovy" submenu
- [489](https://github.com/groovy/groovy-eclipse/issues/489): Map-style contructor call not shown in call hierarchies
- [490](https://github.com/groovy/groovy-eclipse/issues/490): Remove trailing ", " from map-style constructor call named argument proposals
- [492](https://github.com/groovy/groovy-eclipse/issues/492): Groovlets causing "The declared package "" does not match the expected package" warning
- [502](https://github.com/groovy/groovy-eclipse/issues/502): Unrecognized static method call from within closure
- [506](https://github.com/groovy/groovy-eclipse/issues/506): Code select and semantic highlight of DGSM with non-static object expression is missing
- [511](https://github.com/groovy/groovy-eclipse/issues/511): Semantic highlight of static method in GString is off by one
- [512](https://github.com/groovy/groovy-eclipse/issues/512): Semantic highlight of static method is that of category method
- [519](https://github.com/groovy/groovy-eclipse/issues/519): Constent UI freeze - unhandled event loop exception makes editor unusable
- [520](https://github.com/groovy/groovy-eclipse/issues/520): Incorrect semantic highlight of field reference in field initializer expression
- [521](https://github.com/groovy/groovy-eclipse/issues/521): Improve flow typing support for closures, instanceof and terminal blocks
- [522](https://github.com/groovy/groovy-eclipse/issues/522): Improve flow typing support for conditional blocks
- [523](https://github.com/groovy/groovy-eclipse/issues/523): Improve flow typing support for methods with closure parameters
- [524](https://github.com/groovy/groovy-eclipse/issues/524): Fix code hover/select for array length field
- [525](https://github.com/groovy/groovy-eclipse/issues/525): Fix type inference for static toString methods (and others found on java.lang.Class)
- [538](https://github.com/groovy/groovy-eclipse/issues/538): Fix type inferencing for variadic Class methods
- [539](https://github.com/groovy/groovy-eclipse/issues/539): Fix type inferencing of static member imports that also are DGM names
- [544](https://github.com/groovy/groovy-eclipse/issues/544): Cannot add breakpoints in groovy class from jar file
- [545](https://github.com/groovy/groovy-eclipse/issues/545): Incorrect semantic highlight of static import property access
- [546](https://github.com/groovy/groovy-eclipse/issues/546): Remove local AST transform filtering/switching
- [549](https://github.com/groovy/groovy-eclipse/issues/549): performing organize imports results in error
- [551](https://github.com/groovy/groovy-eclipse/issues/551): Array length field completion proposal is missing
- [552](https://github.com/groovy/groovy-eclipse/issues/552): Load the Default Groovy Method types from project classpath
- [557](https://github.com/groovy/groovy-eclipse/issues/557): Add support for Run To Line in debugger
- [558](https://github.com/groovy/groovy-eclipse/issues/558): Add support for class load breakpoints
- [559](https://github.com/groovy/groovy-eclipse/issues/559): Add support for field read/write breakpoints (aka watchpoints)
- [560](https://github.com/groovy/groovy-eclipse/issues/560): Fix support for method enter/exit breakpoints
- [564](https://github.com/groovy/groovy-eclipse/issues/564): Failed to bootstrap GroovyClassLoaders when trying to open build.gradle file in non-Groovy Gradle master project with Groovy editor
- [582](https://github.com/groovy/groovy-eclipse/issues/582): Workspace search breaks when running on openjdk-10
- [584](https://github.com/groovy/groovy-eclipse/issues/584): Exception formatting a simple file
- [588](https://github.com/groovy/groovy-eclipse/issues/588): Improve SAM type closure parameter type inferencing
- [592](https://github.com/groovy/groovy-eclipse/issues/592): Getting code=10053 error while installing groovy-eclipse on Eclipse IDE (Oxygen) for Eclipse Committers
- [593](https://github.com/groovy/groovy-eclipse/issues/593): Add completion support for new pattern attribute of Newify AST transform
- [594](https://github.com/groovy/groovy-eclipse/issues/594): Java refactoring leads to OOM
- [595](https://github.com/groovy/groovy-eclipse/issues/595): Fix type inference for static equals methods (and others found on java.lang.Object)
- [596](https://github.com/groovy/groovy-eclipse/issues/596): Fix parameter completion proposals in empty method body
- [597](https://github.com/groovy/groovy-eclipse/issues/597): DSLD meta methods and properties not restricted to free-variable position
- [598](https://github.com/groovy/groovy-eclipse/issues/598): DSLD: AssignedVariable pointcut does not match at a start of an assigned closure
- [600](https://github.com/groovy/groovy-eclipse/issues/600): DSLD: AssignedVariable pointcut does not match in non-declaring assignment
- [602](https://github.com/groovy/groovy-eclipse/issues/602): DSLD pointcut hasArgument does not support variable expression name matching
- [604](https://github.com/groovy/groovy-eclipse/issues/604): Add content assist for @NamedVariant, et al.
- [605](https://github.com/groovy/groovy-eclipse/issues/605): Fix type inference of local variables vs. DSLD contributions
- [613](https://github.com/groovy/groovy-eclipse/issues/613): DSLD: Context information popup highlights wrong parameter name in case of a trailing closure
- [616](https://github.com/groovy/groovy-eclipse/issues/616): NullPointerException preventing Groovy compilation
- [619](https://github.com/groovy/groovy-eclipse/issues/619): NPE in TraitHelper.isTrait
- [621](https://github.com/groovy/groovy-eclipse/issues/621): Fix type inference for class instance methods when accessed as properties
- [623](https://github.com/groovy/groovy-eclipse/issues/623): DSLD method proposals with positional and optional parameters showing incorrect name-type pairings
- [625](https://github.com/groovy/groovy-eclipse/issues/625): Trailing closure content assist pref can produce strange replacement
- [626](https://github.com/groovy/groovy-eclipse/issues/626): Trailing closure and use closure literals content assist prefs together produce strange selection
- [627](https://github.com/groovy/groovy-eclipse/issues/627): Compiler config script should not apply to filtered scripts (incl. *.dsld and *.gradle)
- [628](https://github.com/groovy/groovy-eclipse/issues/628): Documentation of DSLD not shown with Eclipse Photon
- [629](https://github.com/groovy/groovy-eclipse/issues/629): Import source positions are inconsistent with JDT
- [633](https://github.com/groovy/groovy-eclipse/issues/633): Fix content assist for method with Closure as last param and '{' as trigger character
- [636](https://github.com/groovy/groovy-eclipse/issues/636): Organize imports does not remove explicit import that can be satisfied by config script import
- [638](https://github.com/groovy/groovy-eclipse/issues/638): Fix DSLD type inferencing for map keys
- [643](https://github.com/groovy/groovy-eclipse/issues/643): Fix content assist for constructor with Closure as last param
- [644](https://github.com/groovy/groovy-eclipse/issues/644): Fix type inferencing for pseudo-varargs method like Arrays.toString
- [645](https://github.com/groovy/groovy-eclipse/issues/645): DSLD annotatedBy pointcut does not account for collector annotations
- [646](https://github.com/groovy/groovy-eclipse/issues/646): Fix type inferencing for multiple method overloads (static and non-static)
- [647](https://github.com/groovy/groovy-eclipse/issues/647): Organize imports does not retain type import used to disambiguate multiple star imports
- [648](https://github.com/groovy/groovy-eclipse/issues/648): Position of meminitial and memmax on comand line
- [650](https://github.com/groovy/groovy-eclipse/issues/650): Fix content assist for DSLD method with SAM type as last param and '{' as trigger character
- [651](https://github.com/groovy/groovy-eclipse/issues/651): Mock field proposed for setter has void type
- [653](https://github.com/groovy/groovy-eclipse/issues/653): Add support for code select of anonymous inner class type name
- [657](https://github.com/groovy/groovy-eclipse/issues/657): Fix type inferencing for resolve strategy Closure.DELEGATE_ONLY
- [658](https://github.com/groovy/groovy-eclipse/issues/658): Fix DSLD type inferencing for resolve strategy != Closure.DELEGATE_FIRST


## Update Sites

Use one of the following update sites depending on your version of Eclipse:

- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.0.0/e4.8
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.0.0/e4.7

Archives of these update sites are also available:

- [org.codehaus.groovy-3.0.0.xx-201808011942-e48-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.0.0/e4.8/org.codehaus.groovy-3.0.0.xx-201808011942-e48-RELEASE-updatesite.zip)
- [org.codehaus.groovy-3.0.0.xx-201808021626-e47-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/3.0.0/e4.7/org.codehaus.groovy-3.0.0.xx-201808021626-e47-RELEASE-updatesite.zip)



# 2.9.2

Greclipse 2.9.2 was released on January 4th 2018.

## New and Noteworthy

### Support for new versions of Groovy
- Groovy 2.5.0 *new*
- Groovy 2.4.13 *new*
- Groovy 2.3.11
- Groovy 2.2.2
- Groovy 2.1.9
- Groovy 2.0.8
- Groovy 1.8.9

InvokeDynamic flavor included starting with 2.5.  Package exports in bundle manifests have been corrected.  Several past fixes have been backported to all supported runtimes.  Source jars for embedded BSF and Ivy jars have been added where missing and the linkages are made properly so Eclipse sees them.

### Support for new versions of Eclipse
- Eclipse Photon (4.8) *pending*
- Eclipse Oxygen (4.7)
- Eclipse Neon (4.6)
- Eclipse Mars (4.5)

All other supported versions were patched up to the most recent state of their respective maintenance branches.

### Support for Java 9 and JUnit 5

As of Eclipse [Oxygen SR1a](http://www.eclipse.org/eclipse/news/4.7.1a/#JDT) and [Photon M3](http://www.eclipse.org/eclipse/news/4.8/M3/#JDT), Java 9 and JUnit 5 are fully supported within the IDE.  Either can be combined with any supported version of Groovy.

### All plug-in tests migrated to JUnit 4

Test cases can be run individually.  Set up and tear down chains are easy to understand.  `@Ignore`, `@NotYetImplemented` and `@Parameterized` are supported for tests.  And all the other benefits of JUnit 4 over JUnit 3.8 are available.

### UI plug-in tests migrated to Groovy

Closures.  List and map literals.  Multi-line strings for inline Groovy/Java sources.  And all the other benefits of Groovy.

### Icons for files, views, wizards, features, and the editor tab

![Icon comparisons](images/2.9.2/icons-and-overlays.png)

JDT overlay icons are used on source file icons to provide a familiar look and feel.  Overlays are applied to the lower-left corner to leave room for other decorations like class type (upper-right corner -- abstract, interface, etc.) and source control status (lower-right corner).

### Preferences layout and persistence

Many of the Groovy preference nodes have been moved under Editor.  Individual content assist preferences have been moved from Groovy to Content Assist and have been reworded for improved clarity of purpose.

![Workspace preferences changes](images/2.9.2/preferences-content-assist.png)

Persistence of the global Groovy Classpath Container preference has been fixed.  Restore Defaults on the project's Groovy Compiler page works properly for any permutation of preference values.  JUnit monospace font preference has been restored to working condition.

### Organize Imports clean-up action

Organize Imports (Ctrl+Shift+O) has been stabilized and now works for types appearing in many more places in a source file, incl. casts, coercions, generics, annotations, throws clauses, catch parameters, for-each parameters, etc.  Also, support for static imports has been added.  Organize Imports can viably be enabled as a Save Action for a project now.  It will not run if the source unit has a syntax error.

### Previews for all quick assists

Groovy Editor quick assists (Ctrl+1) show a preview of the proposed change to prevent you from being surprised.  The preview pane is the same as the Java Editor provides for many of its quick assists.  Insertions are indicated with boldface.

![Quick Assist Preview for Extract to local variable](images/2.9.2/quick-assist-preview.png)

### Add Import for selection editor action

Add Import (Ctrl+Shift+M) has been fully realized.  This action converts a fully-qualified expression like `java.util.regex.Pattern.compile('123')` to `import static java.util.regex.Pattern.compile` and `compile('123')`.  And it can be used to look up unresolved types and present a choice dialog in the case of multiple matches.  Add Import now respects your import order and semicolon preferences as well.

### Convert accessor to property editor action and quick assist

Replace method call with property expression (Ctrl+Shift+,) has been added to the *Groovy Editor > Source* context menu as well as the quick assist menu.  This action converts `foo.getBar()` to `foo.bar` and `foo.setBar(X)` to `foo.bar = X`.

### Convert `def` to inferred type quick assist

Replace dynamic type (aka `def` keyword) with inferred type has been added to the quick assist menu.  This new action leverages the power of the type inferencing engine.  The declared type may be many steps removed from your local variable, so it may be quicker to type def and then use the quick assist.

![Quick Assist for Replace with inferred type](images/2.9.2/inferred-type-quick-assist.png)

### Convert local variable to field support for scripts

Quick assist for converting local variable declarations to field declarations has been enhanced to convert locals to fields in scripts using the `@Field` transform.

### Convert to multi-line string support for concatenation sequences

Quick assist for converting single-line string literals has been enhanced to convert a string concatenation sequence to a multi-line string as well.  Simply select the sequence (or place the caret adjacent to the last + operator) and choose "Convert to multi-line string" from the Quick Assist (Ctrl+1) menu.  If the selected expression includes any non-string expressions, they will be inlined into a multi-line GString expression and embedded newline characters will cause the multi-line string to start a new line.

So, for example:

        'one\n' +
        'two\n' +
        System.currentTimeMillis()

becomes:

       """one
       two
       ${System.currentTimeMillis()}"""

### Support for Compiler Configuration

Support for per-project compiler config scripts has been added to the Eclipse UI, Eclipse CLI and Maven compilers.  This replaces the unpublished and experimental property-based `greclipse.extraImports` and `greclipse.customizerClassesList` features.

![Groovy compiler project preferences](images/2.9.2/compiler-project-prefs.png)

![Groovy compiler configuration script](images/2.9.2/compiler-config-script.png)

This example leverages the automatic import of `CompilerCustomizationBuilder`'s static member `withConfig` -- available since Groovy 2.1.  More examples of compiler configuration are discussed in the [Groovy 1.8](http://groovy-lang.org/releasenotes/groovy-1.8.html#Groovy18releasenotes-Compilationcustomizers) and [Groovy 2.1](http://groovy-lang.org/releasenotes/groovy-2.1.html#Groovy21releasenotes-Compilerconfigurationscript) release notes.

**Note:** Before editing your config script, you may want to disable it for the project or use the plain-text editor.  The Groovy Editor will apply the script even when editing the script itself.

### Support for Type Filters, Content Assist Favorites, and Build Access Rules

Support for JDT's classpath features has been improved.  Java Type Filters (*Window > Preferences > Java > Appearance > Type Filters*) are fully supported in the Groovy Editor when performing content assist or organizing imports.  Favorites (*Window > Preferences > Java > Editor > Content Assist > Favorites*) are also supported for content assist of variable expressions.  Lastly, [Build Access Rules](http://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.pde.doc.user%2Fguide%2Ftools%2Feditors%2Fmanifest_editor%2Faccess_rules.htm) inclusions and exclusions are supported when resolving types.

### Improvements to `groovy.lang.DelegatesTo` annotation support

Previous releases supported the basic `@DelegatesTo(Type)` form for improved editor support of methods that accept a `Closure`.  The `@DelegatesTo` attributes `value=DelegatesTo.Target`, `target='name'`, `strategy=n` and `genericTypeIndex=n` are all supported.  `type='pack.Type'` support is stubbed out, but not finished.  *Note*: `@ClosureParams` remains unsupported.

### Improvements to source folding

Rules for source folding have been fixed or enhanced to support folding of static initializers, multi-line closures, and multi-line comments within scripts.

![Folding of closures and initializers](images/2.9.2/folding-example1.png)

![Folding of script comments and members](images/2.9.2/folding-example2.png)

### Improvements to script outline

Grapes can be seen in the Outline view.  Toolbar filters have been enabled to match the Java view.  Script members are more accurately represented.

![Outline view of script grapes and members](images/2.9.2/outline-grapes.png)

### Improvements to type inferencing and semantic highlighting

The type inferencing/code visitation engine has received a number of upgrades.  Code hover/select works for most occurrences of a type, field, method or property in a source file.  Code hover on packages in fully-qualified names has been added.  Code hover/select on keywords and operators has been suppressed.  Support for `@TypeChecked` and `@CompileStatic` transformations has been improved.  In general, code hover/select should now work in the Groovy Editor much the same as it does in the Java Editor.

The improvements to inferencing/visitation have a trickle down effect on many related features, including Semantic Highlighting, Content Assist, Quick Assist, Refactoring and more.  Specifically for highlighting, support for a number of syntax elements has been added, fixed or improved:
- traits
- number literals
- map constructors
- anon. inner classes
- closures in closures
- annotation attributes
- fields versus accessors
- parameters and variables
- category (aka Groovy) methods
- methods accessed as properties
- overloaded and `@Memoized` methods
- `@Lazy` and script `@Field` fields, incl. initializers
- `@CompileStatic` and `@TypeChecked` classes and methods

![Semantic highlighting 2.9.2 versus 2.9.1](images/2.9.2/semantic-highlighting.png)

This sample compares 2.9.2 (on the left) to 2.9.1 (on the right). There are differences on most lines.  Notice especially in the Date map constructor that 2.9.2 shows the `year` and `month` properties as deprecated and the `day` property as unknown.  And in the same block, `use` and `daylightSavingsOffset` are indicated as category methods, not just plain methods.

This next sample shows special highlighting of a regular expression with inline comments -- available for slashy and dollar-slashy strings.

![Semantic highlighting of regular expressions](images/2.9.2/regexp-comments.png)

### Improvements to DSLDs for built-in AST transforms

![DSLD suggestions for Category AST transform](images/2.9.2/dsld-for-category.png)

![DSLD suggestions for Newify AST transform](images/2.9.2/dsld-for-newify1.png)

![DSLD suggestions for Newify AST transform](images/2.9.2/dsld-for-newify2.png)

![DSLD suggestions for SelfType AST transform](images/2.9.2/dsld-for-selftype.png)

![DSLD suggestions for Sortable AST transform](images/2.9.2/dsld-for-sortable.png)

![DSLD suggestions for Singleton AST transform](images/2.9.2/dsld-for-singleton.png)

Concurrent modification exceptions in the DSLD subsystem have been corrected with proper synchronization of data structures.

### Annotations included in JDT model

Prior versions of Greclipse had a few special-case checks to support `@Test` and `@RunWith` for JUnit/Spock.  But most annotations on Groovy types, fields, and methods were not visible to the JDT tooling.  In this release, all annotations are represented fully in the JDT model.  This allows full support for errors/warnings against annotations, as well as suppressions using `@SuppressWarnings`.  And things like null safety checks (`@NonNull`, `@Nullable`, etc.) work properly.

### Content assist for annotations

Annotation types can be completed starting from just an `@`.  Attribute names and values can be completed within an annotation's parentheses.  And annotation collector annotations are recognized as annotations for content assist and type inferencing -- once compiled they are actually plain classes in the type system.

![Content assist for annotations](images/2.9.2/annotation-content-assist.png)

Previously, `CompileDynamic` would not be listed in content assist for an annotation context and it would have shown with a C icon in content assist for a type.

### Content assist for assignment statements

Content assist for local variable assignment statements has been improved to allow completion proposals for `Type name = |`.  Previously this would have caused an unrecoverable parser error, preventing content assist proposals.

### Content assist for method pointer and field access operators

Content assist for method pointers (`.&` operator) has been added and direct field access (`.@` operator) has been improved.

![Content assist for method pointers](images/2.9.2/method-pointer-content-assist.png)

### Content assist templates

Built-in templates for use blocks, JUnit 4, and GContracts have been added.  Duplicate ID issues have been fixed.

## Resolved Issues
- [400](https://github.com/groovy/groovy-eclipse/issues/400): Document how to use compiler config script in maven
- [402](https://github.com/groovy/groovy-eclipse/issues/402): Missing reference in Call Hierarchy (probably due to the use of generics)
- [401](https://github.com/groovy/groovy-eclipse/issues/401): Using source 1.8 triggers a Java 9 dependency and fails compilation
- [398](https://github.com/groovy/groovy-eclipse/issues/398): Working set references broken in setup
- [388](https://github.com/groovy/groovy-eclipse/issues/388): Missing incoming/outgoing decorations in Synchronize View for Groovy files
- [373](https://github.com/groovy/groovy-eclipse/issues/373): Invalid reference detected by Call Hierarchy
- [393](https://github.com/groovy/groovy-eclipse/issues/393): "Assign statement to new local variable" quickfix producing a compilation error when "return" is present
- [387](https://github.com/groovy/groovy-eclipse/issues/387): Type inference problem on sort().each()
- [371](https://github.com/groovy/groovy-eclipse/issues/371): Missing code assist in static method with @CompileStatic
- [379](https://github.com/groovy/groovy-eclipse/issues/379): Import not updated for nested enum class
- [372](https://github.com/groovy/groovy-eclipse/issues/372): Wrong call detected on Date.parse(String, String)
- [383](https://github.com/groovy/groovy-eclipse/issues/383): Field initializer anonymous inner class fouling up type inferencing / semantic highlighting
- [378](https://github.com/groovy/groovy-eclipse/issues/378): Method not recognized when invoked from an anonymous inner class
- [377](https://github.com/groovy/groovy-eclipse/issues/377): Nested closure loses reference to delegate of the outer closure
- [155](https://github.com/groovy/groovy-eclipse/issues/155): Upon save of editor: "Save Failed: assertion failed"
- [368](https://github.com/groovy/groovy-eclipse/issues/368): Wrong method call detected when chaining two calls
- [375](https://github.com/groovy/groovy-eclipse/issues/375): Conflict with servlet-api
- [366](https://github.com/groovy/groovy-eclipse/issues/366): Wrong detection of field vs setter access within closure
- [360](https://github.com/groovy/groovy-eclipse/issues/360): Missing code assist within 'with' closure in static method
- [293](https://github.com/groovy/groovy-eclipse/issues/293): Inconsistent code formatting of closures (with input parameters) assigned to instance fields
- [363](https://github.com/groovy/groovy-eclipse/issues/363): Wrong navigation for a delegate field inside a 'with' closure
- [362](https://github.com/groovy/groovy-eclipse/issues/362): Import declaration not added when requesting a constructor completion for a class in a different package
- [358](https://github.com/groovy/groovy-eclipse/issues/358): Camel-case code assist not working for property name completion in map-style constructor invocation
- [361](https://github.com/groovy/groovy-eclipse/issues/361): Missing code assist trigger with dot ('.') when referencing an object within a 'with' closure
- [357](https://github.com/groovy/groovy-eclipse/issues/357): Can't open Grails views: "Editor could not be initialized"
- [331](https://github.com/groovy/groovy-eclipse/issues/331): Missing suggestion for property name completion in map-style constructor invocation code assist
- [265](https://github.com/groovy/groovy-eclipse/issues/265): Add support for Java 9 to Groovy-Eclipse Maven plugin (aka batch compiler)
- [353](https://github.com/groovy/groovy-eclipse/issues/353): Support custom compiler annotations
- [343](https://github.com/groovy/groovy-eclipse/issues/343): Groovy JUnit test causes UI freeze when Run As context menu is opened
- [161](https://github.com/groovy/groovy-eclipse/issues/161): Add support for InvokeDynamic (indy)
- [344](https://github.com/groovy/groovy-eclipse/issues/344): Static type checking errors on maven compile
- [346](https://github.com/groovy/groovy-eclipse/issues/346): Wrong completion for constructor code on a generic class
- [347](https://github.com/groovy/groovy-eclipse/issues/347): Navigation not working
- [318](https://github.com/groovy/groovy-eclipse/issues/318): Eclipse Oxygen can not add Groovy-plugin along with Java 9
- [327](https://github.com/groovy/groovy-eclipse/issues/327): Eclipse 4.7 hangs on every modification of code in groovy editor
- [340](https://github.com/groovy/groovy-eclipse/issues/340): gmavenplus-plus plugin execution not covered since 1.6
- [339](https://github.com/groovy/groovy-eclipse/issues/339): UI Freezes
- [338](https://github.com/groovy/groovy-eclipse/issues/338): Slow Java Searches
- [335](https://github.com/groovy/groovy-eclipse/issues/335): Struggling to compile java code with annotation processor produced generated-sources
- [174](https://github.com/groovy/groovy-eclipse/issues/174): Issue GROOVY-6899 is present in currently deployed 2.4 compiler
- [138](https://github.com/groovy/groovy-eclipse/issues/138): Does not support annotationProcessors (in Maven POM)
- [332](https://github.com/groovy/groovy-eclipse/issues/332): No suggestion for map-style constructor invocation by code assist when the class being constructed is written in Java
- [330](https://github.com/groovy/groovy-eclipse/issues/330): Missing property suggestion in map-style constructor invocation code assist when such property is defined just by its setter
- [329](https://github.com/groovy/groovy-eclipse/issues/329): Missing Groovy references in Call Hierarchy and Search for References when method invoked through an interface
- [312](https://github.com/groovy/groovy-eclipse/issues/312): Step over continues to next breakpoint
- [325](https://github.com/groovy/groovy-eclipse/issues/325): Internal compiler error: java.lang.IllegalArgumentException building mixed Java 8 and Groovy 2.4
- [267](https://github.com/groovy/groovy-eclipse/issues/267): Assignment pointcut access inside DSLD
- [323](https://github.com/groovy/groovy-eclipse/issues/323): NullPointerException at JDTAnnotationNode.java:176 with Eclipse Neon
- [308](https://github.com/groovy/groovy-eclipse/issues/308): Compiler error for function with static return type
- [322](https://github.com/groovy/groovy-eclipse/issues/322): Refresh dependencies failed
- [192](https://github.com/groovy/groovy-eclipse/issues/192): src/test/groovy disappearing from the classpath when updating maven project
- [191](https://github.com/groovy/groovy-eclipse/issues/191): Groovy main/test folders not added as source folders
- [130](https://github.com/groovy/groovy-eclipse/issues/130): Import maven project in workspace: 'configure->convert to groovy project' not available
- [321](https://github.com/groovy/groovy-eclipse/issues/321): Unable to resolve groovy source in test files
- [320](https://github.com/groovy/groovy-eclipse/issues/320): Cannot switch groovy compiler level
- [317](https://github.com/groovy/groovy-eclipse/issues/317): "org.eclipse.core.runtime.InvalidRegistryObjectException: Invalid registry object" in Eclipse 4.7
- [319](https://github.com/groovy/groovy-eclipse/issues/319): Could not find jline in class path when Run As Groovy Shell
- [316](https://github.com/groovy/groovy-eclipse/issues/316): The 'Groovy Code Completions' proposal computer from the 'org.codehaus.groovy.eclipse.codeassist.completion' plug-in did not complete normally
- [315](https://github.com/groovy/groovy-eclipse/issues/315): Auto Complete Error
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
- [262](https://github.com/groovy/groovy-eclipse/issues/262): Unable to compile a maven project since groovy-eclipse feature update
- [261](https://github.com/groovy/groovy-eclipse/issues/261): Cannot complete the install because one or more required items could not be found
- [176](https://github.com/groovy/groovy-eclipse/issues/176): compiler lies about indirectly referenced type can not be resolved
- [166](https://github.com/groovy/groovy-eclipse/issues/166): Compiler does not respect Build Path Access Rules
- [136](https://github.com/groovy/groovy-eclipse/issues/136): Compiler fails on using Constants within annotations
- [158](https://github.com/groovy/groovy-eclipse/issues/158): No way to enable static type checking on the compiler in maven
- [116](https://github.com/groovy/groovy-eclipse/issues/116): Lost many key bindings and quick-outline doesn't present dialog
- [125](https://github.com/groovy/groovy-eclipse/issues/125): Cannot use eclipse annotation-based null analysis
- [115](https://github.com/groovy/groovy-eclipse/issues/115): Double-clicking Spock def name in JUnit results view fails to recognize the method name
- [134](https://github.com/groovy/groovy-eclipse/issues/134): $NON-NLS$ in lambda statement used as argument does not work
- [143](https://github.com/groovy/groovy-eclipse/issues/143): groovy-eclipse does not work on Mars SR1
- [139](https://github.com/groovy/groovy-eclipse/issues/139): Braces not correctly matched in Groovy due to closures
- [146](https://github.com/groovy/groovy-eclipse/issues/146): Grails 3.1.0.M2 and Eclipse Mars: Groovy:Could not find class for Transformation Processor org.grails.compiler.injection.test.TestForTransformation declared by grails.test.mixin.TestFor
- [179](https://github.com/groovy/groovy-eclipse/issues/179): Internal groovy compiler error: !== unexpected NullpointerException in Traits.decomposeSuperCallName
- [185](https://github.com/groovy/groovy-eclipse/issues/185): Failure executing groovy-eclipse compiler
- [260](https://github.com/groovy/groovy-eclipse/issues/260): Aliases can not be used in annotations
- [259](https://github.com/groovy/groovy-eclipse/issues/259): Field is ambiguous in annotation but fine in class or script body
- [256](https://github.com/groovy/groovy-eclipse/issues/256): Static class literal in annotation value shows false compilation error
- [258](https://github.com/groovy/groovy-eclipse/issues/258): Internal groovy compiler error
- [250](https://github.com/groovy/groovy-eclipse/issues/250): GroovyEditor.updateOccurenceAnnotation blocks Eclipse UI thread for no reason
- [249](https://github.com/groovy/groovy-eclipse/issues/249): org.codehaus.groovy.eclipse.refactoring fails to start
- [254](https://github.com/groovy/groovy-eclipse/issues/254): -Werror flag not recognized by groovy-eclipse-compiler
- [255](https://github.com/groovy/groovy-eclipse/issues/255): Run as Groovy Script stopped working after installing newest snapshot plugin
- [209](https://github.com/groovy/groovy-eclipse/issues/209): IntelliSense not working properly in build.gradle: computeCompletionProposals() took too long
- [180](https://github.com/groovy/groovy-eclipse/issues/180): Eclipse-neon new parentheses formatter support doesn't work after installing groovy-eclipse
- [251](https://github.com/groovy/groovy-eclipse/issues/251): Building project with multiple grabs in different files takes an extremely long time to build (sometimes 3-5 min and sometimes eclipse just gets stuck at buildingWorkspace)
- [252](https://github.com/groovy/groovy-eclipse/issues/252): AST nodes for an empty script contains incorrect line & column numbers in Eclipse
- [234](https://github.com/groovy/groovy-eclipse/issues/234): Eclipse 4.6.1 hangs during content assitent on static methods on not yet imported classes
- [253](https://github.com/groovy/groovy-eclipse/issues/253): Groovy-Eclipse breaks java refactoring (extract to local var)
- [248](https://github.com/groovy/groovy-eclipse/issues/248): Code formatting requires selection of code to be formatted
- [240](https://github.com/groovy/groovy-eclipse/issues/240): Creation of element failed - Groovy Class
- [245](https://github.com/groovy/groovy-eclipse/issues/245): Statically imported fields causing compile error in annotation arrays values
- [213](https://github.com/groovy/groovy-eclipse/issues/213): NPE throw with Neon.1a Release (4.6.1) Type Parameter formatting preferences
- [182](https://github.com/groovy/groovy-eclipse/issues/182): Internal compiler error: java.lang.ArrayIndexOutOfBoundsException: -1 at org.eclipse.jdt.internal.compiler.codegen.StackMapFrame.addStackItem(StackMapFrame.java:92)
- [147](https://github.com/groovy/groovy-eclipse/issues/147): Autocomplete doesn't work on Java Annotations
- [159](https://github.com/groovy/groovy-eclipse/issues/159): Compiler settings "See here" opens Codehaus termination page
- [229](https://github.com/groovy/groovy-eclipse/issues/229): Compilation error when using Eclipse Neon with Plugin Development and with Enabled Null Anotations
- [244](https://github.com/groovy/groovy-eclipse/issues/244): Change of Bundle-ClassPath in Manifest.MF of org.codehaus.groovy.eclipse.ant breaks headless build with ANT
- [235](https://github.com/groovy/groovy-eclipse/issues/235): Type mismatch for java files
- [201](https://github.com/groovy/groovy-eclipse/issues/201): Groovy Eclipse is incompatible with Eclipse Full(Eierlegende Wollmilchsau) Installations
- [181](https://github.com/groovy/groovy-eclipse/issues/181): JDT code status of Groovy (integration of fixes)
- [153](https://github.com/groovy/groovy-eclipse/issues/153): Plugin settings UI points to the codehaus docs
- [128](https://github.com/groovy/groovy-eclipse/issues/128): Save actions fails with ClassNotFound error
- [114](https://github.com/groovy/groovy-eclipse/issues/114): e44: JDT watch won't apply when building a custom product
- [120](https://github.com/groovy/groovy-eclipse/issues/120): Source code of Groovy-all is not available by default for 2.1.8, 2.2.2 and 2.3.3
- [124](https://github.com/groovy/groovy-eclipse/issues/124): @Grab Annotations in eclipse not working
- [126](https://github.com/groovy/groovy-eclipse/issues/126): GGTS freezing on opening any Groovy file
- [132](https://github.com/groovy/groovy-eclipse/issues/132): Modification exception in ImmutableClassNode.enableWriteProtection(...)
- [135](https://github.com/groovy/groovy-eclipse/issues/135): Groovy-Eclipse breaks "Call Hierarchy" and "Find Method References" functions in Eclipse
- [149](https://github.com/groovy/groovy-eclipse/issues/149): Plug-in 'org.codehaus.groovy.eclipse.ui' contributed an invalid Menu Extension (Path: 'org.eclipse.ui.projectConfigure' is invalid): org.codehaus.groovy.eclipse.addnature.action
- [150](https://github.com/groovy/groovy-eclipse/issues/150): AST transformations can't add nodes with AnnotationCollectors
- [144](https://github.com/groovy/groovy-eclipse/issues/144): Issue with Generic Method
- [142](https://github.com/groovy/groovy-eclipse/issues/142): Update formatter to bring in line with Eclipse Mars SR1
- [154](https://github.com/groovy/groovy-eclipse/issues/154): Code assist internal error caused by NullPointerException in TypeInferencingVisitorWithRequestor.visitBinaryExpression()
- [148](https://github.com/groovy/groovy-eclipse/issues/148): Groovy Eclipse throwing StackOverflowError: null at org.codehaus.groovy.control.GenericsVisitor.getPrintName
- [168](https://github.com/groovy/groovy-eclipse/issues/168): Greclipse prevent the use of the new Mars.2 (or even Mars.1) JDT code
- [184](https://github.com/groovy/groovy-eclipse/issues/184): Eclipse Neon dark theme issues
- [231](https://github.com/groovy/groovy-eclipse/issues/231): "Correct Indentation" results in ClassCastException in log
- [233](https://github.com/groovy/groovy-eclipse/issues/233): Compilation error on annotation parameters
- [239](https://github.com/groovy/groovy-eclipse/issues/239): wrong indentation of single statement ifs/etc
- [232](https://github.com/groovy/groovy-eclipse/issues/232): NullPointerException in AnnotationBinding.java
- [237](https://github.com/groovy/groovy-eclipse/issues/237): weird compile error for groovy script
- [223](https://github.com/groovy/groovy-eclipse/issues/223): Eclipse 4.6.1 hangs sometimes during code proposal
- [162](https://github.com/groovy/groovy-eclipse/issues/162): Dependent Projects with multiple source and output folders not handled (on Mars SR 1)
- [193](https://github.com/groovy/groovy-eclipse/issues/193): java.lang.NoClassDefFoundError: org/eclipse/jdt/groovy/search/TypeInferencingVisitorWithRequestor$1Helper
- [194](https://github.com/groovy/groovy-eclipse/issues/194): Parameter type is ambiguous in Java5.java
- [177](https://github.com/groovy/groovy-eclipse/issues/177): Static imports are overwritten when using content assist
- [205](https://github.com/groovy/groovy-eclipse/issues/205): NoopCleanUpsAction causes memory leak
- [224](https://github.com/groovy/groovy-eclipse/issues/224): Issue with @AnnotationCollector
- [204](https://github.com/groovy/groovy-eclipse/issues/204): Groovy: Arbitrary code execution Version < 2.4.5
- [206](https://github.com/groovy/groovy-eclipse/issues/206): java.lang.NoClassDefFoundError: org/codehaus/jdt/groovy/integration/LanguageSupportFactory
- [195](https://github.com/groovy/groovy-eclipse/issues/195): Plugin causes issues on indentation when generating methods
- [141](https://github.com/groovy/groovy-eclipse/issues/141): Incorrect call hierarchy
- [186](https://github.com/groovy/groovy-eclipse/issues/186): Missing source folders are added to classpath
- [188](https://github.com/groovy/groovy-eclipse/issues/188): Compiler error when compiling against JRE 8
- [172](https://github.com/groovy/groovy-eclipse/issues/172): eclipse 4.5.2 SubMonitor error
- [121](https://github.com/groovy/groovy-eclipse/issues/121): Support Groovy 2.4.x
- [112](https://github.com/groovy/groovy-eclipse/issues/112): Switching to Groovy compiler 2.4.1.xx-201502281941-e44 does not work
- [106](https://github.com/groovy/groovy-eclipse/issues/106): Missing Javadoc for Groovy in the Eclipse IDE
- [21](https://github.com/groovy/groovy-eclipse/issues/21): Fix compatibility with 4.3.2 Java 8
- [19](https://github.com/groovy/groovy-eclipse/issues/19): NPE when code completing Groovy in Eclipse
- [4](https://github.com/groovy/groovy-eclipse/issues/4): Groovy 2.1.2 appears to fix a critical issue in generics

## Update Sites

Use one of the following update sites depending on your version of Eclipse:

- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.7
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.6
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.5
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.4
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.3j8 (includes the [Java 8 patch for Eclipse Kepler](https://wiki.eclipse.org/JDT/Eclipse_Java_8_Support_For_Kepler))
- https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.3

Archives of these update sites are also available:

- [org.codehaus.groovy-2.9.2.xx-201801041714-e47-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.7/org.codehaus.groovy-2.9.2.xx-201801041714-e47-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801051705-e46-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.6/org.codehaus.groovy-2.9.2.xx-201801051705-e46-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801052009-e45-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.5/org.codehaus.groovy-2.9.2.xx-201801052009-e45-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801052226-e44-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.4/org.codehaus.groovy-2.9.2.xx-201801052226-e44-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801081619-e43-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.3/org.codehaus.groovy-2.9.2.xx-201801081619-e43-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801081821-e42-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e4.2/org.codehaus.groovy-2.9.2.xx-201801081821-e42-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801082102-e37-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.2/e3.7/org.codehaus.groovy-2.9.2.xx-201801082102-e37-RELEASE-updatesite.zip)



# 2.9.1

Greclipse 2.9.1 was released on November 18th 2014.

### Resolved Issues

The full list of issues resolved for this release:

 - [Resolved for 2.9.1](https://jira.codehaus.org/issues/?jql=project%3DGRECLIPSE%20AND%20fixVersion%3D%222.9.1.Release%22%20AND%20NOT%20%28resolution%3DUnresolved%29)

## Highlights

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
compiler on Eclipse 4.4.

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

 - https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.1/e4.4
 - https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.1/e4.3

Zipped archives of these update sites are also available: 

 - [org.codehaus.groovy-2.9.1.xx-201411061335-e44-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.1/e4.4/org.codehaus.groovy-2.9.1.xx-201411061335-e44-RELEASE-updatesite.zip)
 - [org.codehaus.groovy-2.9.1.xx-201411061336-e43-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.1/e4.3/org.codehaus.groovy-2.9.1.xx-201411061336-e43-RELEASE-updatesite.zip)
 - [org.codehaus.groovy-2.9.1.xx-201411061336-e42-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.1/e4.2/org.codehaus.groovy-2.9.1.xx-201411061336-e42-RELEASE-updatesite.zip)
 - [org.codehaus.groovy-2.9.1.xx-201411061404-e37-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.1/e3.7/org.codehaus.groovy-2.9.1.xx-201411061404-e37-RELEASE-updatesite.zip)



# 2.9.0

Greclipse 2.9.0 was released on Thursday, July 17th, 2014.

### Resolved Issues

The full list of issues resolved for this release:

 - [Resolved for 2.9.0](https://jira.codehaus.org/issues/?jql=project%3DGRECLIPSE%20AND%20fixVersion%3D%222.9.0.Release%22%20AND%20NOT%20%28resolution%3DUnresolved%29)

## Highlights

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
compiler on Eclipse 4.4.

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

 - https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.0/e4.4
 - https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.0/e4.3

Zipped archives of these update sites are also available: 

 - [org.codehaus.groovy-2.9.0.xx-201407142235-e44-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.0/e4.4/org.codehaus.groovy-2.9.0.xx-201407142235-e44-RELEASE-updatesite.zip)
 - [org.codehaus.groovy-2.9.0.xx-201407142051-e43-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.0/e4.3/org.codehaus.groovy-2.9.0.xx-201407142051-e43-RELEASE-updatesite.zip)
 - [org.codehaus.groovy-2.9.0.xx-201407142131-e42-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.0/e4.2/org.codehaus.groovy-2.9.0.xx-201407142131-e42-RELEASE-updatesite.zip)
 - [org.codehaus.groovy-2.9.0.xx-201407151439-e37-RELEASE-updatesite.zip](https://groovy.jfrog.io/artifactory/plugins-release/org/codehaus/groovy/groovy-eclipse-integration/2.9.0/e3.7/org.codehaus.groovy-2.9.0.xx-201407151439-e37-RELEASE-updatesite.zip)
