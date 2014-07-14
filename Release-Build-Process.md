The Groovy Eclipse CI and Release Builds are hosted on [build.spring.io](https://build.spring.io/browse/GRECLIPSE).
The interesting builds all have names starting with "R01.", "R02." etc.

## About the Builds

The build must be manually triggered. They have been setup to run a maven command like this:

      mvn -Pe44 clean deploy ${bamboo.release} 

... or like this

      mvn -Pe37 clean deploy -Dmaven.test.skip ${bamboo.release}

The variable ${bamboo.release} is set by default to "-Pmilestone". This will result in a milestone build being created and uploaded to the milstone update site. To select a release variable must be set to "-Prelease".

Some builds run tests, some builds do not (i.e. -Dmaven.test.skip). Those builds that run tests will only upload their update site if the tests are passing. This is an extra precaution. Generally only the build(s) we care most about (i.e. latest Eclipse release(s) will run tests. For the other builds we skip tests to save time.

## Preparation

_Check the root pom.xml release profile_. Ensure that the version number and update site location are set as intended. 
For example:

		<profile>
			<id>release</id>
			<properties>
				<dist.type>release</dist.type>
				<dist.version>2.9.0</dist.version>
				<dist.qualifier>-RELEASE</dist.qualifier>
				<dist.path>${dist.type}/${dist.key}/${dist.version}/${dist.target}</dist.path>
                                <!--example: release/GRECLIPSE/2.9.0/e4.4 -->
			</properties>
		</profile>

Ensure your changes are committed and pushed.

Ideally you are then able to get all CI builds running "green" at this point. If so, tag this 'good' commit as the one 
you will be promoting to a release. E.g
      
     git tag v2.9.0
     git push --tags

## Running the builds

You have to repeat this process for each one of the R01, R02, etc builds.

  1. Open https://build.spring.io/browse/GRECLIPSE
  2. Click the build you want to run.
  3. Click the "Run" pull down and select "Run Customized".
  4. _Set "Revision" to a release tag. E.g "v.2.9.0"_
  5. Click _Override a variable_
  6. _Set "release" to "-Prelease"_
  7. Click "Run"

## Build Maven Batch Compiler

After building and releasing the update sites you also have to build and release the maven batch compiler.
Currently this is a manual process which is documented [[here|Building Maven Batch Compiler]].
 