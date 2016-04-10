# Properties location
Properties are loaded by default from the gradle.properties file in the ./gradle folder of the user home directory.  This can be changed by configuring `FileBuildPropertiesLoader`, or providing a different implementation of BuildPropertiesLoader.

GitPlus requires the following properties:

>githubApiTokenRestricted=an api token without create repo or delete repo rights
gitHubApiTokenCreateRepo=an api token with create repo rights
gitHubApiTokenDeleteRepo=an api token with ONLY delete repo rights
taggerName=That is me
taggerEmail=me@example.com