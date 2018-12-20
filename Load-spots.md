As mentioned there are many ways to get a spot from our backend. In this topic you will learn the different cases for loading spots and how to get spots for a given id, tag, a location or a specific name. All following calls are defined in [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

## Additional Parameters

It does not matter what kind of case you are using, there are a few important parameters each call can be send to the backend. 

#### sort:
If you are loading a list of spots there is a sorting parameter where you can define if the spots should be ordered ascending or decending by their names. All available sorting options are listed in [XMMOptions](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L89).

#### radius:
Only spots within the given radius around a location will be in the result array. The radius parameter must be set in meters. 

#### options:
This parameter should be set if you want to load a specific kind of spots. When setting options you **only** get spots for the given [XMMSpotOption](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L33). 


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