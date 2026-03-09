---
_edit_last: "1"
_jd_post_styling_mobile: ""
_jd_post_styling_print: ""
_jd_post_styling_screen: ""
_jd_style_this: ""
_jetpack_related_posts_cache:
  8f6677c9d6b0f903e98ad32ec61f8deb:
    expires: 1731444478
    payload:
      - id: 20
      - id: 64
      - id: 127
_syntaxhighlighter_encoded: "1"
author: srodrigo
categories:
  - android
  - scala
date: "2016-10-18T08:31:03+00:00"
dsq_thread_id: "5232125174"
guid: http://srodrigo.me/?p=196
parent_post_id: null
post_id: "196"
title: Setting up Scala on Android
url: /setting-up-scala-on-android/

---
Scala can be used to build Android applications, as an alternative to Java or Kotlin. Unlike them, setting up an Android project in Scala with SBT is not straightforward, and can give us some headaches to get it right. To show how this can be done, we are going to create new project template using the Android SDK Plugin for SBT.

## Required tools

In order to develop Android apps in Scala, you need a minimum set of tools: [Homebrew](http://www.scala-sbt.org/) and [Android SDK](https://developer.android.com/studio/index.html).

### Install SBT

You can install SBT on Mac OSX using [brew](http://brew.sh/).

\[bash\]
$ brew install sbt
\[/bash\]

To install SBT on other operating systems, you can follow the [instructions](http://www.scala-sbt.org/0.13/docs/Setup.html) on the official documentation.

### Install the Android SDK

You can just download the latest version of the Android SDK from the [Developer website](https://developer.android.com/studio/index.html) and follow the installation instructions.
Alternatively, you can install [Android Studio](https://developer.android.com/studio/index.html), which comes with the Android SDK and emulators.

### Set the ANDROID\_HOME environment variable

On Mac OSX/Linux, you can just export the variable

\[bash\]
$ export ANDROID\_HOME=path\_to\_your\_android\_sdk
\[/bash\]

or add it to your bash\_rc or bash\_profile.

NOTE: On Mac OSX, if Android Studio is installed, the Android SDK is usually located at /Users/your\_user\_name/Library/Android/sdk/

## Add SBT plugin

The easiest way to install the Android SDK Plugin for SBT is to do it globally. For this, you'll need to create a file in the SBT plugins folder:

\[bash\]
~/.sbt/0.13/plugins/android.sbt
\[/bash\]

and add the following line:

\[bash\]
addSbtPlugin("org.scala-android" % "sbt-android" % "1.7.0")
\[/bash\]

## Create the Android project

Let's create a folder for our Android project:

\[bash\]
$ mkdir my-project
$ cd my-project
\[/bash\]

Now, we are going to use the SBT plugin to create a template project. First, run SBT:

\[bash\]
$ sbt
\[/bash\]

Then, use the plugin to create the project.

\[bash\]
\> gen-android <package\_name> <project\_name>
\[/bash\]

For example:

\[bash\]
\> gen-android com.codurance scala\_on\_android
\[/bash\]

The project structure created looks like this:

\[text\]
my-project/
\|\-\- project/
\| \|\-\- android.sbt
\| \|\-\- build.properties
\|\-\- src/
\| \|\-\- androidTest/
\| \|\-\- java/
\| \|\-\- com/
\| \|\-\- codurance/
\| \|\-\- Junit3MainActivityTest.java
\| \|\-\- Junit4MainActivityTest.java
\| \|\-\- main/
\| \|\-\- res/
\| // Android resorces folders
\| \|\-\- scala/
\| \|\-\- com/
\| \|\-\- codurance/
\| \|\-\- MainActivity.scala
\| \|\-\- AndroidManifest.xml
\|\-\- build.sbt
\|\-\- lint.xml
\[/text\]

The SBT plugin creates a project structure with the minimum files needed to run an Android project, plus a setup for running instrumentation tests. Notice that the test classes generated are in Java, and the MainActivity is in Scala.

The most interesting file is build.sbt. I've added some comments to explain what's the purpose of each line.

\[java\]
// Version of the Scala runtime
scalaVersion := "2.11.8"

// Use the Android plugin
enablePlugins(AndroidApp)
// Add support for vector drawables
useSupportVectors

// Android version code (Same as versionCode on Gradle projects)
versionCode := Some(1)
// Android version name (Same as versionName on Gradle projects)
version := "0.1-SNAPSHOT"

// Instrumentation tests runner (Same as testInstrumentationRunner on Gradle projects)
instrumentTestRunner :=
"android.support.test.runner.AndroidJUnitRunner"

// Android platform target (Same as targetSdkVersion on Gradle projects)
platformTarget := "android-24"

// Java compile options
javacOptions in Compile ++= "-source" :: "1.7" :: "-target" :: "1.7" :: Nil

// Libraries
libraryDependencies ++=
"com.android.support" % "appcompat-v7" % "24.0.0" ::
"com.android.support.test" % "runner" % "0.5" % "androidTest" ::
"com.android.support.test.espresso" % "espresso-core" % "2.2.2" % "androidTest" ::
Nil
\[/java\]

We don't even need to use the SBT plugin to generate this template. If we prefer to craft our own minimum project, we could just create the project structure for SBT and Android manually, and add only the setup that we need.

## Run the project

You will need to have an [connected Android device](https://developer.android.com/studio/run/device.html) or an [running emulator](https://developer.android.com/studio/run/emulator.html).

Once this is done, the final step is to run the application from sbt:

\[bash\]
\> android:run
\[/bash\]

You can also run it from the terminal, instead of from SBT:

\[bash\]
$ sbt android:run
\[/bash\]

## More options on build.sbt

There are other interesting options that can be included in the build.sbt file. A few of them are:

\[java\]
// Application name
name := "scala\_on\_android"
\[/java\]

\[java\]
// Min Android SDK version supported
minSdkVersion := "15"
\[/java\]

\[java\]
// Override 'android:run', to use just 'run' instead
run <<= run in Android
\[/java\]

## Integration with Android Studio

From this point, you could develop your Android apps in Scala using a text editor and sbt. But it would be good to be able to use the official IDE, which offers a lot of useful tools. It's also possible to use IntelliJ, but I won't go into this detail in this post.

Before we start, we'll need to install both the [Scala](https://plugins.jetbrains.com/plugin/1347) and [SBT plugins](https://plugins.jetbrains.com/plugin/5007) for Android Studio.

To import our project, open Android Studio and select Import project (Eclipse, ADT, Gradle, etc.).

Select Import project from external module, and SBT:

[![scala-on-android_import-sbt](/wp-content/uploads/2016/10/scala-on-android_import-sbt.png)](/wp-content/uploads/2016/10/scala-on-android_import-sbt.png)

Select your Android SDK on the Project SDK option, and check Sources, Javadocs and Sources for SBT and plugins:

[![scala-on-android_import-sdk](/wp-content/uploads/2016/10/scala-on-android_import-sdk.png)](/wp-content/uploads/2016/10/scala-on-android_import-sdk.png)

On Project Settings/Modules select the project module and click on +, and Add Android under the Framework section. On the Structure tab, replace all /.idea/modules paths with /src/main:

[![scala-on-android_proj-structure-module](/wp-content/uploads/2016/10/scala-on-android_proj-structure-module.png)](/wp-content/uploads/2016/10/scala-on-android_proj-structure-module.png)

Now that the project is set up, we can try to run it. Create a new Run/Debug Configuration. Select Android App and give it a name (e.g. app).

On the General tab, select the Module. We also need to configure how to run the app with SBT. On the Before launch section, remove the default Gradle-aware Make task clicking on -:

[![scala-on-android_run-debug-config](/wp-content/uploads/2016/10/scala-on-android_run-debug-config.png)](/wp-content/uploads/2016/10/scala-on-android_run-debug-config.png)

Finally, click on +, create a new SBT task, and add android:run. Leave the Run in current module option checked:

[![scala-on-android_run-before-launch-sbt-android-run](/wp-content/uploads/2016/10/scala-on-android_run-before-launch-sbt-android-run.png)](/wp-content/uploads/2016/10/scala-on-android_run-before-launch-sbt-android-run.png)

From now, you can run the application in the same way as any app written in Java or Kotlin.

## Conclusion

Kotlin still looks like a better fit for Android: Among other benefits, it has an easier setup, better IDE support and smaller runtime. However, the possibility of using Scala and SBT can allow developers who build their backends in Scala or want to use high level Functional Programming features to build complex apps.
