* [Basic Requests and response handling](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#basic-requests-and-response-handling)
    + [Registering User and Device](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#registering-user-and-device)
    + [Starting Session](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#starting-session)

***

##Basic requests and response handling

This section will walk you through how to make requests and listen to responses with Dataspin Analytics SDK.

All of the methods listed below are non-static members of the DataspinManager class and should be named in the following pattern: DataspinManager.Instance.MethodName(). These methods can be called in any C# or Javascript script. The DataspinManager class will only be recognized by scripts if DataspinManager exists in the Dataspin/Scripts folder, which will happen by default when you import the Dataspin Analytics SDK assets.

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