Java module descriptors identify dependencies by module name, but Maven repositories index artifacts by group ID and artifact ID. Neither system defines how to find a Maven artifact from its Java module name.

`jig` gives each module a well-known Maven coordinate derived from its module name. That coordinate provides a stable place to publish either the module itself or a relocation to the artifact that contains it.

## Make a module locatable

For a reverse-DNS module name, the **canonical module coordinate** is:

```text
<module-namespace>:<complete-module-name>
```

The module namespace is the top private domain at the beginning of the module name. For example, the namespace of `com.netflix.tools.ja` is `com.netflix`, giving it the canonical coordinate:

```text
com.netflix:com.netflix.tools.ja
```

The complete module name is always used as the artifact ID. This makes the coordinate unambiguous and gives module-first tools a deterministic location to query.

To ensure that a module is locatable, publish one of the following at its canonical coordinate:

- The module artifact itself
- A Maven relocation POM pointing to the artifact's existing publication coordinate

For example, module `org.slf4j` is published as `org.slf4j:slf4j-api`. A relocation at the canonical coordinate `org.slf4j:org.slf4j` makes that relationship explicit:

```xml
<project>
  <modelVersion>4.0.0</modelVersion>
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

Because the relocation does not specify a target version, a relocation published at the earliest applicable version can locate later versions of the module. A separate relocation is not required for every release.

| Module name | Canonical module coordinate | Published artifact coordinate |
|---|---|---|
| `org.osgi.core` | `org.osgi:org.osgi.core` | `org.osgi:org.osgi.core` |
| `org.slf4j` | `org.slf4j:org.slf4j` | `org.slf4j:slf4j-api` |
| `com.fasterxml.jackson.databind` | `com.fasterxml:com.fasterxml.jackson.databind` | `com.fasterxml.jackson.core:jackson-databind` |
| `com.github.some_author.library` | `com.github.some-author:com.github.some_author.library` | `com.github.some-author:library` |

For namespaces based on code-host ownership, the account name is part of the namespace. For example, `com.github.some_author` maps to the Maven namespace `com.github.some-author`; `_` in a Java module name represents `-` in the corresponding Maven namespace.

When no artifact or relocation has been published at the canonical coordinate, `jig` searches likely artifact coordinates, published BOMs, and a small set of ecosystem aliases. Any candidate is checked against the requested module identity. This fallback supports existing publications, but authors should publish at the canonical coordinate or place a relocation there rather than depend on inference.

### Inspect module location

Use `--verbose` to see how a module name is mapped to a published artifact:

```sh
jig --verbose --add-requires org.slf4j@2.0.17
```

With an empty local repository, the location portion of the trace is:

```text
[resolve org.slf4j@2.0.17 canonical resource org.slf4j:org.slf4j:pom:2.0.17]
[resolve org.slf4j@2.0.17 locate org.slf4j http get https://repo.maven.apache.org/maven2/org/slf4j/org.slf4j/maven-metadata.xml]
[resolve org.slf4j@2.0.17 locate org.slf4j http probe https://repo.maven.apache.org/maven2/org/slf4j/org.slf4j/2.0.17/org.slf4j-2.0.17.jar]
[resolve org.slf4j@2.0.17 locate org.slf4j http probe https://repo.maven.apache.org/maven2/org/slf4j/slf4j/2.0.17/slf4j-2.0.17.jar]
[resolve org.slf4j@2.0.17 locate org.slf4j http get https://repo.maven.apache.org/maven2/org/slf4j/bom/2.0.17/bom-2.0.17.pom]
[resolve org.slf4j@2.0.17 locate org.slf4j http get https://repo.maven.apache.org/maven2/org/slf4j/slf4j-bom/2.0.17/slf4j-bom-2.0.17.pom]
[resolve org.slf4j@2.0.17 locate org.slf4j locate module org.slf4j batch-probing bom org.slf4j:slf4j-bom]
[resolve org.slf4j@2.0.17 locate org.slf4j http probe https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/2.0.17/slf4j-api-2.0.17.jar]
[resolve org.slf4j@2.0.17 locate org.slf4j locate module org.slf4j -> org.slf4j:slf4j-api (bom org.slf4j:slf4j-bom)]
[resolve org.slf4j@2.0.17 locate org.slf4j locate org.slf4j -> org.slf4j:slf4j-api]
[resolve org.slf4j@2.0.17 map org.slf4j:org.slf4j:pom:2.0.17 -> org.slf4j:slf4j-api:jar:2.0.17]
```

Here `jig` first checks the canonical coordinate, then tries artifact-name conventions and the namespace's likely BOMs. The `slf4j-bom` identifies `org.slf4j:slf4j-api`; after verifying that artifact's module identity, `jig` maps the canonical coordinate to it.

The exact probes depend on repository contents and locally cached locations. A cached lookup may contain only the final mapping.

## Look up an artifact's module name

Use `--lookup-module` to find the module name assigned to a Maven artifact:

```sh
jig --lookup-module \
  pkg:maven/org.apache.commons/commons-configuration2@2.15.1
```

```text
org.apache.commons.configuration2
```

A name declared by `module-info.class` or `Automatic-Module-Name` is used unchanged. Module authors can use either mechanism to choose the module name; publishing the artifact or a relocation at its canonical coordinate makes that name locatable.

For an older JAR without an explicit name, `jig` uses a name established by a later release of the same artifact. This allows releases before modularization to retain the module's current name.

If no release declares a name, `jig` uses a valid OSGi `Bundle-SymbolicName` or derives a name from the Maven group ID and artifact ID. Coordinate-derived names follow rules [similar to the JDK's automatic-module naming](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/module/ModuleFinder.html#automatic-modules-heading) and remove repeated prefixes:

| Maven coordinate | Derived module name |
|---|---|
| `com.netflix.spectator:spectator-api` | `com.netflix.spectator.api` |
| `org.ow2.asm:asm` | `org.ow2.asm` |
| `org.apache.commons:commons-lang3` | `org.apache.commons.lang3` |
| `javax.annotation:jsr-275` | `javax.annotation.jsr275` |

The JAR is not modified. A result is returned only when the artifact can subsequently be located by that module name.

## Use module coordinates with Maven tools

Maven clients cannot perform the module-to-artifact location process described above. `jig maven serve` exposes that process as a Maven repository, allowing Maven and other repository clients to request artifacts by canonical module coordinate.

Start the repository proxy on a fixed local port:

```sh
jig maven serve --listen 127.0.0.1:8080
```

The repository URL is written to standard output, while request and resolution traces are written to standard error. The proxy uses the repositories and credentials from the Maven settings described below.

Configure the URL as a Maven repository and request the canonical coordinate:

```sh
mvn dependency:get \
  -Dartifact=org.slf4j:org.slf4j:2.0.17 \
  -DremoteRepositories=jig::default::http://127.0.0.1:8080/
```

For this request, the proxy locates `org.slf4j:slf4j-api:2.0.17` and serves it under the canonical coordinate `org.slf4j:org.slf4j:2.0.17`.

For a canonical coordinate, the proxy serves:

- The published JAR without modifying its contents
- A generated POM whose dependencies use canonical module coordinates
- Generated Maven version metadata and checksum files
- A `<artifactId>-<version>.jar.hash` resource containing the module content hash

For an explicit module, the generated POM dependencies come from its `requires` directives. For an automatic module, they come from the selected Maven dependency graph.

The `.jar.hash` resource contains one line in this form:

```text
module:sha256:<digest>
```

This is not a hash of the JAR file itself. It hashes the ordered module resource names and contents using the JDK `ModuleHashes` algorithm. For example, the hash for `org.slf4j:org.slf4j:2.0.17` is available at:

```text
/org/slf4j/org.slf4j/2.0.17/org.slf4j-2.0.17.jar.hash
```

## Generate a Maven reactor

To import selected source modules as a Maven reactor:

```sh
cd /path/to/project

jig --module-source-path src \
  --module com.example.app \
  --generate-module-poms .
```

The final argument is the reactor root and must contain every source module in the resolved graph.

The command updates the root `pom.xml`, writes `module-info.pom` beside each selected `module-info.java`, and writes `.mvn/maven.config`. Import the root `pom.xml` into the IDE.

The generated Maven configuration makes the resolved dependencies and their sources available from `jig`'s local module repository; the repository proxy does not need to be running.

Later invocations replace the generated `module-info.pom` files and `.mvn/maven.config`. In an existing root POM, the generated reactor replaces the packaging and module list while retaining its coordinates and descriptive metadata.

## Maven settings

`jig` reads repositories, mirrors, credentials, and local repository configuration from:

```text
~/.m2/settings.xml
```

A toolchain distribution can provide additional settings at:

```text
$JAVA_HOME/conf/com.netflix.tools.jig/settings.xml
```

The two files are merged using Maven's normal global and user settings precedence. When the distribution file is absent, Maven Central remains available.

Encrypted credentials use Maven 3's [password encryption](https://maven.apache.org/guides/mini/guide-encryption.html), with the master password stored in `~/.m2/settings-security.xml`.
