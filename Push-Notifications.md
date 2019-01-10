In this topic you will learn how to handle Push Notification, register a device for GeoPush and how to handle GeoPush.

With our push notification service you can either send a notification to every user, or just a selected group of users who are in a certain radius around a point.
To handle them in your app, you have to implement [Fire Base Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/ios/client) and register your app for [APN](https://developer.apple.com/documentation/usernotifications/registering_your_app_with_apns).

When you successfully set up Firebase in your project and registered your app for APN, you just have to register the device on our backend. This is done using the **pushDevice()** function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

# Implementation

For using Push you have to store your FCM token in our [XMMSimpleStorage](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMSimpleStorage.m), this class stores the token in the UserDefaults. This is required, because the [pushDevice](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.m#L703) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h) class will load the token and the current user location from XMMSimpleStorage. If one of them is nil, the call will not be send to the backend and the device will not be registered for Push.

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

## User location

Finally store the current user location to XMMSimpleStorage and also call the [pushDevice](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.m#L703) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h). The best place to add this logic is in CLLocationManagerDelegates didUpdateLocations function.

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

## Notification interaction
To open the related content when user clicks on the Notification you have to implement the following logic in the AppDelegate´s **userNotificationCenter(center:, didReceive response:, withCompletionHandler completionHandler)** function. The contentId will be send in the response´s **userInfo** Dictionary with the key "content-id".

```swift
func userNotificationCenter(_ center: UNUserNotificationCenter,
                              didReceive response: UNNotificationResponse,
                              withCompletionHandler completionHandler: @escaping () -> Void) {
   let userInfo = response.notification.request.content.userInfo
   let contentIdKey = "content-id"
   if let contentId = userInfo[contentIdKey] {
      print("content id: ", contentId)
      
      let controller = YourContentViewController(nibName: "YourContentViewController", bundle: Bundle.main)
      controller.contentId = contentId as! String
      
      let navigationController = self.window?.rootViewController as! UINavigationController
      navigationController.pushViewController(controller, animated: true)
   }
   completionHandler()
}
```

## Related Topics
* [iBeacons](https://github.com/xamoom/xamoom-ios-sdk/wiki/iBeacons)
* [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/ios/client)
* [APN](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html#//apple_ref/doc/uid/TP40008194-CH8-SW1)