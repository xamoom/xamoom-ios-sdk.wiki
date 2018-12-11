#### Push Notification
Xamoom uses two different kind of Push Services. 
* The first way is the standard way, with the NotificationCenter. This kind of Notification handling is used for showing iBeacon Notifications when didEnterRegion is called. Check our [iBeacon guide](https://github.com/xamoom/xamoom-ios-sdk/wiki/iBeacons) for more informations. 
* The second way is recommended if you want to implement GeoPush. For this implementation multiple steps are required.

#### Geo Push - Device registration
1. Check out the [Firebase Cloud Messaging implementation guide](https://firebase.google.com/docs/cloud-messaging/ios/client).
2. Register your app for Push Notifications at [Apples developer console](https://developer.apple.com).
3. In AppDelegate's didRegisterForRemoteNotificationsWithDeviceToken function, save the FCM token in XMMSimpleStorage.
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
4. Finally implement a location helper class. This class should handle the didUpdateLocations function of CLLocationManagerDelegate. In this function you must store the location to XMMSimpleStorage. Like this:
```swift
func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    if let location = locations.first {
      let storage = XMMSimpleStorage()
      let dic = ["lat" : location.coordinate.latitude,
                 "lon" : location.coordinate.longitude]
      storage.saveLocation(dic)
      
      XMMEnduserApi("your-api-key").pushDevice()
    }
  }
```
**Note:** Every Time the FCM token is refreshing or the user changes the location (for your given distance), you should call XMMEnduserApi("your-api-key").pushDevice(). This function pushes the user location and the current FCM token and registers the device for receiving Geo Push Notifications from the CMS-System.