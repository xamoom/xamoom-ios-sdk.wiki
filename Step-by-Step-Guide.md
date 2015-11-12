## Create a new project in Xcode

## Initialize cocoapods

Open a terminal, navigate to your project and type:

```pod init```

Open the Podfile and change the ios version to 8.0

```platform :ios, '8.0'```

Add xamoom-ios-sdk in your Podfile

```pod 'xamoom-ios-sdk', '~> 1.4.0'```

Install pod 

```pod install```

Open the new project.

## Set your API key

First import the xamoom-ios-sdk
```objective-c
#import <xamoom-ios-sdk/XMMEnduserApi.h>
```

Then set your API Key
```objective-c
[[XMMEnduserApi sharedInstance] setApiKey:kApiKey];
```

## Make your first call

```objective-c
[[XMMEnduserApi sharedInstance] contentWithContentId:kContentId includeStyle:NO includeMenu:NO withLanguage:@"" full:NO completion:^(XMMResponseGetById *result) {
    NSLog(@"Success: %@", result);
  } error:^(XMMError *error) {
    NSLog(@"Error: %@", error.message);
  }];
```

## XMMContentBlocks

The fastest way to display content from the xamoom system is the XMMContentBlocks.

### Init

Import XMMContentBlocks.h

```objective-c
#import <xamoom-ios-sdk/XMMContentBlocks.h>
```

Setup the XMMContentBlocks 
```objective-c
//setup XMMContentBlocks
self.contentBlocks = [[XMMContentBlocks alloc] initWithTableView:self.tableView
                                                          language:[XMMEnduserApi sharedInstance].systemLanguage];

self.contentBlocks.delegate = self;
self.tableView.delegate = self.contentBlocks;
self.tableView.dataSource = self.contentBlocks;
```

Adopt the XMMContentBlocksDelegate

```objective-c
@interface ViewController : UIViewController <UITableViewDelegate, UITableViewDataSource, XMMContentBlocksDelegate>
```

Implement the XMMContentBlocksDelegate method
```objective-c
- (void)didClickContentBlock:(NSString *)contentId {
  //open new ViewController with contentId
}
```

Call notification when view gets closed:

```objective-c
- (void)viewWillDisappear:(BOOL)animated {
  [[NSNotificationCenter defaultCenter] postNotificationName:@"pauseAllSounds" object:self];
}
```

### Display your results

```objective-c
self.contentBlocks.content = result.content;
```

### Settings

You can change the linkColor of XMMContentBlocks:

```objective-c
self.contentBlocks.linkColor = [UIColor greenColor];
```

Normally we hide Windows und Playstore app links. Display them:
```objective-c
self.contentBlocks.showAllStoreLinks = true;
```

### Change the fontSize

Update the fontsize with `updateFontSizeTo:`.

```objective-c
[self.contentBlocks updateFontSizeTo:BigFontSize];
```