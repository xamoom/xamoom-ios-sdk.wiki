As mentioned there are many ways to get a page from our backend. In this topic you will learn the different cases for loading pages and how to get pages for a given id, tag, user location or beacon. All following calls are defined in [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).
In the following parts of this topic, pages will be called contents like in our SDK.

## Additional Parameters

It does not matter what kind of case you are using, there are a few important parameters each call can be send to the backend. 

#### sort:
If you are loading a list of contents there is a sorting parameter where you can define if the contents should be ordered ascending or decending by their names. All available sorting options are listed in [XMMOptions](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L55).

#### reason:
This parameter describes why a content will be loaded and is primary used to get a better statistics on the xamoom dashboard. Possible use cases are, when a content will be load after clicking a notification or when a content will be show because user is near a iBeacon. For get knowledge about all reasons, check out [XMMReasons](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMReasons.h)

#### options:
This parameter should be set if you want to load a specific kind of contents. When setting options you **only** get contents for the given [XMMContentOption](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L15). 

#### filter:
When you are calling a function, for loading an array of contents you are also able to filter the result with setting the filter: parameter of the call. For this you are using the [XMMFilter](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMFilter.h#L21) class, where you can set up to five different filter options. These options are, a specific name, an array of tags, fromDate, toDate and a specific spotId.

## Load one specific content

There are three ways to load one specific content, and all of these calls have a XMMContent and an Error as result. Both are optional and can be null, so implement a null check to avoid NullPointerExceptions.

### Content with id

One of the most used cases is to load a content with a given id.

```swift
api.content(withID: "contentId", completion: { (content, error) in
   if let error = error {
      print("Error \(error)")
   } else if let content = content {
      print("Content: \(content)")
   }
})
```

### Content with location identifier

Another way to get a content is to call the contentWithLocationIdentifier function of XMMEnduserApi. You will call this function after scanning a QR code or a NFC Tag. How to get the location identifier in this two cases, is described [here](https://github.com/xamoom/xamoom.github.io/wiki/Core-Concepts#access-interfaces-markers-spots--how-to-find-the-right-content)

```swift
api.content(withLocationIdentifier: "location-identifier", completion: { (content, error) in
if let error = error {
      print("Error \(error)")
   } else if let content = content {
      print("Content: \(content)")
   }
})
```

### Content with Beacon

One SDK function is to load a content for a ranged beacon. All you need is your beacon MAJOR_ID and the MINOR_ID of the specific beacon. 

```swift
api.content(withBeaconMajor: 0, minor: 0, completion: { (content, error) in
if let error = error {
      print("Error \(error)")
   } else if let content = content {
      print("Content: \(content)")
   }
})
```

## Load a content array

The SDK also implements calls for loading a list of contents. The result of these calls includes an array of XMMContent, a bool flag "hasMore", a String "cursor" and an Error. All of these fields are also optional and can be null.

### Contents with tags

One of the most common ways to load contents is with tags. A popular use case is to load and show all contents on the start screen with the tag "start". 

```swift 
api.contents(withTags: ["tag"], pageSize: 100, cursor: nil, sort: .init(rawValue: 0), filter: nil, completion: { (contents, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let contents = contents {
      print("Number of contents: \(contents.count)")
   }
})
```

### Contents with name

You can also load contents for a given name, for instance your brand name. So if you have one or more content names contains "brand name" you are using this kind of call.

```swift
api.contents(withName: "brand name", pageSize: 100, cursor: nil, sort: .init(rawValue: 0), completion: { (contents, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let contents = contents {
      print("Number of contents: \(contents.count)")
   }
})
```

### Contents with location

If you need to get all contents within 40 meter radius around the user, you can call this function of XMMEnduserApi. You only have to set the user location and will get an array of XMMContent around the user.

```swift
api.contents(with: userLocation, pageSize: 100, cursor: nil, sort: .init(rawValue: 0), completion:{ (contents, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let contents = contents {
      print("Number of contents: \(contents.count)")
   }
})
```

### Contents within dates

Another way is to load contents in a given date range. For this you set the fromDate and toDate parameter and you will get all contents in this range. You have to set at least one of these dates to make the call work. The fromDate defines the minimum data and the to date the maximum date of the result set. Its also possible to set a specific spotId you want to filter for.

```swift
api.contents(from: Date(), to: Date(), relatedSpot: nil, pageSize: 100, cursor: nil, sort: .init(rawValue: 0), completion:{ (contents, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let contents = contents {
      print("Number of contents: \(contents.count)")
   }
})
```

## Next Step
* [Show Pages](https://github.com/xamoom/xamoom-ios-sdk/wiki/Show-pages)