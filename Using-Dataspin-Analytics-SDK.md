##Starting work with DataspinManager library

This section will walk you through how to make requests and listen to responses with Dataspin Analytics SDK.

All of the methods listed below are non-static members of the DataspinManager class and should be called in the following pattern: DataspinManager.Instance().MethodName().

###Starting Dataspin lifecycle

Before making any connections first you have to instantiate instance of DataspinManager class. There are fours steps involved in doing this

- Implement `IDataspinListener` inteface into your class 

Eg. `public class AnalyticsActivity extends ActionBarActivity implements IDataspinListener { … }`

- Implement following override functions
```
void OnUserRegistered(String uuid);
void OnDeviceRegistered();
void OnSessionStarted();
void OnSessionEnded();
void OnItemPurchased(DataspinItem item);
void OnEventRegistered(DataspinEvent event);
void OnItemsListReceived(List<DataspinItem> itemsList);
void OnEventsListReceived(List<DataspinEvent> eventsList);
void OnError(DataspinError error);
```

- Create new instance of DataspinManager. You do that simply by this: `new DataspinManager(this)`

- Call `DataspinManager.Instance().SetApiKey(String ClientName, String APIKey, String AppVersion, boolean isDebug, Context context);`

Eg. `DataspinManager.Instance().SetApiKey("hyperbees", "abcdabcdabcdabcdabcdabcd", "1.0", false, this.GetApplicationContext());`

Once you've done these, you are ready to make your first connections to Dataspin.io server

#####Example Code

If you're stuck or don't know how to implement these steps, here is handful piece of code which illustrates whole process.

```
public class AnalyticsActivity extends ActionBarActivity implements IDataspinListener {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        new DataspinManager(this);
        DataspinManager.Instance().SetApiKey("hyperbees", "43ea8f0b9db51c481d75db81d402cf68c6988f08", "1.0", true, this.getApplicationContext());

    @Override
    public void OnUserRegistered(String user_uuid) {
        DataspinManager.Instance().RegisterDevice(null);
    }

    @Override
    public void OnDeviceRegistered() {
        Log.i("AnalyticsActivity", "Device registered!");
    }
}
```

**It's mandatory to use this function at the beginning of the Dataspin Analytics SDK lifecycle after registering user and before starting session**

## Next: [Basic Requests](https://github.com/Dataspin/Dataspin-Android-Plugin/wiki/Basic-Requests)