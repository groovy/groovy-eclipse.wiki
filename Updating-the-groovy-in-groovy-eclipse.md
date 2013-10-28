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

Start eclipse. Select the `groovy.g` files in:

    `groovy-core/src/main/org/codehaus/groovy/antlr/groovy.g`

and

    `base/org.codehaus.groovy21/src/org/codehaus/groovy/antlr/groovy.g`

Then `rightclick>CompareWith>EachOther`

6) Merge in other changes

Select the `src` folders in `groovy-core` and `groovy-eclipse/base/org.codehaus.groovy21` then right click `Compare with > each other`.


Now everything should be compiling. If not then possible mistakes here could be overlooking an import where a change you have brought in needs a new type and the import didn't come across too.

7) Test the result

- firstly run the basic compiler tests. Open `GroovySimpleTest` then `RunAs>JUnit Test`.
- if that works, run the more substantial tests: Open `GroovyJDTTests` then `RunAs>JUnit Test`.






    