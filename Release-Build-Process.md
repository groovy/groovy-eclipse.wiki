The Groovy Eclipse CI and Release Builds are hosted on [build.spring.io](https://build.spring.io/browse/GRECLIPSE).
The interesting release builds all have names starting with "R01.", "R02." etc.

## About the Builds

The builds must be manually triggered. Each has been setup to run a maven command similar to this:

      mvn -Pe44 clean deploy ${bamboo.release} 

or this:

      mvn -Pe37 clean deploy -Dmaven.test.skip ${bamboo.release}

The variable ${bamboo.release} is set by default to "-Pmilestone". This will result in a milestone build being created and uploaded to the milstone update site. For a release build, the variable must be set to "-Prelease".

Some builds run tests, some builds do not (`-Dmaven.test.skip`). Builds that run tests will only upload their update site if the tests are passing. Generally only the build(s) we care most about (i.e. targetting the latest Eclipse release(s) will run tests. For the other builds we skip tests to save time.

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

You have to repeat the following process for each one of the R01, R02, etc builds.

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
 
## Releasing the Release

Since the 2.9.0 Release we are staging the release to a set of version-specific update sites.
For example: https://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.4

Once officially released, the latest release is made available from a series of composite update site 
that point to the latest officially released version. For example:
https://dist.springsource.org/release/GRECLIPSE/e4.4 points to https://dist.springsource.org/release/GRECLIPSE/2.9.0/e4.4

These composite sites are created and uploaded to s3 by building the project in 'releng/composite-sites'.
Before building this project, open it's pom and make sure version numbers and eclipse targets 
are all properly defined for the version you are about to release. 

Then run:

     mvn clean package  # Build the composite sites locally. The sites appear in target/site/eX.X

Verify the locally builds sites work properly. Then you can run:

     mvn clean deploy   # Build and deploy the composite sites to S3.

If you need s3 credentials to run the deploy build, you can get them from Trevor Marshall. Alternatively, 
you can setup a bamboo build and use credentials provided by bamboo.

## Announcing the Release

Send a short message to the groovy-users and groovy-eclipse-users mailing list.

## Bumping Version Numbers

After the release is done, all the version numbers in the git repo should be bumped to the next version.
The easiest way to do this is import the 'ROOT' project as a general project into your workspace (to avoid missing some projects you have not imported), close all other project and use text search to find and
replace all the version numbers in the root project. There are unfortunately a lot of references. Take 
care not to replace accidental matches.