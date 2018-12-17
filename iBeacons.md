On this page you will learn how to work with Beacons and how to combine these with xamoom.

## General Beacon informations

Before you start implementing Beacons in you app, check that you already have the required Beacon informations.
The Beacon UUID and your major Beacon ID. You can find your major Beacon ID in your system, just open Markers and select any of your listed markers. Now you can see many informations about the marker and also the major Beacon ID. The Beacon UUID is `de2b94ae-ed98-11e4-3432-78616d6f6f6d`.

## Setup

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

## Next Step
* [Show Push Notifications for Beacon](https://github.com/xamoom/xamoom-ios-sdk/wiki/Push-Notifications)