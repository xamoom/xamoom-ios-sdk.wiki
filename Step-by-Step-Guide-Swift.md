## Initialize cocoapods

Open a terminal, navigate to your project and type:

```pod init```

Open the Podfile and change the ios version to 9.0

```platform :ios, '9.0'```

Add XamoomSDK in your Podfile

```pod 'XamoomSDK', '~> 3.10.5''```

Install pod 

```pod install```

Open the new project.

## Set your API key

First import the XamoomSDK
```swift
import XamoomSDK
```

Initialize api
```swift
let api: XMMEnduserApi = XMMEnduserApi("your-api-key")
```

## Make your first call

```swift
//make your call
self.api.content(withID: "content-id", completion: { (content, error) in
      if let error = error {
        print("Error: \(error)")
      } else if let content = content {
        print("ContentWithID: \(content.title)")
      }
    })
```

## XMMContentBlocks

The fastest way to display content from the xamoom system is the XMMContentBlocks.

### Init

Import XMMContentBlocks.h

Setup the XMMContentBlocks 
```swift
//setup XMMContentBlocks
let contentBlocks = XMMContentBlocks(tableView: tableView,
                                     api: self.api)
contentBlocks.delegate = self
```

Implement the XMMContentBlocksDelegate extension
```swift
extension ViewController : XMMContentBlocksDelegate {
  func didClickContentBlock(_ contentID: String!) {
    // Push View Controller
  }
}
```

Call contentBlocks when view gets opened:

```swift
override func viewWillAppear(_ animated: Bool) {  
   contentBlocks.viewWillAppear()
}
```

Call contentBlocks when view gets closed:

```swift
override func viewWillDisappear(_ animated: Bool) {
   contentBlocks.viewWillDisappear()
}
```

### Display your results

```objective-c
[contentBlocks displayContent: content];
```

or show the content without the title, excerpt and content-image:
```swift
self.contentBlocks?.display(self.content, addHeader: false)
```

### Settings

You can change the [Style](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMStyle.html):

```swift
contentBlocks.style = self.style;
```

Normally we hide Windows and Playstore app links. Display them:
```swift
self.contentBlocks.showAllStoreLinks = true;
```

### Change the fontSize

Update the fontsize with `updateFontSizeTo:`.

```swift
self.contentBlocks.updateFontSize(to: .BigFontSize) //.BigFontSize, .BiggerFontSize, .NormalFontSize
```

### Saving images

Images displayed by the XMMContentBlocks can be saved to the users camera roll.
To enable this feature add the `NSPhotoLibraryAddUsageDescription` to your `info.plist`.