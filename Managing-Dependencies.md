# <img src="https://raw.githubusercontent.com/wiki/jetbrains/xodus/xodus.png" width=160>

Xodus artifacts are published to [Maven Central](https://search.maven.org/search?q=org.jetbrains.xodus%20-dnq%20-time). The latest version is `1.3.232`. Besides that, daily builds are published to [Space Repository](https://packages.jetbrains.team/maven/p/xodus/xodus-daily).

Your project can use different Xodus API layers and can consist of API and implementation parts (subprojects, modules). Different parts of the project require different Xodus dependencies. If your project consists of an API and implementation parts, you probably want to define different dependencies for each.

[API](https://github.com/JetBrains/xodus/wiki/Managing-Dependencies#api)
<br/>[Environments](https://github.com/JetBrains/xodus/wiki/Managing-Dependencies#environments)
<br/>[Entity Stores](https://github.com/JetBrains/xodus/wiki/Managing-Dependencies#entity-stores)
<br/>[VFS](https://github.com/JetBrains/xodus/wiki/Managing-Dependencies#vfs)
<br/>[Database Encryption](https://github.com/JetBrains/xodus/wiki/Managing-Dependencies#database-encryption)

## API

If you use [Environments](https://github.com/JetBrains/xodus/wiki/Environments) or [Entity Stores](https://github.com/JetBrains/xodus/wiki/Entity-Stores), it is enough to make the API part of your project dependent on the `xodus-openAPI` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-openAPI</artifactId>
    <version>1.3.232</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    api 'org.jetbrains.xodus:xodus-openAPI:1.3.232'
}
```

## Environments

If your project uses the [Environments](https://github.com/JetBrains/xodus/wiki/Environments) API, define a dependency on the `xodus-environment` artifacts for implementation:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-environment</artifactId>
    <version>1.3.232</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    implementation 'org.jetbrains.xodus:xodus-environment:1.3.232'
}
```

## Entity Stores

If your project uses the [Entity Stores](https://github.com/JetBrains/xodus/wiki/Entity-Stores) API, define dependencies on the `xodus-entity-store`, `xodus-environment` and `xodus-vfs` artifacts for implementation:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-entity-store</artifactId>
    <version>1.3.232</version>
</dependency>
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-environment</artifactId>
    <version>1.3.232</version>
</dependency>
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-vfs</artifactId>
    <version>1.3.232</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    implementation 'org.jetbrains.xodus:xodus-entity-store:1.3.232'
    implementation 'org.jetbrains.xodus:xodus-environment:1.3.232'
    implementation 'org.jetbrains.xodus:xodus-vfs:1.3.232'
}
```

## VFS

If your project uses [Virtual File Systems](https://github.com/JetBrains/xodus/wiki/Virtual-File-Systems), define dependencies on the `xodus-vfs` and `xodus-environment` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-vfs</artifactId>
    <version>1.3.232</version>
</dependency>
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-environment</artifactId>
    <version>1.3.232</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    implementation 'org.jetbrains.xodus:xodus-vfs:1.3.232'
    implementation 'org.jetbrains.xodus:xodus-environment:1.3.232'
}
```
All the information that is provided above is summarized in the following table:
<br><table>
<tr><td></td><th>API Dependencies</th><th>Implementation Dependencies</th></tr>
<tr><th>Environments</th><td>xodus-openAPI</td><td>xodus-environment</td></tr>
<tr><th>Entity Stores</th><td>xodus-openAPI</td><td>xodus-entity-store, xodus-environment, xodus-vfs</td></tr>
<tr><th>Virtual File Systems</th><td><i>java.io</i> API</td><td>xodus-vfs, xodus-environment</td></tr>
</table>

## Database Encryption

To use database encryption, define a dependency on the `xodus-crypto` artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.jetbrains.xodus</groupId>
    <artifactId>xodus-crypto</artifactId>
    <version>1.3.232</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    implementation 'org.jetbrains.xodus:crypto:1.3.232'
}
```

If you use built-in `jetbrains.exodus.crypto.streamciphers.JBChaChaStreamCipherProvider` stream cipher provider (which is recommended) no other dependendecies are needed. Otherwise you have to define a dependency on the [Legion of the Bouncy Castle](https://www.bouncycastle.org) artifacts:
```xml
<!-- in Maven project -->
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcpg-jdk15on</artifactId>
    <version>1.65</version>
</dependency>
```
```groovy
// in Gradle project
dependencies {
    implementation 'org.bouncycastle:bcpg-jdk15on:1.65'
}
```
