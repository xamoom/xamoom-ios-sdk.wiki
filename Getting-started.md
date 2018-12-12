At this page you will learn how to use the iOS xamoom SDK. First of all you have to set up CocoaPods. An instruction how to do this can you find [here](https://cocoapods.org/).

If you've successfully set up CocoaPods, then you're ready to use the xamoom iOS SDK, but before you begin, please check a few documentations.

* xamoom iOS SDK [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/wiki/XMMEnduserApi-Documentation)
* xamoom Sample App “[pingeborg App”](https://github.com/xamoom/xamoom-pingeborg-ios)

# Installation

```swift
pod 'XamoomSDK', '~> 3.10.5'
```

After successfully installing the xamoom SDK, you are now ready to use xamoom in your app.

# Usage

To place a call against the backend, you use the XMMEnduserApi class. In this class, all API calls which run against the backend are defined, no matter if you want to load contents, spots or markers.
To load data from your system you need to create an XMMEnduserApi object with your system's API KEY. 

First, import our SDK in the class where you want to use it.

```swift
import XamoomSDK
```

After that, create a XMMEnduserApi object.

```swift
let api = XMMEnduserApi(apiKey: "API-KEY")
```

## Load contents with tag

```swift
let pageSize = 10 as Int32
let api = XMMEnduserApi(apiKey: "API-KEY")
api.contents(withTags: ["Example-Usage"], pageSize: pageSize, cursor: nil, sort: XMMContentSortOptions.title, completion: { (result, cursor, hasMore, error) in
   if let contents = result as? [XMMContent] {
      print("Contents: \(contents)") 
   }      
})
 ```

Here we are loading ten contents with the given tag name "Example-Usage". The result of this call will be an array of XMMContent objects, ordered ascending by their titles/names.

**Note:** You can also load contents by id, but **never** use a hard coded contentId, because this id could be changed and so you are not able to load the specific content anymore. **Always** load a list of contents by tag and then load the contents per loaded id.

# Next steps
* Display a content

# Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/wiki/XMMEnduserApi-Documentation)
* [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-XMMContentBlocks)