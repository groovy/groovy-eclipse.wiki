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

Since the 2.9.0 Release we are building the release to a set of version-specific update sites. (See the release notes for their URLs). This allows us to stage release candidates there and test them. When we 
are satisfied with a candidate it is published by creating a composite update sites that point to the
release site. The release site from that point on should no longer be changed in any way and remains 'archived'.

To build and upload the composite sites use the project in 'releng/composite-sites'.

This contains a pom that builds the composite sites and uploads them to s3.

Before running the pom, open it and make sure version numbers and eclipse targets are properly defined. 

Commands to run this pom:

     mvn clean package  # Build the composite sites locally. The sites appear in target/site/eX.X
     mvn clean deploy   # Build and deploy the sites to S3.

If you need s3 credentials to run the deploy build, you can get them from Trevor. Alternatively, you can setup a bamboo build and use credentials provided by bamboo.
 