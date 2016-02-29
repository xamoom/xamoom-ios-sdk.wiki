# iBeacons with xamoom

Beacon UUID: `de2b94ae-ed98-11e4-3432-78616d6f6f6d`

To use iBeacons with xamoom you must have: our beacon UUID & your system only major id.

Monitoring & Ranging iBeacons like in the [Apple Programming Guide for Location & Maps](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/LocationAwarenessPG/RegionMonitoring/RegionMonitoring.html#//apple_ref/doc/uid/TP40009497-CH9-SW1).

## Setup

1.) Create a `CLBeaconRegion` and a `CLLocationManager`.

```objective-c
//create UUID with xamooms Beacon UUID
NSUUID *uuid = [[NSUUID alloc] initWithUUIDString:@"de2b94ae-ed98-11e4-3432-78616d6f6f6d"];

//create beacon region your major
self.beaconRegion = [[CLBeaconRegion alloc]
                       initWithProximityUUID:uuid
                       major:kMajor
                       identifier:@"my xamoom system beacons"];
  
//init locationmanager
self.locationManager = [[CLLocationManager alloc] init];
self.locationManager.delegate = self;
  
//request location permission
if ([self.locationManager respondsToSelector:@selector(requestAlwaysAuthorization)]) {
  [self.locationManager requestAlwaysAuthorization];
}
  
//start monitoring beacons
[self.locationManager startMonitoringForRegion:self.beaconRegion];
```

2.) Adopt the `CLLocationManagerDelegate`.

3.) Implement the `CLLocationManagerDelegate`-Methods.

```objective-c
#pragma mark - CLLocagionManagerDelegate

- (void)locationManager:(CLLocationManager *)manager didEnterRegion:(CLRegion *)region {
  NSLog(@"didEnterRegion");
}

- (void)locationManager:(CLLocationManager *)manager didExitRegion:(CLRegion *)region {
  NSLog(@"didExitRegion");
}

- (void)locationManager:(CLLocationManager *)manager didRangeBeacons:(NSArray<CLBeacon *> *)beacons inRegion:(CLBeaconRegion *)region {
  if (beacons.count > 0) {
    NSLog(@"Beacons found");
  }
}
```

## Get content from iBeacons

Use [contentWithBeaconMajor:minor:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/contentWithBeaconMajor:minor:completion:)