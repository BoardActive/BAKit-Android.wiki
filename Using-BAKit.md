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
                            Log.d(TAG, "[BAKitApp] getInstanceId failed", task.getException());
                            return;
                        }

                        String fcmToken = task.getResult().getToken();

                        Log.d(TAG, "[BAKit] fcmToken: " + fcmToken);

                        // Add Firebase Token to BoardActive
                        mBoardActive.setAppToken(fcmToken);

                        // Check for Location permissions
                        mBoardActive.checkLocationPermissions();

                        // Initialize BoardActive
                        mBoardActive.initialize();

                        // Register the device with BoardActive
                        mBoardActive.registerDevice(new BoardActive.PostRegisterCallback() {
                            @Override
                            public void onResponse(Object value) {
                            Log.d(TAG, value.toString());
                            Gson gson = new GsonBuilder().setPrettyPrinting().create();
                            Me me = gson.fromJson(value.toString(), Me.class);

                            JsonParser parser = new JsonParser();
                            JsonElement je = parser.parse(value.toString());
                            httpReponse.setText(gson.toJson(je));
                                Log.d(TAG, gson.toJson(je));
                            }
                        });
                    }
                });
    }
}
```



