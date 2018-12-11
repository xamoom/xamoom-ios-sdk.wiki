## Initialize cocoapods

Open a terminal, navigate to your project and type:

```pod init```

Open the Podfile and change the ios version to 9.0

```platform :ios, '9.0'```

Add XamoomSDK in your Podfile

```pod 'XamoomSDK', '~> 3.10.6''```

Install pod 

```pod install```

Open the new project.

## Set your API key

First import the XamoomSDK
```objective-c
#import <XamoomSDK/XamoomSDK.h>
```

Initialize api
```objective-c
XMMEnduserApi *api = [[XMMEnduserApi alloc] initWithApiKey:@"your-api-key"];
```

## Make your first call

```objective-c
//make your call
[self.api contentWithID:contentID completion:^(XMMContent *content, NSError *error) {
    if (error) {
      NSLog(@"Error: %@", error);
      return;
    }

    NSLog(@"ContentWithID: %@", content.title);
  }];
```

## XMMContentBlocks

The fastest way to display content from the xamoom system is the XMMContentBlocks.

### Init

Import XMMContentBlocks.h

Setup the XMMContentBlocks 
```objective-c
//setup XMMContentBlocks
XMMContentBlocks *contentBlocks = [[XMMContentBlocks alloc] initWithTableView:self.tableView api:self.api];
self.contentBlocks.delegate = self;
```

Adopt the XMMContentBlocksDelegate

```objective-c
@interface ViewController : UIViewController <XMMContentBlocksDelegate>
```

Implement the XMMContentBlocksDelegate method
```objective-c
- (void)didClickContentBlock:(NSString *)contentID {
  //open new ViewController with contentId
}
```

Call contentBlocks when view gets opened:

```objective-c
- (void)viewWillDisappear:(BOOL)animated {
  [contentBlocks viewWillAppear];
}
```

Call contentBlocks when view gets closed:

```objective-c
- (void)viewWillDisappear:(BOOL)animated {
  [contentBlocks viewWillDisappear];
}
```

### Display your results

```objective-c
[contentBlocks displayContent: content];
```

or show the content without the title, excerpt and content-image:
```objective-c
[contentBlocks displayContent:content addHeader:NO];
```

### Settings

You can change the [Style](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMStyle.html):

```objective-c
contentBlocks.style = self.style;
```

Normally we hide Windows and Playstore app links. Display them:
```objective-c
self.contentBlocks.showAllStoreLinks = true;
```

### Change the fontSize

Update the fontsize with `updateFontSizeTo:`.

```objective-c
[contentBlocks updateFontSizeTo:BigFontSize];
```

### Saving images

Images displayed by the XMMContentBlocks can be saved to the users camera roll.
To enable this feature add the `NSPhotoLibraryAddUsageDescription` to your `info.plist`.