On this page you will learn how to work with Beacons and how to combine these with xamoom.

## General Beacon informations

Before you start implementing Beacons in you app, check that you already have the required Beacon informations.
The Beacon UUID and your major Beacon ID. You can find your major Beacon ID in your system, just open Markers and select any of your listed markers. Now you can see many informations about the marker and also the major Beacon ID. The Beacon UUID is `de2b94ae-ed98-11e4-3432-78616d6f6f6d`.
For Monitoring & Ranging iBeacons you need [CLLocationManager](https://developer.apple.com/documentation/corelocation/cllocationmanager), [CLLocation](https://developer.apple.com/documentation/corelocation/cllocation) and [CLBeaconRegion](https://developer.apple.com/documentation/corelocation/clbeaconregion). Also check [Apple Programming Guide for Location & Maps](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/RegionMonitoring/RegionMonitoring.html#//apple_ref/doc/uid/TP40009497-CH9-SW1).

## Setup

First, you have to define CLLocationManager with your own settings.

```swift
let locationManager = CLLocationManager()
locationManager.delegate = self
    
locationManager.distanceFilter = 600.0
locationManager.desiredAccuracy = kCLLocationAccuracyHundredMeters    
locationManager.requestAlwaysAuthorization()
```

After that define the CLBeaconRegion.

```swift 
let beaconRegion = CLBeaconRegion()
beaconRegion = CLBeaconRegion(proximityUUID: "BEACON_UUID",
                                  major: CLBeaconMajorValue(MAJOR_BEACON),
                                  identifier: "YOUR_BEACON_IDENTIFIER")
beaconRegion.notifyOnEntry = true     // If true the delegate will be notified via locationManager:didEnterRegion: when the user enters the region.
beaconRegion.notifyOnExit = true      // If true the delegate will be notified via locationManager:didEnterRegion: when the user enters the region.
```

To get the locationManager work properly, call following functions.

```swift
locationManager.startMonitoring(for: beaconRegion)
locationManager.startRangingBeacons(in: beaconRegion)
```

So the locationManager knows which region is the specific one to calculate ranges.

### Implement CLLocationManagerDelegate functions

To handle Beacons when user changes the location or is moving, implement CLLocationManagerDelegate functions.

```swift
func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
   // Called when CLLocationManager updates user location.
}
  
func locationManager(_ manager: CLLocationManager, didEnterRegion region: CLRegion) {
   print("didEnterRegion")
   // Called when when the user enters a monitored region
   locationManager.startRangingBeacons(in: beaconRegion!)
}
  
func locationManager(_ manager: CLLocationManager, didExitRegion region: CLRegion) {
   print("didExitRegion")
   // Called when the user exits a monitored region.
   locationManager.stopRangingBeacons(in: beaconRegion!)
}
  
func locationManager(_ manager: CLLocationManager, didRangeBeacons beacons: [CLBeacon], in region: CLBeaconRegion) {
   if firstTimeStart {   // If app starts for the first time, check if beacons were found.
      firstTimeStart = false
     
      if beacons.count == 0 {
         if let beaconRegion = beaconRegion {
            // If no beacons were found and beaconRegion is not null stop ranging for beacons
            locationManager.stopRangingBeacons(in: beaconRegion)
         }
      }
   }
}
```

For a more detailed implementation guide, check the [LocationHelper](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Helper/LocationHelper.swift) of our [Demo App](https://github.com/xamoom/xamoom-demo). 

## Get content from iBeacons

If you want to get a content from your ranged beacon call the [contentsWithBeaconMajor:minor:completion:](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h#L234) function of XMMEnduserApi class.

```swift
api.content(withBeaconMajor: MAJOR_BEACON, minor: loadedBeacon.minor, completion: {(content, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let content = content {
      print("Content: \(content)")
   }
})
```

## Beacon Notification
To show a notification if a user enters a beacon region you need to implement the Beacon logic as described above. 

#### 1. Notification names

Add an struct for Notification names for using the same names in the whole app. 

```swift 
struct LocationNotificationName {
  static let beaconRange = NSNotification.Name.init("BeaconRangeNotification")
  static let beaconExit = NSNotification.Name.init("BeaconExitNotification")
}
```

#### 2. NotificationCenter observer

Add a NotificationCenter observer for beaconRange and exitBeacon in your AppDelegate.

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

#### 3. Observer selectors

Add two #selector functions in AppDelegate. One will be called when 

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
In **didRangeBeacons(notification:)** function you will get a beacon array from notifications userInfo for your given key. If the array is not empty, the content for the first item will be loaded.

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
In **didExitBeaconRegion(notification:)** the current notifications will be removed from the UIApplication.

#### 4. Post a notification 

To post a notification when user exits a region you have to add the following lines in the didExitRegion of your beacon logic.

```swift
func locationManager(_ manager: CLLocationManager, didExitRegion region: CLRegion) {
   let name = LocationNotificationName.beaconExit
   let regionKey = "region"
   let center = NotificationCenter.default
   let userInfo = [regionKey: region]
   center.post(name: name, object: nil, userInfo: userInfo)
}
```

To post a notification when ranging a beacon just add the following code lines.

```swift
func locationManager(_ manager: CLLocationManager, didRangeBeacons beacons: [CLBeacon], in region: CLBeaconRegion) {
   let center = NotificationCenter.default
   center.post(name: LocationNotificationName.beaconRange, object: nil, userInfo: [LocationHelper.beaconsKey: beacons])
}
```