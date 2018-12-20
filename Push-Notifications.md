In this topic you will lern how to handle Push Notification, register a device for GeoPush and handling GeoPush.

With our push notification service you can either send a notification to every user, or just a selected part of users who are in a certain radius around a point.
To handle them in your app, you have to implement [Fire Base Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/ios/client) and register your app for [APN](https://developer.apple.com/documentation/usernotifications/registering_your_app_with_apns).

When you successfully set up Firebase to your project and registered your app for APN, you just have to register the receiveing devices in our system. This is would be done with the **pushDevice()** call from [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

## Implementation

For using GeoPush you have to store your FCM token in our [XMMSimpleStorage](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMSimpleStorage.m), this class stores the token in the UserDefaults. This is required, because the [pushDevice](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.m#L703) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h) class will load the token and the current user location from XMMSimpleStorage. If one of them is nil, the call will not be send to the backend and the device will not be registered for GeoPush.

Every time the FCM token is refreshing or the user changes the location, you have to call the **pushDevice()** function. So you will update the current device with a new token or the new user location.

### FCM token
In AppDelegate's didRegisterForRemoteNotificationsWithDeviceToken function, you have to save the FCM token like this.

```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken:   Data) {
    InstanceID.instanceID().instanceID { (result, error) in
      if let result = result {
        print("Remote instance ID token: \(result.token)")
        print("token: ", result.token)
        XMMSimpleStorage().saveUserToken(result.token)
        api.pushDevice()
      } else if let error = error {
        print("Error fetching remote instance ID: \(error)")
      }
    }
  }
```

### User location

Finally store the current user location to XMMSimpleStorage and also call [pushDevice](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.m#L703) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h). The best place to add this logic is in CLLocationManagerDelegates didUpdateLocations function.

```swift
func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    if let location = locations.first {
      let dic = ["lat" : location.coordinate.latitude,
                 "lon" : location.coordinate.longitude]
      XMMSimpleStorage().saveLocation(dic)
      api.pushDevice()
    }
  }
```

## Related Topics
* [iBeacons](https://github.com/xamoom/xamoom-ios-sdk/wiki/iBeacons)
* [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/ios/client)
* [APN](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html#//apple_ref/doc/uid/TP40008194-CH8-SW1)