Your project can use different Xodus API layers, and it can consist of API and implementation parts (subprojects, modules). Different parts of the project require different Xodus dependencies and artifacts. Xodus artifacts are published to [Maven Central repository](http://search.maven.org). Currently, only the "1.0-SNAPSHOT" version is available. To use snapshot versions, you have to specify url of the repository for snapshots.

Suppose, you are using Gradle, then it is enough to define repositories in your project as follows:

    repositories {
        mavenCentral()  // for release artifacts
        maven {         // for snapshot artifacts
            url 'https://oss.sonatype.org/content/groups/public'
        }
    }

If you use API of the [Environments](https://github.com/JetBrains/xodus/wiki/Environments) layer you have to define dependency on the `xodus-environment` artifacts:

    dependencies {
        compile group: 'org.jetbrains.xodus', name: 'xodus-environment', version: '1.0-SNAPSHOT'
    }

A shorter definition is also ok:

    dependencies {
        compile 'org.jetbrains.xodus:xodus-environment:1.0-SNAPSHOT'
    }

To work with [Entity Stores](), make you project dependent on the `xodus-entity-store` artifacts:

    dependencies {
        compile 'org.jetbrains.xodus:xodus-entity-store:1.0-SNAPSHOT'
    }

If your project consists of API and implementation parts you probably have to define different dependencies for them. If you use [Environments](https://github.com/JetBrains/xodus/wiki/Environments) or [Entity Stores](), it is enough to make your API part dependent on the `xodus-openAPI` artifacts only:

    dependencies {
        compile 'org.jetbrains.xodus:xodus-openAPI:1.0-SNAPSHOT'
    }

Xodus openAPI contains definitions of interfaces and abstract classes sufficient to work with these two layers. As for Virtual File System, its interface is quite simple and self-contained and can be described in terms of `java.io` API, whereas implementation should depend on the `xodus-vfs` artifacts:

    dependencies {
        compile 'org.jetbrains.xodus:xodus-vfs:1.0-SNAPSHOT'
    }

This can be presented with the following table:
<br><table>
<tr><td></td><th>API Dependencies</th><th>Implementation Dependencies</th></tr>
<tr><th>Environments</th><td>xodus-openAPI</td><td>xodus-environment</td></tr>
<tr><th>Entity Stores</th><td>xodus-openAPI</td><td>xodus-entity-store</td></tr>
<tr><th>VFS</th><td><i>java.io</i> API</td><td>xodus-vfs</td></tr>
</table>