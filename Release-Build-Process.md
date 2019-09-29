The Groovy-Eclipse CI and Release Builds are hosted on [build.spring.io](https://build.spring.io/browse/GRECLIPSE).

## About the Builds

Each build has been set to run a Maven command similar to this:

	mvn -Pe49 clean deploy ${bamboo.release} 

or this:

	mvn -Pe49 clean deploy -Dmaven.test.skip ${bamboo.release}

The variable ${bamboo.release} is set by default to `-Psnapshot`.  This will result in a snapshot build being created and uploaded to the update site.  For a release build, the variable must be set to `-Prelease`.


## Preparation

_Check the root pom.xml release profile_.  Ensure that the version number and update site location are set as intended.  For example:

	<profile>
		<id>release</id>
		<properties>
			<dist.type>release</dist.type>
			<dist.version>3.5.0</dist.version>
			<dist.qualifier>-RELEASE</dist.qualifier>
			<dist.path>${dist.type}/${dist.key}/${dist.version}/${dist.target}</dist.path>
		</properties>
	</profile>

Ensure your changes are committed and pushed.

Ideally you are then able to get all CI builds running "green" at this point.  If so, tag this 'good' commit as the one you will be promoting to a release.

	git tag v3.5.0
	git push --tags


## Running the Builds

You have to repeat the following process for each one of the Eclipse targets.

1. Open https://build.spring.io/browse/GRECLIPSE
1. Click the build you want to run.
1. Click the "Run" pull down and select "Run Customized...".
1. Set "Revision" to a release tag. E.g "v3.5.0"
1. Click _Override a variable_
1. Set "release" to "-Prelease"
1. Click "Run"

Since the 2.9.0 Release we are staging the release to a set of version-specific update sites.  For example:

	https://dist.springsource.org/release/GRECLIPSE/3.5.0/e4.8

Once officially released, the latest release is made available from a series of composite update sites that point to the latest officially released version. For example:

	https://dist.springsource.org/release/GRECLIPSE/e4.8 --> https://dist.springsource.org/release/GRECLIPSE/3.5.0/e4.8


## Creating the GitHub Release

Go to https://github.com/groovy/groovy-eclipse/releases and click "Draft a new release".  Enter the tag and add a link to the release notes in the description field.


## Bumping Version Numbers

After the release is done, all the version numbers in the git repo should be bumped to the next version.  The easiest way to do this is import the 'ROOT' project as a general project into your workspace (to avoid missing some projects you have not imported), close all other project and use text search to find and replace all the version numbers in the root project.  There are unfortunately a lot of references.  Take care not to replace accidental matches.
