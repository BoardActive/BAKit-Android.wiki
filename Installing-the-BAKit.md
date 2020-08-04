## Installing the BAKit SDK

BoardActive for Android supports APK 15 and greater. 

To get the most our of the BAKit SDK your app will need to allow location permissions. 

To use the BAKit SDK you will need to implement our library. 

### SDK
Include the BAKit SDK into your project with JitPack repository.

### Dependencies
Your app must include Google Play Services.  Our [Google Play Services Overview](https://developers.google.com/android/guides/overview) contains full setup and initialization instructions.

We use JitPack as a repository service, you will add a few lines to the gradle files to import our SDK into your project. (Instructions for Maven, sbt, and leiningen available upon request)

```java
// Top-level build file where you can add configuration options common to all sub-projects/modules.
buildscript {
    repositories {
        google()
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:4.0.0'

        //Add the following to your Top-Level build.gradle
        classpath 'com.google.gms:google-services:4.0.0'        
    }
}
// Add JitPack repository to top level build.gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }		
	}
}
```

Include the following to your App-level build.gradle

```java
...

android {
    compileSdkVersion 29

    defaultConfig {
	...
        //If using Jetpack include the following:
        multiDexEnabled true //added this line
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    ...
    // This line imports the BAKit-Android to your project.
    implementation 'com.github.BoardActive:BAKit-Android:2.1.5'

    //If using Jetpack include the following:
    implementation 'androidx.multidex:multidex:2.0.1'
    implementation 'com.google.guava:guava:27.0.1-android'

    ...
}
```