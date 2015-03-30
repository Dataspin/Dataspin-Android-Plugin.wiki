This document will walk you through a basic Dataspin Analytics SDK integration. It is divided into the following sections:

* [Download and Installation](https://github.com/Precel/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#download-and-installation)
    + [Installing the Unity plugin](https://github.com/Precel/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#installing-the-unity-plugin)
    + [Dataspin Analytics SDK and the Unity](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#dataspin-analytics-sdk-and-the-unity)
* [Basic Requests and response handling](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#basic-requests-and-response-handling)
    + [Registering User and Device](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#registering-user-and-device)
    + [Starting Session](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Getting-Started#starting-session)


***

##Download and Installation

Download DataspinAnalyticsSDK.jar here:

[DataspinAnalyticsSDK.jar](https://github.com/Dataspin/Dataspin-Android-Plugin/releases/download/0.1/DataspinAnalyticsSDK.jar)

By downloading Dataspin Analytics SDK, you agree to our Developer Terms of Use.

###Installing the Android Plugin

If you've downloaded the Dataspin Analytics SDK Unity plugin via direct download or via github, you should paste DataspinAnalyticsSDK.jar into your /libs/ folder. 

Eg. MyGame/app/libs/

Once you've done this, navigate to Module Settings. 

![Module Settings in Android Studio](http://i61.tinypic.com/qyc0ox.png)

And go do Dependencies tab, Add DataspinAnalyticsSDK.jar by clicking + and selecting desired file.

![](http://i58.tinypic.com/20qh0rc.png)

After you do that, open your AndroidManifest.xml file and include following permissions. 

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.GET_ACCOUNTS" /> 
```

GET_ACCOUNTS permisssion is optional. If provided plugin will catch user's email for you.

Once you've done that, you are ready to implement Dataspin features into your game or app.

## Next: [Using Dataspin Analytics SDK](https://github.com/Dataspin/Dataspin_2.0-Unity-Plugin/wiki/Using-Dataspin-Analytics-SDK)