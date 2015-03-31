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
    public void OnUserRegistered() {
        Log.i("YourClass", "User registered!");
        DataspinManager.Instance().RegisterDevice("<notification_id_goes_here>");
    }
    …
}
```

**It's mandatory to use this function at the beginning of the Dataspin Analytics SDK lifecycle after registering user and before starting session**

###Starting Session
As soon as user and device are registered we can start session. To do that simply call `DataspinManager.Instance().StartSession();`

As soon as interface function `void OnSessionStarted();` is triggered server is recording session data and we can move on to other requests.

At this point your code should look something like this:
```
public class YourClass implements IDataspinListener {
    YourClass() {
        new DataspinManager(this);
    }

    @Override
    public void OnUserRegistered(String user_uuid) {
        Log.i("YourClass", "User registered!");
        DataspinManager.Instance().RegisterDevice("<notification_id_goes_here>");
    }
    @Override
    public void OnDeviceRegistered() {
        Log.i("YourClass", "Device registered!");
        DataspinManager.Instance().StartSession();
    }
    @Override
    public void OnSessionStarted() {
        Log.i("YourClass", "Session Started!");
        // From this point we can start doing tracking requests
    }
    …
}
```


## Next: [Using Dataspin Analytics SDK](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK)