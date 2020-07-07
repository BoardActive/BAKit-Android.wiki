# Sample Project
BAKit comes with a working sample app. It incorporates everything you need to set up a project which incorporates the BAKit. 

# Get Started
Before you get started you will need to create your app on [BoardActive](https://app.boardactive.com).

BoardActive will provide you with two important bits of information:
* ApiKey: This is the token you will need to communicate with BoardActive's servers. To get your ApiKey you will need to go into Firebase Console and "Generate new Private Key" and provide it to us so we can generate your ApiKey. 
* AppId: This is the unique number of your app on the BoardActive platform. This is automatically created when you set up your App on BoardActive. 

### Pre-requisites
Since BAKit makes use of Firebase Cloud Messaging you will need to include FCM in your app.

[Click Here to see the Firebase tutorial](https://firebase.google.com/docs/android/setup)

[Click Here to go to the Firebase Console](https://console.firebase.google.com/u/0/)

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



## How to use the BAKit SDK

### Use BAKit SDK in your Launch Activity

```java
import com.boardactive.bakit.BoardActive;

public class MainActivity extends AppCompatActivity {

    private static final String TAG = "MainActivity";

    //Add the BoardActive Object
    private BoardActive mBoardActive;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Create an instant of BoardActive
        mBoardActive = new BoardActive(getApplicationContext());

        // Add URL to point to BoardActive REST API
        mBoardActive.setAppUrl(BoardActive.APP_URL_PROD);

        // Add AppID provided by BoardActive
        mBoardActive.setAppId("ADD_APP_ID");

        // Add AppKey provided by BoardActive
        mBoardActive.setAppKey("ADD_APP_KEY");

        // Add the version of your App
        mBoardActive.setAppVersion("1.0.0");

        // Get Firebase Token
        FirebaseInstanceId.getInstance().getInstanceId()
                .addOnCompleteListener(new OnCompleteListener<InstanceIdResult>() {
                    @Override
                    public void onComplete(@NonNull Task<InstanceIdResult> task) {
                        if (!task.isSuccessful()) {
                            Log.w(TAG, "getInstanceId failed", task.getException());
                            return;
                        }

                        String fcmToken = task.getResult().getToken();

                        // Add Firebase Token to BoardActive
                        mBoardActive.setAppToken(fcmToken);

                        // Initialize BoardActive
                        mBoardActive.initialize();

                        // Register the device with BoardActive
                        mBoardActive.registerDevice(new BoardActive.PostRegisterCallback() {
                            @Override
                            public void onResponse(Object value) {
                                Log.d("[BAkit]", value.toString());
                                onResume();
                            }
                        });
                    }
                });
    }
}
```
## Download Example App Source Code
There is an example app provided [here](https://github.com/BoardActive/BAAdDrop-Android) for Android.

## Ask for Help

Our team wants to help. Please contact us 

* Help Documentation: [http://help.boardactive.com/en/](http://help.boardactive.com/en/)
* Call us: [(657)229-4669](tel:+6572294669)
* Email Us [taylor@boardactive.com](mailto:taylor@boardactive.com)
* Online Support [Web Site](https://www.boardactive.com/)








