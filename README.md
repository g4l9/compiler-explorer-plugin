> ⚠️ Archived: This project is no longer actively maintained. No further updates, bug fixes, or support will be provided.

# Compiler Explorer Button

[![Version](https://img.shields.io/jetbrains/plugin/v/com.github.teinnsei.compiler_explorer)](https://plugins.jetbrains.com/plugin/18924-compiler-explorer-button)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/com.github.teinnsei.compiler_explorer)](https://plugins.jetbrains.com/plugin/18924-compiler-explorer-button)
[![Average time to resolve an issue](http://isitmaintained.com/badge/resolution/g4l9/compiler-explorer-plugin.svg)](https://github.com/g4l9/compiler-explorer-plugin/issues)
[![Percentage of issues still open](http://isitmaintained.com/badge/open/g4l9/compiler-explorer-plugin.svg)](https://github.com/g4l9/compiler-explorer-plugin/issues)
[![Gitpod ready-to-code](https://img.shields.io/badge/Gitpod-ready--to--code-blue?logo=gitpod)](https://gitpod.io/#https://github.com/g4l9/compiler-explorer-plugin)

## Usage

Plugin allow to open a file in Compiler Explorer (godbolt.org) from EditorPopupMenu (right-click in editor) or using `ctrl meta shift C` / `ctrl meta shift E` hotkeys

![example_cpp_dialog.png](docs/img/example_cpp_dialog.png)
![example_cpp_explorer.png](docs/img/example_cpp_explorer.png)
![example_java_dialog.png](docs/img/example_java_dialog.png)
![example_java_explorer.png](docs/img/example_java_explorer.png)


## Build

### Build zip plugin

```bash
./gradlew buildPlugin
```

Windows

```bash
.\gradlew.bat buildPlugin
```

### Run plugin in debug mode

Linux/MacOS

```bash
./gradlew runIde --debug-jvm
```

Windows

```bash
.\gradlew.bat runIde --debug-jvm
```
