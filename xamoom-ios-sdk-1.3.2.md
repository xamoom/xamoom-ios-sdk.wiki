# xamoom-ios-sdk 1.3.1 ([branch](https://github.com/xamoom/xamoom-ios-sdk/tree/1.3.2))

Released: 2015-09-03

Install via CocoaPods: 
```
pod 'xamoom-ios-sdk', '~> 1.3.2'
```

## Changes

- Updated unittests
- Replaced youtubeUrl with videoUrl
- Added support for videos from url
- Added imageScaling
- Added automatic hiding of Store linkBlocks
- ContentBlock titles now have bigger font sizes
- Smaller linkBlock icons

## Changes in detail

### Replaced youtubeUrl with videoUrl

**XMMContentBlockType2**

Property youtubeUrl is replaced with videoUrl.
videoUrl can be a youtubeUrl or another video url.

### Added imageScaling

**XMMContentBlockType3**

New property 'scaleX'. Value between 0 and 100. Determining the width in percent.
If 50, the width should be 50% of the actual width.

### Added automatic hiding of store linkBlocks

LinkBlocks with links to Google Play Store and Windows Store are automatically hidden. So only AppStore links will be displayed.

Deactivate this behaviour:
```objective-c 
self.contentBlocks.showAllStoreLinks = YES;
```

### Renaming classes

Renamed a lot of classes. They all lost the "Response" in their name (eg. XMMResponseContent -> XMMContent).
Also renamed the different ContentBlocks.

## Contributors

* [@xamoom-raphael](https://github.com/xamoom-raphael)