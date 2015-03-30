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

###Registering User and Device

For all user's purchases, events and actions to be registered, first we need user and device in the Dataspin database. You simply need to insert the following and specify the relevant parametres: 

`DataspinManager.Instance().RegisterUser(string name, string surname, string email, string google_plus_id, string facebook_id);`

Ex.

`DataspinManager.Instance.RegisterUser("John", "Appleseed", "john@ds.io", null, null);`

As soon as a user gets registered, their device needs to be registered too. To do that, we need to know when the user was successfully registered and fire `void DataspinManager.Instance().RegisterDevice(string notification_id)`.

To register device, you need to check when user was successfuly registered and register device. You do that simply:

```
public class YourClass implements IDataspinListener {
    YourClass() {
        new DataspinManager(this);
    }

    @Override
    public void OnDeviceRegistered() {
        Log.i("YourClass", "Device registered!");
        DataspinManager.Instance().RegisterDevice("<notification_id_goes_here>");
    }
    …
}
```

**It's mandatory to use this function at the beginning of the Dataspin Analytics SDK lifecycle after registering user and before starting session**

###Starting Session
As soon as user and device are registered we can start session: 
```
using Dataspin;
...
private void OnEnable() {
    DataspinManager.OnDeviceRegistered += OnDeviceRegistered;
}
private void OnDisable() {
    DataspinManager.OnDeviceRegistered -= OnDeviceRegistered;
}
private void OnDeviceRegistered(string device_uuid) {
    DataspinManager.Instance.StartSession();
}
```

From now on the server is recording session data and we can move on to other requests.

## Next: [Using Dataspin Analytics SDK](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK)