The Dataspin Analytics SDK is broken up into two core sections and will get you up and running with a fully working Dataspin integration:

* [Requests](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#requests) - sending data to server
    + [Register User] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-user)
    + [Register Device] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-device)
    + [Start Session] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#start-session)
    + [Register Custom Event] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#register-custom-event)
    + [Purchase Item] (https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#purchase-item)
* [Interface Listeners](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#listeners) - receiving responses from server
    + [Example](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#example)
    + [On User Registered](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-user-registered)
    + [On Device Registered](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-device-registered)
    + [On Session Started](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-session-started)
    + [On Event Registered](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-event-registered)
    + [On Item Purchased](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-item-purchased)
    + [On Items Retrieved](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-items-retrieved)
    + [On Custom Events Retrieved](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-custom-events-retrieved)
    + [On Error Occurred](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK#on-error-occured)

***

##Requests

All the methods listed below are non-static members of the DataspinManager class and should be called in the following pattern: like Dataspin.Instance().MethodName(). 

#### DataspinManager class exposes the following methods:

#####Register User
`RegisterUser(string name, string surname, string email, string google_plus_id, string facebook_id)`

Registers a user, all parameters are optional. With `forceUpdate` you choose whether to update current user data or create a new user.  

***

#####Register Device
`RegisterDevice(string notification_id = "")`

Registers a device, the `notification_id` parameter is optional and stands for Google Cloud Messaging ID or whatever is responsible for sending push notifications.

***

#####Start Session
`StartSession()`

Starts session.

***

#####Register Custom Event
`RegisterCustomEvent(string custom_event, string extraData = null)`

Sends info about any action taken by user. The `custom_event` parameter is mandatory and you should fill out this field with event internal id. The event internal id is obtained from the console. As for obtaining the list of all events from the console, see below. The `extraData` parameter is optional and if sent, should be in the json format. 

***

#####Purchase Item
`PurchaseItem(string item_name, int amount)`

Purchases a desired item. The `item_name ` parameter is mandatory and should be the same as item name. `Amount` is optional, use it when user buys more than one item at the same time, default is 1.

***

#####Get Items
`GetItems()`

Starts request for the list of all items available on Dataspin. When data is received, event `void OnItemsListReceived(List<DataspinItem> itemsList);` will be fired.


#####Get Custom Events
`GetCustomEvents()`

Starts request for the list of all custom events available on Dataspin. When data is received, event `void OnEventsListReceived(List<DataspinEvent> eventsList);` will be fired.


##Listeners

When data is received from server, `IDataspinListener` fires an event containing all relevant data. To receive the  data, you must subscribe to the following callbacks. 

#### Example:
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

#### IDataspinListener exposes the following events:

#####On User Registered
`void OnUserRegistered(String user_uuid);`

Fired when user is registered successfully. Contains Dataspin user_uuid.

***

#####On Device Registered
`void OnDeviceRegistered();`

Fired when device is registered successfully.

***

#####On Session Started
`void OnSessionStarted();`

Fired when session is started.

***

#####On Event Registered
`void OnEventRegistered(DataspinEvent event);`

Fired when event has been registered successfully.

***

#####On Item Purchased
`void OnItemPurchased(DataspinItem item);`

Fired when item has been purchased successfully. Contains `DataspinItem` just purchased.

***

#####On Items Retrieved
`void OnItemsListReceived(List<DataspinItem> itemsList)`

Fired when the list of items has been fetched from server. Contains list of `DataspinItem`s available for purchase.

***

#####On Custom Events Retrieved
`void OnEventsListReceived(List<DataspinEvent> eventsList);`

Fired when the list of custom events has been fetched from server. Contains list of `DataspinCustomEvent`s.

***

#####On Error Occurred
`void OnError(DataspinError error);`

Fired when something went wrong with client<->server communication. Contains DataspinError with all information about the error.

***