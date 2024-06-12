- [use the latest version of dependency](https://discuss.gradle.org/t/how-do-i-use-the-latest-version-of-dependency/4344) can be configured with version string `latest.integration`
 
# build.gradle
[`plugins{ id 'java' }`](https://docs.gradle.org/current/userguide/java_plugin.html)
- The Java plugin adds Java compilation, testing and bundling capabilities to a project.
- It serves as the basis for many of the other JVM language Gradle plugins.

`plugins{ id 'java-library' }`
- required if you want use `api` dependency type

`plugins{ id 'maven-publish' }`
- required if you want to publish build artifacts to any [Apache Maven](https://maven.apache.org/) repository.
- The Maven Publish Plugin adds task group `publishing`