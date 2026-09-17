# Maven module namespace

The module system identifies dependencies by Java module name, while Maven repositories locate artifacts by group and artifact coordinates. The module namespace maps between those identities so modules can be requested by name and version.

Artifacts with an explicit module descriptor or `Automatic-Module-Name` retain that identity. When an artifact has no Java module name, a stable automatic-module name is derived without modifying the JAR.

## Module location

Maven group IDs and Java module names often share a reverse-DNS namespace, but a module name does not identify where that namespace ends or how the remainder maps to a Maven artifact ID.

Two coordinates are relevant:

- The **canonical module coordinate** is derived from module identity as `<namespace>:<module-name>`
- The **canonical Maven coordinate** is the artifact's published location and may have a different group ID or artifact ID

The canonical module artifact ID is always the complete Java module name. Consumers request this stable coordinate, which either contains the artifact or redirects to its canonical Maven coordinate.

Within a Java module name, `_` represents `-` in the corresponding Maven namespace. It is translated when deriving Maven group IDs and artifact-name candidates, but the canonical module artifact ID remains the exact Java module name.

| Module name | Canonical module coordinate | Canonical Maven coordinate |
|---|---|---|
| `org.osgi.core` | `org.osgi:org.osgi.core` | `org.osgi:org.osgi.core` |
| `org.slf4j` | `org.slf4j:org.slf4j` | `org.slf4j:slf4j-api` |
| `com.fasterxml.jackson.databind` | `com.fasterxml:com.fasterxml.jackson.databind` | `com.fasterxml.jackson.core:jackson-databind` |
| `com.github.some_author.library` | `com.github.some-author:com.github.some_author.library` | `com.github.some-author:library` |

Module authors can establish the canonical location in either of two ways:

- Publish the artifact directly at its canonical module coordinate
- Publish a Maven relocation POM from the canonical module coordinate to its canonical Maven coordinate

When neither is possible, the next-best convention is to use the complete module name as the artifact ID at the canonical Maven coordinate. For example, `org.eclipse.sisu:org.eclipse.sisu.plexus` unambiguously identifies module `org.eclipse.sisu.plexus` when the group ID belongs to that module's namespace.

Existing artifacts may use other Maven naming conventions. As a compatibility fallback, likely coordinates, published BOMs, and known ecosystem aliases are searched and the resulting module identity is verified. Successful locations are exposed at the canonical module coordinate and retained in the local Maven repository.

A relocation POM makes the mapping explicit:

```xml
<project>
  <groupId>org.slf4j</groupId>
  <artifactId>org.slf4j</artifactId>
  <version>1.0.0</version>
  <packaging>pom</packaging>
  <distributionManagement>
    <relocation>
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-api</artifactId>
    </relocation>
  </distributionManagement>
</project>
```

A relocation published at the earliest applicable version can direct later versions without requiring a relocation POM for every release.

## Serve the module namespace

Start a Maven repository proxy for the canonical module namespace:

```sh
jig maven serve --listen 127.0.0.1:8080
```

The repository URL is written to standard output and request logs are written to standard error. Configure the URL as a normal Maven repository, then request modules through their canonical coordinates:

```sh
mvn dependency:get \
  -Dartifact=org.slf4j:org.slf4j:2.0.17 \
  -DremoteRepositories=jig::default::http://127.0.0.1:8080/
```

The proxy serves ordinary Maven artifacts and metadata. Clients do not need a custom artifact type or extension.

## Module POMs

Generate a Maven reactor for IDE import and other tools that understand the Maven project model:

```sh
cd /path/to/project

jig --module-source-path src \
  -m com.example.app \
  --generate-module-poms .
```

The root must be a common ancestor of every selected source module. The command merges the reactor into its `pom.xml` and writes `module-info.pom` beside each selected `module-info.java`. Maven accepts these explicit POM paths as reactor modules.

The root defaults to the coordinate `local:<directory-name>-parent:0` when its POM does not provide coordinates. Module POMs use canonical module coordinates with version `0`. Each module directory is configured as its Java source and resource root. Java sources, module metadata, and Maven output are excluded from resource copying. The module's configured release determines the Maven compiler language level.

The command also writes `.mvn/maven.config`, configuring the resolved module repository as `maven.repo.local.tail`. Static dependencies are included and dependency sources are resolved into that repository before import.

## Module naming

Module identity is selected in this order:

1. The name in `module-info.class`
2. `Automatic-Module-Name` in the JAR manifest
3. A Java module name established by the latest published version of the artifact
4. A valid name from the OSGi `Bundle-SymbolicName` manifest header
5. A name derived from the Maven coordinates

Consulting the latest published version allows an older unnamed JAR to use a Java module name adopted by a newer release. OSGi directives and attributes are not part of the module name and do not override an explicit Java module identity.

When no published version or manifest supplies a name, the group ID and artifact ID are normalized using rules [similar to the JDK](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleFinder.html#automatic-modules-heading). Duplicate prefixes are removed:

| Maven coordinate | Derived module name |
|---|---|
| `com.github.ricksbrown:cowsay` | `com.github.ricksbrown.cowsay` |
| `com.netflix.spectator:spectator-api` | `com.netflix.spectator.api` |
| `com.netflix.spectator:spectator-ext-jvm` | `com.netflix.spectator.ext.jvm` |
| `org.ow2.asm:asm` | `org.ow2.asm` |
| `org.apache.commons:commons-lang3` | `org.apache.commons.lang3` |
| `org.junit.platform:junit-platform-commons` | `org.junit.platform.commons` |
| `javax.annotation:jsr-275` | `javax.annotation.jsr275` |
| `commons-cli:commons-cli` | `commons.cli` |

## Maven settings

Repository configuration is read from the distribution settings at:

```text
$JAVA_HOME/conf/com.netflix.tools.jig/settings.xml
```

and merged with user settings from:

```text
~/.m2/settings.xml
```

Normal Maven global and user precedence applies. Distribution settings define repository topology, mirrors, and server IDs. User settings provide credentials, local repository configuration, and other user-specific values. To encrypt credentials, follow Maven 3's [password encryption guide](https://maven.apache.org/guides/mini/guide-encryption.html) and keep the generated master password in `~/.m2/settings-security.xml`.

When no distribution settings file is present, Maven Central and the user settings remain available.
