# jig

`jig` provides module version resolution, compilation and assembly for the Java Module System. It resolves source modules, local binaries and artifacts published to Maven repositories together, then produces the standard module system arguments accepted by `javac`, `java`, `javadoc`, `jlink` and other tools.

[`ja`](https://github.com/Netflix/ja) uses `jig` for module resolution, compilation, assembly and publishing. Prefer `ja` for module development tasks, using `jig` directly to bring the same module model to another tool or build.

> [!IMPORTANT]
> This tool is currently in preview. We are collecting feedback for all of the tools together in [Discussions](https://github.com/Netflix/ja/discussions).

## Documentation

- [Getting started](Getting-Started): install `jig`, resolve and run a module, compile source modules, and look up published modules
- [Tool arguments](Tool-Arguments): compose standard options for JDK tools and resolve for a target platform
- [Source modules](Source-Modules): declare version, compilation, runtime access, annotation processing, and dependency integrity metadata
- [Maven module namespace](Maven-Module-Namespace): map Java module names to Maven artifacts, serve the namespace, generate Maven reactors, and configure repositories
- [Publishing modules](Publishing-Modules): assemble, install, and deploy module artifacts
- [Command reference](Command-Reference): command forms and an overview of resolution options
