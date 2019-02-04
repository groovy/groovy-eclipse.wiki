Groovy-Eclipse provides a compiler plugin for Maven. Using the compiler plugin, it is possible to compile your maven projects using the Groovy-Eclipse compiler.

The most recent version of the Groovy-Eclipse-Compiler plugin for maven is [ ![Download](https://api.bintray.com/packages/groovy/maven/groovy-eclipse-compiler/images/download.svg) ](https://bintray.com/groovy/maven/groovy-eclipse-compiler/_latestVersion). The most recent version of the groovy-eclipse-batch artifact is  [ ![Download](https://api.bintray.com/packages/groovy/maven/groovy-eclipse-batch/images/download.svg) ](https://bintray.com/groovy/maven/groovy-eclipse-batch/_latestVersion).


## How to use the compiler plugin - Setting up the POM

Complete POM examples can be found in the [groovy-eclipse-compiler-tests](https://github.com/groovy/groovy-eclipse/tree/master/extras/groovy-eclipse-compiler-tests/src/it) project.

Many versions of the compiler plugins are available from Maven Central. To enable retrieval of the newest batch compiler and compiler artifacts, add a plugin repository for Groovy's Maven Bintray:

```xml
  <pluginRepositories>
    <pluginRepository>
      <id>bintray</id>
      <name>Groovy Bintray</name>
      <url>https://dl.bintray.com/groovy/maven</url>
      <releases>
        <updatePolicy>never</updatePolicy>
      </releases>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
    </pluginRepository>
    ...
  </pluginRepositories>
```

In the build plugin section, change the compiler used by the [maven-compiler-plugin](http://maven.apache.org/plugins/maven-compiler-plugin/). Like the [javac ant task](http://ant.apache.org/manual/Tasks/javac.html), the `maven-compiler-plugin` does not actually compile, but rather delegates the compilation to a different artifact (in our case, the `groovy-eclipse-batch` artifact):

```xml
<build>
    ...
    <plugins>
      <plugin>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.8.0</version><!-- 3.6.2 is the minimum -->
        <configuration>
          <compilerId>groovy-eclipse-compiler</compilerId>
          <compilerArguments>
            <indy/><!-- optional; supported by batch 2.4.12-04+ -->
            <configScript>config.groovy</configScript><!-- optional; supported by batch 2.4.13-02+ -->
          </compilerArguments>
        </configuration>
        <dependencies>
          <dependency>
            <groupId>org.codehaus.groovy</groupId>
            <artifactId>groovy-eclipse-compiler</artifactId>
            <version>3.3.0-01</version>
          </dependency>
          <dependency>
            <groupId>org.codehaus.groovy</groupId>
            <artifactId>groovy-eclipse-batch</artifactId>
            <version>2.5.6-01</version>
          </dependency>
        </dependencies>
      </plugin>
    </plugins>
    ...
</build>
```

This will allow Groovy files to be compiled. The `groovy-eclipse-compiler` recognizes most `<configuration>` elements supported by the [maven-compiler-plugin](http://maven.apache.org/plugins/maven-compiler-plugin/compile-mojo.html). And `groovy-eclipse-batch` supports many [compiler arguments](https://help.eclipse.org/oxygen/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Ftasks%2Ftask-using_batch_compiler.htm) in addition to `indy` and `configScript`.

Remember that you still need to specify a Groovy artifact as a build dependency in addition to the `maven-compiler-plugin` dependency. The Groovy dependency version should match the compiler version. Something like this:

```xml
<dependencies>
  ...
  <dependency>
    <groupId>org.codehaus.groovy</groupId>
    <artifactId>groovy</artifactId>
    <classifier>indy</classifier>
    <version>2.5.6</version>
  </dependency>
  ...
</dependencies>
```


## Setting up the source folders

There are several ways to set up your maven project to recognize Groovy source files

### Do nothing

The simplest way to set up your source folders is to do nothing at all: add all of your Groovy files to `src/main/java` and `src/test/java`. This requires absolutely no extra configuration and is easy to implement. However, this is not a standard maven approach to setting up your project. If you require a more standard maven approach, then it is possible to put your Groovy files in `src/main/groovy` and `src/test/groovy` and you Java files in `src/main/java` and `src/test/java`. There are several ways of doing this.

### Do almost nothing

If there is _at least one_ file (Java or not) in `src/main/java`, then all files in `src/main/groovy` will be found. If, however, `src/main/java` is empty, then `src/main/groovy` will be ignored. You can get around this by placing an empty file in `src/main/java` just so that `src/main/groovy` will be recognized. The same is true for `src/test/java` and `src/test/groovy`.

### Use the `groovy-eclipse-compiler` mojo for configuring source folders

(You only need this approach if your project has an empty `src/main/java` or `src/test/java`.)

If your project has no Java files and you don't want to add an empty file in `src/main/java`, then you can configure source files by referencing the `groovy-eclipse-compiler` mojo. Just add this to the `plugins` section of your pom:

```xml
<build>
  ...
  <plugin>
    <groupId>org.codehaus.groovy</groupId>
    <artifactId>groovy-eclipse-compiler</artifactId>
    <version>3.3.0-01</version>
    <extensions>true</extensions>
  </plugin>
  ...
</build>
```

The `<extensions>true</extensions>` section is important because this redefines the default lifecycle of your project so that an extra phase is added. This phase has an extra goal attached to it that adds the two Groovy source folders.

### Use the `build-helper-maven-plugin`

(You only need this approach if your project has an empty `src/main/java` or `src/test/java`.)

The `build-helper-maven-plugin` allows you to do things like adding extra source folders to your project without needing to redefine the default lifecycle. You need to add this configuration to your build plugin section:

```xml
<build>
  ...
  <plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>build-helper-maven-plugin</artifactId>
    <version>1.12</version>
    <executions>
      <execution>
        <id>add-source</id>
        <phase>generate-sources</phase>
        <goals>
          <goal>add-source</goal>
        </goals>
        <configuration>
          <sources>
            <source>src/main/groovy</source>
          </sources>
        </configuration>
      </execution>
      <execution>
        <id>add-test-source</id>
        <phase>generate-test-sources</phase>
        <goals>
          <goal>add-test-source</goal>
        </goals>
        <configuration>
          <sources>
            <source>src/test/groovy</source>
          </sources>
        </configuration>
      </execution>
    </executions>
  </plugin>
  ...
</build>
```

The benefit of using this approach is that you do not need to make any changes to the default lifecycle. The downside is, of course, that you need 31 lines of configuration to do this!


## Why another Groovy compiler for Maven? What about GMaven?

GMaven 2.0 and later no longer supports compilation. You can read more about this on the [GMaven 2 project page](http://groovy.github.io/gmaven/). GMaven 1.x is now deprecated.

GMaven 1.x had limitations over the `groovy-eclipse-compiler` and for the following reasons GMaven 2.0 compilation is no longer supported:

1.  The compiler plugin does not require the creation of Java stubs so that your Groovy files can compile against Java files. This will prevent some arcane compile errors from appearing.
1.  The Groovy-Eclipse compiler is the same inside Eclipse and inside Maven, and so configuration across the two platforms can be simplified.
1.  The compiler plugin is a [standard compiler plugin](http://maven.apache.org/plugins/maven-compiler-plugin/non-javac-compilers.html) for Maven. It therefore follows all allows all the same standard configuration that the Javac compiler plugin uses. This makes it simpler to introduce Groovy into an existing Maven project. All you need to do is change the compiler plugin that the pom references.

There are still some reasons to use GMaven or GMavenPlus:

1.  GroovyDoc tool is not supported because the compiler plugin does not produce stubs.
1.  Groovy Mojos are not supported.
1.  Groovy scripts cannot be executed in your POMs.
1.  ~~InvokeDynamic is not supported.~~ As of 2.4.12-04 indy is supported.
1.  Groovy Android is not supported.
1.  ~~Configuration scripts are not supported.~~ As of 2.4.13-02 config scripts are supported.
1.  Interactive shell/console is not supported.

Whether or not the Groovy-Eclipse compiler plugin for Maven is appropriate for your project will depend on your requirements.


## Project Lombok

[Project Lombok](http://projectlombok.org/) is compatible with the `groovy-eclipse-compiler`. There is some extra configuration that you need to do. The lombok jar needs to be added to both the build and compile dependencies sections:

```xml
<dependency>
  <groupId>org.projectlombok</groupId>
  <artifactId>lombok</artifactId>
  <version>1.16.20</version>
</dependency>
```

Also, the following configuration needs to be added to the `maven-compiler-plugin` configuration:

```xml
<configuration>
  <compilerId>groovy-eclipse-compiler</compilerId>
  <verbose>true</verbose>
  <compilerArguments>
    <!-- consult Lombok docs to confirm agent class name for your version -->
    <javaAgentClass>lombok.launch.Agent</javaAgentClass>
  </compilerArguments>
  <fork>true</fork>
</configuration>
```


## Groovy-Eclipse configurator for m2eclipse

If you are going to be working with your maven project inside of Eclipse, it is strongly recommended that you use [m2eclipse](http://eclipse.org/m2e). And to use your Groovy projects with m2eclipse, you will need to install the Groovy-Eclipse configurator for m2eclipse. This feature is available any of the Groovy-Eclipse update sites (e.g., nightly, milestone, or release). Just go to your Eclipse update manager and add the Groovy-Eclipse update sites (if you haven't done so already). Select the _Groovy-Eclipse M2E integration_.

The Groovy-Eclipse configurator for m2eclipse is not compatible with AspectJ or Scala. So you cannot use a joint AspectJ/Scala/Groovy project in Eclipse. These languages must be separated into separate sub-projects.


## Where to find more information and report issues

More information is available in the [Groovy-Eclipse Wiki](https://github.com/groovy/groovy-eclipse/wiki). Any bugs or feature enhancements should be reported as [Groovy-Eclipse Github Issues](https://github.com/groovy/groovy-eclipse/issues).
