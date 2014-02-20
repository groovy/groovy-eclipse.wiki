Groovy-Eclipse includes a patched version of Groovy, these instructions show you how to update it. *This is by no means an optimal process and much of it could probably be reduced to a git merge*

1) Getting the repos you need

You need a clone of groovy-eclipse `git clone https://github.com/groovy/groovy-eclipse`
You need a clone of groovy `git clone git://github.com/groovy/groovy-core.git`

Import them both into eclipse, groovy-core will not build, that's ok. But groovy-eclipse should build cleanly. Given that some of groovy-eclipse is in groovy, you will need a version of groovy-eclipse installed to get it to build clean.

2) Build groovy: 
- in the groovy-core clone switch to the tag for the version you want to update to

    `git checkout GROOVY_2_1_8`
- call gradle:

    `./gradlew clean dist`

    `./gradlew sourceJar`

Working with a prebuilt groovy is probably feasible.

3) Merge in dependencies

In the base folder for the groovy-eclipse there is a `base` folder, this contains plugins for each level of groovy, as we are merging groovy 2.1.8 here, we will be working with the org.codehaus.groovy21 bundle.

- within the org.codehaus.groovy21 there is a lib subfolder. Within it are the jars for a particular version of groovy. Copy into here `groovy-core/target/libs/groovy-all-2.1.8.jar` and `groovy-2.1.8-sources.jar`

- remove the older version of groovy from the org.codehaus.groovy lib subfolder.

4) Update version references

In eclipse, search for the references to the previous version across all the groovy-eclipse projects and update them, in my case `2.1.6`. There will be some references in feature xmls, some in manifests, some in source code, some in .classpath files. Update those to the version of groovy you are merging in (e.g. `2.1.8` in my case here). In the VERSION file add a note about the date you merged in the new version.

5) Merge in grammar changes

Note: A quicker way than the one outlined below to check whether there are any changes between previous 
groovy version and current one is to use egit diff viewer: `Right Click>groovy-core/src/main/org/codehaus/groovy/antlr/groovy.g` and select `Compare with>Branch, Tag or Version` to compare with the previous Groovy version.

Start eclipse. Select the `groovy.g` files in:

    groovy-core/src/main/org/codehaus/groovy/antlr/groovy.g

and

    base/org.codehaus.groovy21/src/org/codehaus/groovy/antlr/groovy.g

Then `rightclick>CompareWith>EachOther`. Right click in the diff view and select `Ignore white Space`.

All the greclipse changes should be tagged. If you see differences that are not tagged then these are likely groovy enhancements that need merging into the groovy-eclipse parser. Usually there are none. But if there are you will need to perform step (5a) and regenerate the parser.

5a) Regenerate the parser

Only required if new changes were merged into `groovy.g` . Need more detailed instructions here... but until I get a chance to write those: basically edit build.gradle and find the grammar processing step, change the groovy.g reference to your new one in groovy-eclipse, change the target directory too for the output then run that gradle step. This will regenerate the few files into groovy-eclipse that include the new grammar changes plus the recovery changes groovy-eclipse introduces.

6) Merge in other changes

Select the `src/main` folder in `groovy-core` and `src` in `groovy-eclipse/base/org.codehaus.groovy21` then right click `Compare with > Each other`.  Right click on the diff and `Ignore white space`.

The following git diff commands can be used to quickly check for changes between Groovy versions:

      git diff GROOVY_2_2_0 GROOVY_2_2_1 -- <filename>     # check changes in a specific file
      git diff GROOVY_2_2_0 GROOVY_2_2_1 --stat            # list of changed files
      git diff GROOVY_2_2_0 GROOVY_2_2_1                   # all changes between two versions

The first command is the most useful because the other ones will also report changes you don't care about (in unpatched files).

Merge notes:
- Many files are not patched. Only those that are patched are in the groovy-eclipse folder. This means you only have to look at files that exist in both trees and show they are different.
- Lines patched by groovy-eclipse are marked GRECLIPSE
- As we are using groovy-all that means dependencies have been 'morphed' in the groovy-eclipse files to refer to the jarjar'd package names. So you might see `import antlr.RecognitionException` in groovy-core but in groovy-eclipse it will be `import groovyjarjarantlr.RecognitionException`. This is OK, don't break the imports by merging in the non groovy all prefixes.
- Some greclipse changes have `old` and `new` blocks indicating what old stuff is being replace by what new stuff. Can be helpful in checking groovy hasn't change the `old` stuff and so the new stuff is still correct.

Patched files, with some notes about the patches:
- AntlrParserPlugin - lots of changes to ensure the source positions for the tokens are absolutely right. Some changes to cope with recoverable parsing.
- EnumHelper - related changes to get right source positions.
- SourceBuffer - line ending collection and retrieval.
- UnicodeEscapingReader
- AnnotatedNode - better positional info
- AstNode - better positional info
- ClassCodeVisitorSupport - better error handling
- ClassHelper - 
- ClassNode - inconsistent hierarchy handling, 
- ClassCodeVisitorSupport - recoverable parser change
- CompileUnit - sorted module cache
- EmptyExpression - consistency
- GenericsType 
- GroovyCodeVisitor - consistency
- ImportNode - unresolvable support
- MethodNode
- ModuleNode - packageinfo awareness, import positioning
- VariableScope - helpful iterator
- AnnotationVisitor - working around groovy assuming class loading for types
- ByteCodeHelper - primitive check shortcuts
- CompileStack - recoverable parser change
- StaticTypesCallSiteWriter - not sure we patch this anymore, remove our file?
- StatementWriter - workaround groovy bug for incorrect bytecode linenumber table
- WriterController
- AsmClassGenerator - workaround whilst forgetInnerClass wasn't there
- ClassCompletionVerifier - better errors
- ExtendedVerifier - error handling
- Verifier - workaround for the fact that a 'verifier' actually modifies code
- CompilationUnit - more control possible from outside
- ErrorCollector
- LocatedMessage - make location accessible
- ParserPluginFactory - plugin recoverable parser
- ProcessingUnit
- ResolveVisitor - visibility changes enabling subtyping
- SourceUnit - stores comments
- StaticImportVisitor
- GroovyClass - knows more
- ASTTransformationCollectorCodeVisitor
- ASTTransformationVisitor - fix to not leave streams open, more robust transform handling
- DelegateASTTransformation
- ImmutableASTTransformation
- LogASTTransformation
- BinaryExpressionTransformer
- CompareIdentityExpression
- CompareToNullExpression
- ConstructorCallTransformer
- GroovyTypeCheckingExtensionSupport
- SignatureCodecVersion1
- StaticTypeCheckingSupport
- Java5

Areas of the patch are becoming stale, these files in particular should be looked at:
- CompareIdentityExpression - no longer patched?
- CompareToNullExpression - no longer patched?
- StaticTypeCheckingSupport - determine if patching still required
- ConstructorCallTransformer - no longer patched?
- GroovyTypeCheckingExtensionSupport - looks like no longer patched?
- ImmutableASTTransformation - needs work, don't think if we take all the groovy changes it will work due to problems of it assuming a compiler works by class loading.
- ClassNode, AsmClassGenerator - switch to using forgetInnerClass now that it is there
- StaticTypesCallSiteWriter - not sure we patch this anymore, remove our file?
- StatementWriter - raise groovy bug and get this in
- ASTTransformationCollectorCodeVisitor - needs lots of work!
- BinaryExpressionTransformer - unmarked change, do we need it?

Now everything should be compiling. If not then possible mistakes here could be overlooking an import where a change you have brought in needs a new type and the import didn't come across too.

7) Test the result

- firstly run the basic compiler tests. Open `GroovySimpleTest` then `RunAs>JUnit Plugin Test`.
- if that works, run the more substantial tests: Open `GroovyJDTTests` then `RunAs>JUnit Plugin Test`.






    