When successfully completed the [iBeacon]() setup, you can now display a beacon notification. This notifications will be shown in fore and background when a user is nearby a beacon.

# Implementation 

There are a few steps to do, till you first notification can be shown. 

## 1. Notification names

First of all, add a struct for your notification names. This will ensure that your beacon names are unique in the whole app. That is important because we register observers for this names.

```swift 
struct LocationNotificationName {
  static let beaconRange = NSNotification.Name.init("BeaconRangeNotification")
  static let beaconExit = NSNotification.Name.init("BeaconExitNotification")
}
```

## 2. NotificationCenter observer

As mentioned you have to add observers to show notifications. Add this NotificationCenter observers in your AppDelegate.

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

## 3. Post a notification 

To post a notification as a user exits a region or when no beacons get ranged you have to adjust the CLLocationManagerDelegates you have implemented earlier. In **locationManager(manager:, didExitRegion, region:)** you have to add the following lines to post a notification when a user exits a region.

```swift
func locationManager(_ manager: CLLocationManager, didExitRegion region: CLRegion) {
   let name = LocationNotificationName.beaconExit
   let regionKey = "region"
   let center = NotificationCenter.default
   let userInfo = [regionKey: region]
   center.post(name: name, object: nil, userInfo: userInfo)
}
```

To post a notification when ranging a beacon just extend the **locationManager(manager: , didRangeBeacons:, region:)** delegate function.

```swift
func locationManager(_ manager: CLLocationManager, didRangeBeacons beacons: [CLBeacon], in region: CLBeaconRegion) {
   let center = NotificationCenter.default
   center.post(name: LocationNotificationName.beaconRange, object: nil, userInfo: ["BEACON_KEY": beacons])
}
```

## 4. Selector functions

To react on a posted notification add the **didRangeBeacons(notification:)** function to your AppDelegate. In this example we get the beacon array of the notification and then we [load a page](https://github.com/xamoom/xamoom-ios-sdk/wiki/Load-pages#content-with-beacon) (content) for the array's first beacon. Therefor we get the minor beacon id of the first beacon.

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
```

When a user exits a beacon region all registered notification should be removed from the Notification Center. For that implement the **didExitBeaconRegion(notification:) function in your AppDelegate.

```swift  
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

## Next Step 
* [Push Notification](https://github.com/xamoom/xamoom-ios-sdk/wiki/Push-Notifications)