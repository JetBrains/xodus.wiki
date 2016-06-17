Your project can use different Xodus API layers, and it can consist of API and implementation parts (subprojects, modules). Different parts of the project require different Xodus dependencies. Xodus artifacts are published to [Maven Central repository](http://search.maven.org). Currently, only the `1.0-SNAPSHOT` version is available. To use snapshot versions, you have to specify the URL of the repository for snapshots.

In Maven projects, update `pom.xml` in order to use `SNAPSHOT` artifacts:
```xml
<repositories>
    <repository>
       <id>snapshots</id>
       <url>https://oss.sonatype.org/content/groups/public</url>
    </repository>
</repositories>
```
In Gradle projects, update `build.gradle`:
```groovy
repositories {
    mavenCentral()  // for release artifacts
    maven {         // for snapshot artifacts
        url 'https://oss.sonatype.org/content/groups/public'
    }
}
```
If you use the API of the [Environments](https://github.com/JetBrains/xodus/wiki/Environments) layer, you have to define dependency on the `xodus-environment` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-environment</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```
```groovy
// in Gradle groject
dependencies {
    compile 'org.jetbrains.xodus:xodus-environment:1.0-SNAPSHOT'
}
```
To work with [Entity Stores](), make your project dependent on the `xodus-entity-store` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-entity-store</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```
```groovy
// in Gradle groject
dependencies {
    compile 'org.jetbrains.xodus:xodus-entity-store:1.0-SNAPSHOT'
}
```
If your project consists of an API and implementation parts you probably have to define different dependencies for them. If you use [Environments](https://github.com/JetBrains/xodus/wiki/Environments) or [Entity Stores](), it is enough to make your API part dependent on the `xodus-openAPI` artifacts only:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-openAPI</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```
```groovy
// in Gradle groject
dependencies {
    compile 'org.jetbrains.xodus:xodus-openAPI:1.0-SNAPSHOT'
}
```
Xodus openAPI contains definitions of interfaces and abstract classes sufficient to work with these two layers. As for Virtual File System, its interface is quite simple and self-contained and can be described in terms of `java.io` API, whereas implementation should depend on the `xodus-vfs` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-vfs</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```
```groovy
// in Gradle groject
dependencies {
    compile 'org.jetbrains.xodus:xodus-vfs:1.0-SNAPSHOT'
}
```
All the above can be breifly presented with the following table:
<br><table>
<tr><td></td><th>API Dependencies</th><th>Implementation Dependencies</th></tr>
<tr><th>Environments</th><td>xodus-openAPI</td><td>xodus-environment</td></tr>
<tr><th>Entity Stores</th><td>xodus-openAPI</td><td>xodus-entity-store</td></tr>
<tr><th>Virtual File System</th><td><i>java.io</i> API</td><td>xodus-vfs</td></tr>
</table>