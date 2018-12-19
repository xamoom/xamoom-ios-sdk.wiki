In this topic you will lern how to handle Push Notification, register a device for GeoPush and handling GeoPush.
xamoom differs two different kind of Push Services. 
* The first way is the standard way, with the NotificationCenter. This kind of Notification handling is used for showing [iBeacon]() Notifications. 
* The second way is recommended if you want to implement GeoPush. For this implementation multiple steps are required.

## Geo Push
With our push notification service you can either send a notification to every user, or just a selected part of users who are in a certain radius around a point.
To handle them in your app, you have to implement [Fire Base Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/ios/client) and register your app for [APN](https://developer.apple.com/documentation/usernotifications/registering_your_app_with_apns).

When you successfully set up Firebase to your project and registered your app for APN, you just have to register the receiveing devices in our system. This is would be done with the **pushDevice()** call from [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

### Implementation
1. Read in the [Firebase Cloud Messaging implementation guide](https://firebase.google.com/docs/cloud-messaging/ios/client).
2. Also read [APN](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html#//apple_ref/doc/uid/TP40008194-CH8-SW1)
3. Register your app for Push Notifications at [Apples developer console](https://developer.apple.com).
4. In AppDelegate's didRegisterForRemoteNotificationsWithDeviceToken function, save the FCM token in [XMMSimpleStorage](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMSimpleStorage.m) and call the [pushDevice](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.m#L703) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).
```swift
func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken:   Data) {
    InstanceID.instanceID().instanceID { (result, error) in
      if let result = result {
        print("Remote instance ID token: \(result.token)")
        print("token: ", result.token)
        XMMSimpleStorage().saveUserToken(result.token)
        XMMEnduserApi("your-api-key").pushDevice()
      } else if let error = error {
        print("Error fetching remote instance ID: \(error)")
      }
    }
  }
```
5. Finally store the current user location to XMMSimpleStorage and also call [pushDevice](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.m#L703) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h). The best place to add this logic is in CLLocationManagerDelegates didUpdateLocations function.

```swift
func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    if let location = locations.first {
      let dic = ["lat" : location.coordinate.latitude,
                 "lon" : location.coordinate.longitude]
      XMMSimpleStorage().saveLocation(dic)
      XMMEnduserApi("your-api-key").pushDevice()
    }
  }
```
**Note:** Every Time the FCM token is refreshing or the user changes the location (for your given distance), you should call XMMEnduserApi("your-api-key").pushDevice(). This function pushes the user location and the current FCM token and registers the device for receiving Geo Push Notifications from the CMS-System.

## Related Topics
* [iBeacons](https://github.com/xamoom/xamoom-ios-sdk/wiki/iBeacons)
* [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/ios/client)
* [APN](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html#//apple_ref/doc/uid/TP40008194-CH8-SW1)