In this topic you will lern how to handle Push Notification, register a device for GeoPush and handling GeoPush.

## Push Notification
Xamoom uses two different kind of Push Services. 
* The first way is the standard way, with the NotificationCenter. This kind of Notification handling is used for showing iBeacon Notifications when didEnterRegion is called. 
* The second way is recommended if you want to implement GeoPush. For this implementation multiple steps are required.

## Geo Push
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

## Beacon Notification
To show a notification if a user enters a beacon region you need to implement the Beacon logic as described in [](). After successfully add this to your project you are able to show Notifications with small adjustments.

First of all, add an struct for Notification names. 

```swift 
struct LocationNotificationName {
  static let beaconRange = NSNotification.Name.init("BeaconRangeNotification")
  static let beaconExit = NSNotification.Name.init("BeaconExitNotification")
}
```

Now add a NotificationCenter observer for beaconRange and exitBeacon to your AppDelegate 
```swift
NotificationCenter.default.addObserver(self,
                                       selector: #selector(didRangeBeacons(notification:)),
                                       name: LocationNotificationName.beaconRange,
                                       object: nil)
NotificationCenter.default.addObserver(self,
                                       selector: #selector(didExitBeaconRegion(notification:)),
                                       name: LocationNotificationName.beaconExit,
                                       object: nil)
```

After that add the two #selector functions to the AppDelegate.

```swift
@objc func didRangeBeacons(notification: Notification) {
   var beacons: [CLBeacon] = []
    
   if let items = notification.userInfo?["BEACON_KEY"] {
      beacons = items as! [CLBeacon]
   }
    
   if beacons.count > 0 {
      if let minor = beacons.first?.minor {
         api.content(withBeaconMajor: MAJOR_BEACON, minor: loadedBeacon.minor, completion: {(content, error) in
            if let error = error {
               print("Error: \(error)")
            } else if let content = content {
               print("Content: \(content)")
            }
         })
      }
   }
}
  
@objc func didExitBeaconRegion(notification: Notification) {
   if #available(iOS 10.0, *) {
      let center = UNUserNotificationCenter.current()
      center.removeAllPendingNotificationRequests()
      center.removeAllDeliveredNotifications()
   } else {
      UIApplication.shared.cancelAllLocalNotifications()
   }
   UIApplication.shared.applicationIconBadgeNumber = 0
   UIApplication.shared.cancelAllLocalNotifications()
}
```

In the didRangeBeacons: function you will get a beacon array from notifications userInfo for your given key. If the array is not empty, the content for the first item will be loaded with withBeaconMajor:minor:completion:
In the didExitBeaconRegion the current notifications will be removed from the UIApplication.

To post a notification for exitRegion add the following lines in the didExitRegion of your beacon logic implementation.

```swift
func locationManager(_ manager: CLLocationManager, didExitRegion region: CLRegion) {
   let name = LocationNotificationName.beaconExit
   let regionKey = "region"
   let center = NotificationCenter.default
   let userInfo = [regionKey: region]
   center.post(name: name, object: nil, userInfo: userInfo)
}
```

To post a notification when ranging a beacon just add the following code lines in manager:didRangeBeaconsbeacons:in region:

```swift
func locationManager(_ manager: CLLocationManager, didRangeBeacons beacons: [CLBeacon], in region: CLBeaconRegion) {
   let center = NotificationCenter.default
   center.post(name: LocationNotificationName.beaconRange, object: nil, userInfo: [LocationHelper.beaconsKey: beacons])
}
```


## Related Topics
* [iBeacons](https://github.com/xamoom/xamoom-ios-sdk/wiki/iBeacons)
* [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging/ios/client)
* [APN](https://developer.apple.com/library/archive/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/APNSOverview.html#//apple_ref/doc/uid/TP40008194-CH8-SW1)