### Installation

Add to your Podfile:

```ruby
pod 'XamoomSDK/Push'
````

If you are using the ```use_frameworks!``` option in Cocoapods then instead use:
```ruby
pod 'XamoomSDK/PushWorkaround'
```
And copy the XMMPushManager files ([XMMPushManager.h](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMPushManager.h),[XMMPushManager.m](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMPushManager.m)) directly into your app. (Static library [CocoaPods Issue](https://github.com/CocoaPods/CocoaPods/issues/2926))

#### Setup Push

1. Follow this [tutorial](https://medium.com/@ankushaggarwal/generate-apns-certificate-for-ios-push-notifications-85e4a917d522) for creating the APNs certificate and keys
2. Send us the freshly created \*.cert and the \*.p12 file and password if you set one

#### Setup notifications

1. In your `info.plist` add our provided APPID.

  * Key: `Pushwoosh_APPID`
  * Value (String): `key we provide for you`

2. Add a new property to your `AppDelegate.m`

  ```objective-c
  @property (strong, nonatomic) XMMPushManager *pushManager;
  ```

3. Add to your Target the Capability `Background Modes - Remote Notifications`

4. Initialize the pushManager & set the delegate

  ```objective-c
  self.pushManager = [[XMMPushManager alloc] init];
  self.pushManager.delegate = self;  
  ```

5. Add the required notification method calls

  ```objective-c
  - (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
    [self.pushManager handlePushRegistration:deviceToken];
  }

  - (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error {
    [self.pushManager handlePushRegistrationFailure:error];
  }

  - (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo
  fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    [self.pushManager handlePushReceived:userInfo];
    completionHandler(UIBackgroundFetchResultNoData);
  }
  ```

  6. Implement the delegate `XMMPushNotificationDelegate` method, if you want to open a specific ViewController when the user clicks the notification
  (Default is just opening the app)

  ```objective-c
  // will get called when the user clicks on the notification
  - (void)didClickPushNotification:(NSString *)contentId {
    NSLog(@"Did click notification: %@", contentId);

    // open here your preferred ViewController etc
  }
  ```