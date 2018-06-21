The Groovy Development Tools (GDT) aim to provide many of the same features and
conveniences offered by the Java Development Tools (JDT).  In most respects, GDT
should be seen as an extension of JDT, much like Groovy is an extention of Java.


## Java Builder Integration

### Project Nature
An existing Java Project can gain Groovy support simply by adding the Groovy
Nature.  This can be done by right-clicking on the project and selecting
_Configure > Convert to Groovy Project_ or by adding the nature using the new
_Project Natures_ panel of the project settings view.  From this point on, when
Java sources are built, the Java Builder will also process Groovy sources it
finds in the project's source folders.  Groovy and Java sources may be inter-mixed
within a source folder or Java package.

### Content Types
GDT adds extensions to the Java Source File (\*.java) content type.  The Groovy
Source File (\*.groovy) content type is seen as both Groovy and Java (for
Java Builder integration) and will open in the [Groovy Editor](#groovy-editor)
by default.  The Gradle Build File (\*.gradle) is added as well so Groovy DSL of
Gradle scripts can be associated with the Groovy Editor as well.  __Note:__ This
should not interfere with Buildship (Eclipse Gradle Tooling) functionality.

These and other content types can be viewed and edited at _Window > Preferences >
General > Content Types > Text_.

### Classpath Container
A project that has the [Groovy Nature](#project-nature) also requires a reference
to the Groovy Runtime classes.  This is necessary to satisfy references to core
classes such as `groovy.lang.GroovyObject` during compilation and execution.  The
builder/compiler itself will use an internal copy of the Groovy Runtime library.

This requirement can be fulfilled by the Groovy Libraries classpath container.
It can be added to a Groovy project by right-clicking on it and selecting
_Groovy > Add Groovy libraries to classpath_ or by using the _Java Build Path_
panel of the project settings view.  Choose _Add Library..._, select _Groovy Runtime Libraries_,
click _Next_, proceed through the prompts and lastly click _Apply_.
![Groovy Libraries container](images/classpath-container-libraries.png)

The Groovy Libraries classpath container provides linked sources/javadoc for the
internal libraries and supports the standard JDT container attributes, including
Build Access Rules, External Annotations, etc.  Alternatively, Groovy Runtime
classes can be supplied using [Gradle](https://gradle.org),
[Maven](https://maven.apache.org), [Ivy](http://ant.apache.org/ivy) or the JDT
Referenced Libraries classpath container (aka via the _Java Build Path_ panel).

#### Internal/External Libraries and the Minimal attribute
By default, GDT will populate the Groovy Libraries with all jars embedded in the
runtime bundle (`groovy-all-2.3.11.jar`, `servlet-api-2.4.jar`, `ivy-2.4.0.jar`
and `bsf-2.4.0.jar` for example), as well as all jars located in the user's 
`.groovy/lib` directory.  This can be limited to just the Groovy Runtime jar by
setting attributes on the classpath container.  Right-click on Groovy Libraries
and choose _Properties_ to see the following options:
![Groovy Libraries properties](images/classpath-container-properties.png)

### Compiler Configuration
Support for [per-project compiler config](#compiler-config-script) scripts is
available.  This allows addition of new "default" imports and much more; see
http://www.groovy-lang.org/dsls.html#compilation-customizers.
![Groovy compiler configuration script](images/2.9.2/compiler-config-script.png)

### Compiler Errors/Warnings
Due to the tight integration of the GDT and JDT, many of the compiler problems
that can be indicated for Java code can be indicated for Groovy code as well.
As always, these are configured at _Window > Preferences > Java > Compiler >
Errors/Warnings_ or the project-specific _Java Compiler > Errors/Warnings_ page.


## Navigator and Package/Project Explorer Integration

### Element/Resource Icons
Thanks to the pre-defined [Content Types](#content-types), Groovy resources have
their own file icons on the Navigator and Package/Project Explorer views.  There
is a bug due to the Groovy type being a child of the Java type that causes a few
Groovy resources to display with Java iconography in the Project Explorer and
some other views, like Synchronize.

Groovy sources support the Java element member nodes as well; enabled/disabled
at _Window > Preferences > Java > Appearance > Show members in Package Explorer_.

![Show members in Package Explorer](images/project-explorer-members.png)

### Label Decorations
Java element type label decorations (A, I, E, @, etc.) in the upper-right corner
of the file icon are supported.  Traits are given the same decoration as an
interface.

Additional Groovy-specific indications are provided for scripts (circle-slash in
lower-left corner) and build path issue (red exclamation in lower-left).  Other
decorations like source control indication are also supported.

These can be enabled/disabled at _Window > Preferences > General > Appearance >
Label Decorations_ by setting _Java Type Indicator_ and _Groovy Source File_.

### Conversion Commands

To enable a simple Java <=> Groovy transition, GDT adds interface commands for
automatically converting a Java source to/from a Groovy one.  Right-click on any
Java source and select _Groovy > Convert file extension to Groovy_ (Alt-J, G).
To go back to Java, right-click on any Groovy source and select _Groovy > Convert
file extension to Java_ (Alt-G, J).


## Creation Wizards
GDT provides wizards for quick creation of Groovy projects, classes, traits, interfaces, annotations, DSL descriptors and JUnit tests.  They can be accessed from the main menu under _File > New_ menu, the toolbar -- usually the leftmost button -- or the context menu of the Navigator, Package Explorer, Project Explorer and other views.

![Groovy Wizards](images/wizards.png)

### New Groovy Project
The new project wizard accelerates the creation of a Groovy/Java project.  Similar to the New Java Project wizard, you can set the name, directory, working set, Java runtime, etc.  All the necessary Eclipse metadata files will be created upon clicking _Finish_.  This includes `.classpath`, `.project` and some key prefs files in `.settings`.

![New Groovy Project wizard](images/wizard-new-groovy-project.png)

### New Groovy Class
The new class wizard accelerates the creation of Groovy types and scripts.  Similar to the new Java Class wizard, you can set the source folder, package, enclosing type, name, modifiers, and so on.  If package visibility is selected, the `groovy.transform.PackageScope` transform will be automatically applied to the new type.

![New Groovy Class wizard](images/wizard-new-groovy-type.png)

There is no separate wizard for creating an interface, annotation, etc. like Java provides.  At the moment, after creating a new class, you need to manually replace `class` with `trait`, `interface` or `@interface`.  And for a script you need to delete the class stub that is created.  The wizard may be enhanced in a future version to allow selection similar to how the New Groovy Test case has choices for JUnit target across the top.

### New Groovy Test Case
- JUnit 3
- JUnit 4
- JUnit 5

![New Groovy Test wizard](images/wizard-new-groovy-test.png)

### New Groovy DSL Descriptor
See [DSL Descriptors](../DSL-Descriptors#the-infrastructure)

![New Groovy DSLD wizard](images/wizard-new-groovy-dsld.png)


## Groovy Editor

### Syntax Coloring/Semantic Highlighting
- comments
- keywords
- number literals
- string literals
- GString expressions
- regular expressions
- keys in map literals
- annotations
- annotation attributes
- fields
- properties
- parameters
- local variables
- constructors
- instance methods
- class/static methods
- constants (static final)
- deprecated references
- category (aka Groovy) methods
- dynamic/unknown references (underline)

### Problem/Task Indicators

### Code Folding
The Groovy Editor supports the same structure folding support as the Java Editor
(methods, Javadoc comments, etc.) plus the following Groovy-specific additions:
- multi-line closures
- static initializers
- top-level multi-line comments in scripts

![Folding of closures and initializers](images/2.9.2/folding-example1.png)

![Folding of script comments and members](images/2.9.2/folding-example2.png)

### Context Menu additions

### Code Formatter

### Code Browsing
#### Javadoc Hover (F2)
#### Navigation (F3)

### Content Assist
#### Templates

### Quick Fix and Assist

### Save Actions
The Groovy Editor supports some of the same on-save actions as the Java Editor,
including:
- Format Source
- Organize Imports
- Remove Trailing Whitespaces

In addition, it adds one Groovy-specific on-save action:
#### Remove Unnecessary Semicolons
Semi-colons that are not required for the correct parsing of a Groovy source can
be removed automatically on save.


## Debugging
### Stack Frame low-lighting
### JUnit View monospace font


## Searching
### Call Hierarchy
### Type Hierarchy


## Refactoring


## Type Checking


## Outline enhancements
- Grapes
- Script members

![Outline view of script grapes and members](images/2.9.2/outline-grapes.png)


## Run As
### Groovy Console
### Groovy Script
### Groovy Shell
![Groovy Shell](https://user-images.githubusercontent.com/18193802/28218914-b36794de-687f-11e7-99ea-faa06f9af727.png)


## AST View


## Event Console


## DSL support
![DSLD Preferences page](images/preferences-dsld.png)
### Inferencing Suggestions
![DSLD Preferences page](images/preferences-xdsl.png)
### Plugin DSLDs
### Global DSLDs


## Project Preferences
![Groovy compiler project preferences](images/2.9.2/compiler-project-prefs.png)
### Compiler Version
### Compiler Config Script
### Script Filters


## Workspace Preferences
![Root preferences page](images/preferences-groovy.png)
<!-- TODO: Compiler -->
![Debugger preferences page](images/preferences-debugger.png)
<!-- TODO: Editor -->
![Content Assist preferences page](images/preferences-content-assist.png)
![Formatter preferences page](images/preferences-formatter.png)
![Groovy Templates preferences page](images/preferences-groovy-templates.png)
![Save Actions preferences page](images/preferences-save-actions.png)

## Ant Integration


## Maven Integration


## Command-Line Integration
### batch compiler


## System Properties that control Greclipse
- Non-locking class loader (aka `greclipse.nonlocking`)
- `greclipse.doInnerResolve`
- `greclipse.dsld.disabled`
- `greclipse.globalTransformsInReconcile`
- `greclipse.includeServletInClasspathContainer`
- `groovy.antlr4`
- `groovy.eclipse.model.purge`
