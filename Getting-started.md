At this page you will learn how to setup the xamoom SDK and how to make your first call, but before you start, please read the topic [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).

## Installation

```swift
pod 'XamoomSDK', '~> 3.10.5'
```

## Usage

To get data from our backend you need to use the XMMEnduserApi class. All calls for loading contents, markers or spots are defined in this class and it is very simply to get your first data from the backend.
You only have to create an instance of the XMMEnduserApi class with your API_KEY. So that's the way how the implementation works:

First, import our SDK in the class where you want to use it.

```swift
import XamoomSDK
```

After that, create the XMMEnduserApi instance with your API-KEY.

```swift
let api = XMMEnduserApi(apiKey: "API-KEY")
```

## Load contents with tag

```swift
let pageSize = 10 as Int32
let api = XMMEnduserApi(apiKey: "API-KEY")
api.contents(withTags: ["your-tag"], pageSize: pageSize, cursor: nil, sort: XMMContentSortOptions.title, completion: { (result, cursor, hasMore, error) in
   if let contents = result as? [XMMContent] {
      print("Contents: \(contents)") 
   }      
})
 ```

With this [call](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h#L332) we are loading ten contents with the given tag name "your-tag". The result of this call will be a [XMMContent](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContent.h) array, ordered ascending by their names.

## Never hardcode ids!

**This is very important!** Never ever hardcode any Id in your application. Not even the one of your system. Always use your API key to get your system, without id and from there on use the relationships to get objects like Style or Settings. Also never hardcode Content Ids, always query for them by tags or use location identifiers to get content that is connected to a place or object. This will make your life a lot easier and makes your solution a lot more flexible.

## Next steps
* [Working with XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-XMMContentBlocks)