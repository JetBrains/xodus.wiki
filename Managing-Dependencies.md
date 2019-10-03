# <img src="https://raw.githubusercontent.com/wiki/jetbrains/xodus/xodus.png" width=160>

Your project can use different Xodus API layers and can consist of API and implementation parts (subprojects, modules). Different parts of the project require different Xodus dependencies. Xodus artifacts are published to [Maven Central](https://search.maven.org/search?q=org.jetbrains.xodus%20-dnq%20-time). The latest version is `1.3.124`. Besides that, SNAPSHOT artifacts are regularly published to the [Sonatype snapshots repository](https://oss.sonatype.org/content/repositories/snapshots/org/jetbrains/xodus).

If your project consists of an API and implementation parts, you probably want to define different dependencies for each. If you use [Environments](https://github.com/JetBrains/xodus/wiki/Environments) or [Entity Stores](https://github.com/JetBrains/xodus/wiki/Entity-Stores), it is enough to make the API part of your project dependent on the `xodus-openAPI` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-openAPI</artifactId>
    <version>1.3.124</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    compile 'org.jetbrains.xodus:xodus-openAPI:1.3.124'
}
```
If your project uses the [Environments](https://github.com/JetBrains/xodus/wiki/Environments) API, define a dependency on the `xodus-environment` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-environment</artifactId>
    <version>1.3.124</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    compile 'org.jetbrains.xodus:xodus-environment:1.3.124'
}
```
If your project uses the [Entity Stores](https://github.com/JetBrains/xodus/wiki/Entity-Stores) API, define a dependency on the `xodus-entity-store` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-entity-store</artifactId>
    <version>1.3.124</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    compile 'org.jetbrains.xodus:xodus-entity-store:1.3.124'
}
```
If your project uses [Virtual File Systems](https://github.com/JetBrains/xodus/wiki/Virtual-File-Systems), define a dependency on the `xodus-vfs` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-vfs</artifactId>
    <version>1.3.124</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    compile 'org.jetbrains.xodus:xodus-vfs:1.3.124'
}
```
All the information that is provided above is summarized in the following table:
<br><table>
<tr><td></td><th>API Dependencies</th><th>Implementation Dependencies</th></tr>
<tr><th>Environments</th><td>xodus-openAPI</td><td>xodus-environment</td></tr>
<tr><th>Entity Stores</th><td>xodus-openAPI</td><td>xodus-entity-store</td></tr>
<tr><th>Virtual File Systems</th><td><i>java.io</i> API</td><td>xodus-vfs</td></tr>
</table>