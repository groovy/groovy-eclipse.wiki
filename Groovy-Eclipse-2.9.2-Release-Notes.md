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

As of Eclipse [Oxygen SR1a](http://www.eclipse.org/eclipse/news/4.7.1a/#JDT) and [Photom M3](http://www.eclipse.org/eclipse/news/4.8/M3/#JDT), Java 9 and JUnit 5 are fully supported within the IDE.  Either can be combined with any supported version of Groovy.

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

Organize Imports (Ctrl-Shift-O) has been stabilized and now works for types appearing in many more places in a source file, incl. casts, coercions, generics, annotations, throws clauses, catch parameters, for-each parameters, etc.  Also, support for static imports has been added.  Organize Imports can viably be enabled as a Save Action for a project now.  It will not run if the source unit has a syntax error.

### Previews for all quick assists

Groovy Editor quick assists (Ctrl-1) show a preview of the proposed change to prevent you from being surprised.  The preview pane is the same as the Java Editor provides for many of its quick assists.  Insertions are indicated with boldface.

![Quick Assist Preview for Extract to local variable](images/2.9.2/quick-assist-preview.png)

### Add Import for selection editor action

Add Import (Ctrl-Shift-M) has been fully realized.  This action converts a fully-qualified expression like `java.util.regex.Pattern.compile('123')` to `import static java.util.regex.Pattern.compile` and `compile('123')`.  And it can be used to look up unresolved types and present a choice dialog in the case of multiple matches.  Add Import now respects your import order and semicolon preferences as well.

### Convert accessor to property editor action and quick assist

Replace method call with property expression (Ctrl-Shift-,) has been added to the *Groovy Editor > Source* context menu as well as the quick assist menu.  This action converts `foo.getBar()` to `foo.bar` and `foo.setBar(X)` to `foo.bar = X`.

### Convert `def` to inferred type quick assist

Replace dynamic type (aka `def` keyword) with inferred type has been added to the quick assist menu.  This new action leverages the power of the type inferencing engine.  The declared type may be many steps removed from your local variable, so it may be quicker to type def and then use the quick assist.

![Quick Assist for Replace with inferred type](images/2.9.2/inferred-type-quick-assist.png)

### Convert local variable to field support for scripts

Quick assist for converting local variable declarations to field declarations has been enhanced to convert locals to fields in scripts using the `@Field` transform.

### Convert to multi-line string support for concatenation sequences

Quick assist for converting single-line string literals has been enhanced to convert a string concatenation sequence to a multi-line string as well.  Simply select the sequence (or place the caret adjacent to the last + operator) and choose "Convert to multi-line string" from the Quick Assist (Ctrl-1) menu.  If the selected expression includes any non-string expressions, they will be inlined into a multi-line GString expression and embedded newline characters will cause the multi-line string to start a new line.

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

- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.7
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.6
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.5
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.4
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.3j8 (includes the [Java 8 patch for Eclipse Kepler](https://wiki.eclipse.org/JDT/Eclipse_Java_8_Support_For_Kepler))
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.3
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.2
- http://dist.springsource.org/release/GRECLIPSE/2.9.2/e3.7

Archives of these update sites are also available:

- [org.codehaus.groovy-2.9.2.xx-201801041714-e47-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.7/org.codehaus.groovy-2.9.2.xx-201801041714-e47-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801051705-e46-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.6/org.codehaus.groovy-2.9.2.xx-201801051705-e46-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801052009-e45-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.5/org.codehaus.groovy-2.9.2.xx-201801052009-e45-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801052226-e44-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.4/org.codehaus.groovy-2.9.2.xx-201801052226-e44-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801060157-e43j8-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.3-j8/org.codehaus.groovy-2.9.2.xx-201801060157-e43j8-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801081619-e43-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.3/org.codehaus.groovy-2.9.2.xx-201801081619-e43-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801081821-e42-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e4.2/org.codehaus.groovy-2.9.2.xx-201801081821-e42-RELEASE-updatesite.zip)
- [org.codehaus.groovy-2.9.2.xx-201801082102-e37-RELEASE-updatesite.zip](http://dist.springsource.org/release/GRECLIPSE/2.9.2/e3.7/org.codehaus.groovy-2.9.2.xx-201801082102-e37-RELEASE-updatesite.zip)
