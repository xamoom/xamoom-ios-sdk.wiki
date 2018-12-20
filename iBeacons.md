When you start working with iBeacons, first you have to check if all required Beacon informations are available. These informations are the Beacon major ID and your the Beacon UUID. Both can be found in your CMS, just open Markers and select any of your listed markers. Now you can see your app related Beacon UUID and major ID.

For Monitoring & Ranging iBeacons you need [CLLocationManager](https://developer.apple.com/documentation/corelocation/cllocationmanager), [CLLocation](https://developer.apple.com/documentation/corelocation/cllocation) and [CLBeaconRegion](https://developer.apple.com/documentation/corelocation/clbeaconregion). Also check [Apple Programming Guide for Location & Maps](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/RegionMonitoring/RegionMonitoring.html#//apple_ref/doc/uid/TP40009497-CH9-SW1).

## Setup

For working with iBeacons the current user location and a CLBeaconRegion setup is needed. 

### CLBeaconRegion

For getting notified when a user enter or exit a beacon region, you have to setup a CLBeaconRegion and set some parameters.

```swift 
let beaconRegion = CLBeaconRegion()
beaconRegion = CLBeaconRegion(proximityUUID: "BEACON_UUID",
                                  major: CLBeaconMajorValue(MAJOR_BEACON),
                                  identifier: "YOUR_BEACON_IDENTIFIER")
beaconRegion.notifyOnEntry = true     // If true the delegate will be notified via locationManager:didEnterRegion: when the user enters the region.
beaconRegion.notifyOnExit = true      // If true the delegate will be notified via locationManager:didEnterRegion: when the user enters the region.
```

### User Location

Do not forget to add NSLocationAlwaysAndWhenInUseUsageDescription and NSLocationWhenInUseUsageDescription to your Info.plist file. Without these informations you are not allowed to use any location based function. Read in Apples [Requesting Always Authorization](https://developer.apple.com/documentation/corelocation/choosing_the_authorization_level_for_location_services/requesting_always_authorization) guidelines.
To get the current user location, first you have to define CLLocationManager with your own settings.

```swift
let locationManager = CLLocationManager()
locationManager.delegate = self
    
locationManager.distanceFilter = yourDistance
locationManager.desiredAccuracy = kCLLocationAccuracyHundredMeters    
locationManager.requestAlwaysAuthorization()
```

To get the locationManager work properly, you have to set the region for which the CLLocationManager should monitor and range beacons.

```swift
locationManager.startMonitoring(for: beaconRegion)
locationManager.startRangingBeacons(in: beaconRegion)
```

## CLLocationManagerDelegate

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

## Next Step
* [Show Beacon Notifications](https://github.com/xamoom/xamoom-ios-sdk/wiki/Show-Beacon-Notification) 