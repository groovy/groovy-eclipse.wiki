This page details how to build and deploy the groovy-eclipse maven batch compiler. The old version of this information is here:
http://docs.codehaus.org/display/GROOVY/Groovy-Eclipse+Maven+integration+developer+resources

Maven Settings
==============

To be able to publish snapshots or stage releases you need to be a codehaus user with write access to the maven repos on codehaus. (Guillaume should be able to help you there). Use your codehaus credentials to fill in the template below and place a copy into `~/.m2/settings.xml`.

    <!-- This is a sample settings.xml file for publishing maven artifacts to the codehaus maven repos -->
    <!-- This should go in your ~/.m2 directory -->
    <settings xmlns="http://maven.apache.org/POM/4.0.0"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                      http://maven.apache.org/xsd/settings-1.0.0.xsd">
     <servers>
      <server>
        <id>codehaus.org</id>
        <username>USER_NAME</username>
        <password>PASSWORD</password>
      </server>
      <server>
        <id>codehaus-nexus-snapshots</id>
        <username>USER_NAME</username>
        <password>PASSWORD</password>
      </server>
      <server>
        <id>codehaus-nexus-staging</id>
        <username>USER_NAME</username>
        <password>PASSWORD</password>
      </server>
     </servers>
    </settings>