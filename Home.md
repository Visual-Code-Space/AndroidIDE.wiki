# AndroidIDE Developer's Wiki

General information/guide about building the AndroidIDE project locally. User's wiki is available at https://androidide.com/docs.

## Projects

All source code that belongs to AndroidIDE are split between repositories under the [AndroidIDEOfficial](https://github.com/AndroidIDEOfficial) GitHub organisation.

- [AndroidIDE](https://github.com/AndroidIDEOfficial/AndroidIDE) - The AndroidIDE application sources.
- [terminal-packages](https://github.com/AndroidIDEOfficial/terminal-packages) - patches and build system for the terminal packges (fork of [termux-packages](https://github.com/termux/termux-packages)).
- [android-tree-sitter](https://github.com/AndroidIDEOfficial/android-tree-sitter) - Java bindings for the [`tree-sitter`](https://github.com/tree-sitter/tree-sitter) library for fast and incremental syntax analysis.
- [androidide-tools](https://github.com/AndroidIDEOfficial/androidide-tools) - basic bash scripts for AndroidIDE (including the installation script). The Android SDK updates and build/platform tools for AndroidIDE are released in this repository.
- [tree-sitter-*](https://github.com/orgs/AndroidIDEOfficial/repositories?q=tree-sitter&type=all&language=&sort=) - tree sitter grammars for AndroidIDE.

This wiki provides information about building the [AndroidIDE](https://github.com/AndroidIDEOfficial/AndroidIDE) project. To build other projects, visit the respective GitHub repositories.

## External projects

Apart from the projects that are hosted under the GitHub organisation, AndroidIDE also uses other projects. Some of them are listed below.

- [sora-editor](https://github.com/Rosemoe/sora-editor) - A multifunctional Android code editor library.
- [AOSP](https://cs.android.com) - AndroidIDE uses projects from the Android Open Source Project.
  - [aaptcompiler*](https://github.com/AndroidIDEOfficial/AndroidIDE/tree/dev/subprojects/aaptcompiler) - for parsing and analyzing XML sources in Android modules.
  - [layoutlib-api*](https://github.com/AndroidIDEOfficial/AndroidIDE/tree/dev/subprojects/layoutlib-api) - The layoutlib API (required by aaptcompiler).
  - [tools-common](https://cs.android.com/android-studio/platform/tools/base/+/mirror-goog-studio-main:common/) - Android SDK Commons.
  - other tools from AOSP (listed in version catalog)
- [nb-javac-android*](https://github.com/AndroidIDEOfficial/nb-javac-android) - The JDK 17's Java Compiler ported for Android (based on [`nb-javac`](https://github.com/oracle/nb-javac)). It includes the following modules :
  - `java-compiler` - Java Compiler API.
  - `jdk-compiler` - Java Compiler (internal) implementation.
  - `jdk-jdeps`
- [javapoet*](https://github.com/square/javapoet) - for dynamically creating Java files.
- [eclipse-lemminx*](https://github.com/eclipse/lemminx) - The DOM API from the Eclipse LemMinX project.
- [jaxp*](https://www.google.com/search?q=jaxp&oq=jaxp&aqs=chrome..69i57.1929j0j4&sourceid=chrome&ie=UTF-8) - for parsing & processing XML files (required by LemMinX's Parser).
- [flashbar*](https://github.com/aritraroy/Flashbar) - for showing (interactive) messages in the IDE.
- [fuzzywuzzy*](https://github.com/xdrop/fuzzywuzzy) - for fuzzy matching completion items.

_Projects marked with `*` are included directly in AndroidIDE (i.e. they are built from source)._

## Other repositories

These are some of the projects that are not directly linked with AndroidIDE but can still be helpful to users/developers :

- [itsaky/platform-tools](https://github.com/itsaky/platform-tools) - Patches and build configuration for building Android build/platform tools for AndroidIDE.
- [MrIkso/AndroidIDE-NDK](https://github.com/MrIkso/AndroidIDE-NDK) - Script for installing NDK in AndroidIDE.

## Translations

Translations are managed on Crowdin. You can visit the [Crowdin project page](https://crowdin.com/project/androidide) to help with the translations.

AndroidIDE is translated into 10+ languages, thanks to all the [Crowdin contributors](https://crowdin.com/project/androidide/members).

## Help & Support

- [Telegram group](https://t.me/androidide_discussions) - You can join the Telegram group to discuss bugs, features and suggestions.
- [Telegram channel](https://t.me/AndroidIDEOfficial) - Join the channel to get latest updates about AndroidIDE.

If you have any questions or need assistance with the contribution process, please don't hesitate to reach out. We value your commitment to open source and look forward to collaborating with you.