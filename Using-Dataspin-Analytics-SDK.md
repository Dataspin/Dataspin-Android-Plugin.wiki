* [Basic Requests and response handling](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#basic-requests-and-response-handling)
    + [Registering User and Device](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#registering-user-and-device)
    + [Starting Session](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#starting-session)

***

##Basic requests and response handling

This section will walk you through how to make requests and listen to responses with Dataspin Analytics SDK.

All of the methods listed below are non-static members of the DataspinManager class and should be called in the following pattern: DataspinManager.Instance().MethodName().

###Starting and creating Dataspin instance

Before making any connections first you have to instantiate instance of DataspinManager class. There are three steps involved in doing this

1. Implement `IDataspinListener` inteface into your class 

Eg. `public class AnalyticsActivity extends ActionBarActivity implements IDataspinListener { … }`

2. Implement following override functions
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

3. Create new instance of DataspinManager. You do that simply by this: `new DataspinManager(this)`

Once you've done these, you are ready to make your first connections to Dataspin.io server

###Registering User and Device

For all user's purchases, events and actions to be registered, first we need user and device in the Dataspin database. You simply need to insert the following and specify the relevant parametres: 

`DataspinManager.Instance.RegisterUser(string name = "", string surname = "", string email = "", string google_plus_id = "", string facebook_id = "", string gamecenter_id = "");`

Ex.

`DataspinManager.Instance.RegisterUser("John", "Appleseed", "john@ds.io");`

or just 
`DataspinManager.Instance.RegisterUser();`

**It's mandatory to use this function at the beginning of the Dataspin Analytics SDK lifecycle.**

As soon as a user gets registered, their device needs to be registered too. To do that, we need to know when the user was successfully registered and fire `void DataspinManager.Instance.RegisterDevice(string notification_id = "", string carrier_name = "")`.

If you are using Android, you can leave carrier_name parameter blank, the native Android plugin will catch that for you.

To register device, you need to subscribe for `Action<string> DataspinManager.OnUserRegistered`. It's very simple:
    
    using Dataspin;
    private void OnEnable() {
        DataspinManager.OnUserRegistered += OnUserRegistered;
    }
    
    private void OnDisable() {
        DataspinManager.OnUserRegistered -= OnUserRegisered;
    }
    
    private void OnUserRegistered(string player_uuid) {
        Debug.Log("OnUserRegistered");
        DataspinManager.Instance.RegisterDevice(<GCM_ID or APN>);
    }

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