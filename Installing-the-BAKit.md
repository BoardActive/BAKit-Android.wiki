## Installing the BAKit SDK
BoardActive for Android supports APK 15 and greater. 

To get the most our of the BAKit SDK your app will need to allow location permissions. 

To use the BAKit SDK your will need to implement our library. 

### SDK
Include the BAKit SDK into your project with JitPack repository.

### Dependencies
Your app must include Google Play Services.  Our [Google Play Services Overview](https://developers.google.com/android/guides/overview) contains full setup and initialisation instructions.

We use JitPack as a repository service, you will add a few lines to the gradle files to import our SDK into your project. (Instructions for Maven, sbt, and leiningen available upon request)

```java
// Top-level build file where you can add configuration options common to all sub-projects/modules.
buildscript {
    repositories {
        google()
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.5.3'
        //Add the following to your Top-Level build.gradle
        classpath 'com.google.gms:google-services:4.3.3'        
    }
}
// Add JitPack repository to top level build.gradle
allprojects {
	repositories {
	...
        google()
        jcenter()
        maven {
            url 'https://jitpack.io'
        }
}
```

Include the following to your App-level build.gradle

```java
...
dependencies {
    ...
    // This line imports the BAKit-Android to your project.
    implementation 'com.github.BoardActive:BAKit-Android:2.0.3'
    ...
}
```

Include the following to your gradle.properties

```java
...
android.enableJetifier=true
android.useAndroidX=true
org.gradle.jvmargs=-Xmx1536m
```
### Include Location permissions to your android project
The BAKit SDK will check if permissions are allowed. If not, the SDK will automatically ask for location permissions. 


