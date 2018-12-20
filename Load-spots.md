As mentioned there are many ways to get a spot from our backend. In this topic you will learn the different cases for loading spots and how to get spots for a given id, tag, a location or a specific name. All following calls are defined in [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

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

## Next Step
* [Show Spot](https://github.com/xamoom/xamoom-ios-sdk/wiki/Show-spots)

## Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h)