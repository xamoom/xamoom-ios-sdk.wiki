#### Xamoom Push
Xamoom uses two different kind of Push Services. The first way is the standard way, with the NotificationCenter.
 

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