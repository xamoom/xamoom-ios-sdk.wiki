In this topic you will learn how to download spots and how to show loaded spots on a [MKMapView](https://developer.apple.com/documentation/mapkit/mkmapview). If your app uses the current user location do not forget to add NSLocationAlwaysAndWhenInUseUsageDescription and NSLocationWhenInUseUsageDescription to your Info.plist file. Without these informations you are not allowed to use any location based function. Read in Apples [Requesting Always Authorization](https://developer.apple.com/documentation/corelocation/choosing_the_authorization_level_for_location_services/requesting_always_authorization) guidelines.

## Load XMMSpots

First of all you need to know how to download a spot. This works with the [spotsWithTags:pageSize:cursor:options:sort:completion:](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h#L540) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).  

```swift
api.spots(withTags:["tag"], pageSize: 100, cursor: cursor, options: .includeContent, sort: .init(rawValue: 0), completion: { (spots, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let spots = spots {
      print("Spot count: \(spots.count)")
   }
})
```

Here we are loading all spots for the tag "tag". With the [options parameter](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L33) we include contentID to the spot and the [sort parameter](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L89) is "none". 

## next Step
* [Show Spot](https://github.com/xamoom/xamoom-ios-sdk/wiki/Show-spots)

## Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h)