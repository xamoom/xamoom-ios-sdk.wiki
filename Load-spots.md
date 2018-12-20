As mentioned there are many ways to get a spot from our backend. In this topic you will learn the different cases for loading spots and how to get spots for a given id, tag, a location or a specific name. All following calls are defined in [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

## Additional Parameters

It does not matter what kind of case you are using, there are a few important parameters each call can be send to the backend. 

#### sort:
If you are loading a list of spots there is a sorting parameter where you can define if the spots should be ordered ascending or decending by their names. All available sorting options are listed in [XMMOptions](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L89).

#### radius:
Only spots within the given radius around a location will be in the result array. The radius parameter must be set in meters. 

#### options:
This parameter should be set if you want to load a specific kind of spots. When setting options you **only** get spots for the given [XMMSpotOption](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L33). 

## Spot with id

There are is only one way to load one specific spot from our backend. The result of this call is an optional [XMMSpot](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMSpot.h) and can be null, so implement a null check to avoid NullPointerExceptions.
To load one spot you just need the related spotId.

```swift
api.spot(withID: "spotId", completion: { (spot, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let spot = spot {
      print("Spot: \(spot)")
   }
})
```

## Load a spot array

The SDK also implements calls for loading a list of spots. The result of these calls includes an array of XMMSpot, a bool flag "hasMore", a String "cursor" and an Error. All of these fields are also optional and can be null.

### Spots with tags
One of the most common ways to load a spot array is with tags. A popular use case is to load and show all spots for a specific topic, like landmarks.

```swift
api.spots(withTags:["landmark"], options: [], sort: .init(rawValue: 0), completion: { (spots, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let spots = spots {
      print("Spot count: \(spots.count)")
   }
})
```

### Spots with location
Another way to load spots is around a user. For this you need the user location as CLLocation and set a specific radius.

```swift
api.spots(with: userLocation, radius: 100, options: [] , sort: .init(rawValue: 0), completion: { (spots, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let spots = spots {
      print("Spot count: \(spots.count)")
   }
})
```

### Spots with name
You can also load spots for a given name, for instance a city name. So if you have one or more spot names containing this name, you are using this kind of call.

```swift
api.spots(withName: "Klagenfurt", pageSize: 100, cursor: nil, options: [], sort: .init(rawValue: 0), completion: { (spots, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let spots = spots {
      print("Spot count: \(spots.count)")
   }
})
```

## Next Step
* [Show Spot](https://github.com/xamoom/xamoom-ios-sdk/wiki/Show-spots)

## Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h)
* [XMMSpot](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMSpot.h)
* [XMMSpotOption](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L33)
* [XMMOptions](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L89)