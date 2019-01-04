In this guide you will learn about all the different ways of loading spots like getting a spot with a given id, by tags, by location or name. All following calls are defined in [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

It does not matter what call you are using, there are a few important parameters which you can use in all of them.

## Sort
You can define the ordering, ascending or decending. You can also specify the attribute that should be used to sort the list. All available sorting options are listed in [XMMOptions](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L89).

## Radius
This will limit the result to spots within the given radius (meters) around a location. This only works if you also specify the center location in the query.

## Options
This is currently only used to specify if the call should write statistics or not. See -> [XMMSpotOption](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L33). 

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