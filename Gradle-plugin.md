# The AndroidIDE Gradle Plugin

The AndroidIDE Gradle Plugin (`:gradle-plugin` module) is used to configure the build for a project that is built **inside** AndroidIDE.

## Init Script Plugin

The [`AndroidIDEInitScriptPlugin`](https://github.com/AndroidIDEOfficial/AndroidIDE/blob/dev/gradle-plugin/src/main/java/com/itsaky/androidide/gradle/AndroidIDEInitScriptPlugin.kt) is applied using the [auto-generated](https://github.com/AndroidIDEOfficial/AndroidIDE/blob/dev/app/build.gradle.kts) Gradle initialization script. This init script configures the repositories and classpath for the root project and then applies the [`AndroidIDEPlugin`](https://github.com/AndroidIDEOfficial/AndroidIDE/blob/dev/gradle-plugin/src/main/java/com/itsaky/androidide/gradle/AndroidIDEGradlePlugin.kt) to all subprojects.

## Project Plugin

The [`AndroidIDEPlugin`](https://github.com/AndroidIDEOfficial/AndroidIDE/blob/dev/gradle-plugin/src/main/java/com/itsaky/androidide/gradle/AndroidIDEGradlePlugin.kt) configures all the subprojects. At the time of this writing, it only applies the `LogSenderPlugin` to all Android application modules (`com.android.application`).

## LogSender Plugin

The [`LogSenderPlugin`](https://github.com/AndroidIDEOfficial/AndroidIDE/blob/dev/gradle-plugin/src/main/java/com/itsaky/androidide/gradle/LogSenderPlugin.kt) adds the LogSender dependency (`:logsender` module published to Maven Central) to all the debuggable variants of the Android application module.