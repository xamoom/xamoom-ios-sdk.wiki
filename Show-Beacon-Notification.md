When successfully completed the [iBeacon]() setup, you can now display a beacon notification. This notifications will be shown in fore and background when a user is nearby a beacon.

# Implementation 

There are a few steps to do, till you first notification can be shown. 

## 1. NotificationCenter observer

As mentioned you have to add observers to show notifications. Add this NotificationCenter observers in your AppDelegate.

```swift
NotificationCenter.default.addObserver(self, selector: #selector(didRangeBeacons(notification:)),
                   name: NSNotification.Name(rawValue: BEACON_RANGE),
                   object: nil)
NotificationCenter.default.addObserver(self, selector: #selector(didExitRegion(notification:)),
                   name: NSNotification.Name(rawValue: BEACON_EXIT),
                   object: nil)
```

## 2. Show a notification 

To show a Notification to a user, the best place to do this is in the selector function of the BEACON_RANGE Observer. In this function you should put the first element of the posted content array. 

```swift
@objc func didRangeBeacons(notification: Notification) {
   var content : XMMContent? = nil
   if let beacons = notification.userInfo?[XAMOOM_CONTENTS_KEY] as? [XMMContent], let content = beacons.first {
      let notification = UILocalNotification()
      notification.alertTitle = content.title
      notification.alertBody = content.description
      notification.fireDate = Date()

      UIApplication.shared.scheduleLocalNotification(notification)
   }
}
```

## 3. Remove Notifications
To remove all old Notification, use the selector function of the BEACON_EXIT Observer.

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