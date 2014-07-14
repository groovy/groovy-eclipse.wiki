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
Ensure any changes you make are committed. 

Ideally you are able to get all CI builds running "green" at this point. If so, tag this 'good' commit as the one 
you will be promoting to a release. E.g
      
     git tag v2.9.0
     git push --tags

## Running the builds

You have to repeat this process for each one of the R01, R02, etc builds.

  1. Open https://build.spring.io/browse/GRECLIPSE
  2. Click the build you want to run.
  3. Click the _Run_ pull down and select _Run Customized_.
  4. Set _Revision_ to your tag. E.g _v.2.9.0_
  5. Click _Override a variable_
  6. Set _release_ to _-Prelease_
  7. Click _Run_