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

Setup the tableView 
```objective-c
//setup tableView
self.tableView.delegate = self;
self.tableView.dataSource = self;
[self.tableView setSeparatorStyle:UITableViewCellSeparatorStyleNone];
self.tableView.rowHeight = UITableViewAutomaticDimension;
self.tableView.estimatedRowHeight = 150.0;
```

Initialize XMMContentBlocks with language and screenSize.

Set the delegate and a linkColor.
```objective-c
self.contentBlocks = [[XMMContentBlocks alloc] initWithLanguage:[XMMEnduserApi sharedInstance].systemLanguage withWidth:self.view.frame.size.width];
self.contentBlocks.delegate = self;
self.contentBlocks.linkColor = [UIColor redColor];
```

Adopt the XMMContentBlocksDelegate

```objective-c
@interface ViewController : UIViewController <UITableViewDelegate, UITableViewDataSource, XMMContentBlocksDelegate>
```

Implement the XMMContentBlocksDelegate method
```objective-c
- (void)reloadTableViewForContentBlocks {
  [self.tableView reloadData];
}
```

Update your TableView methods 

```objective-c
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
  return self.contentBlocks.itemsToDisplay[indexPath.row];
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
  return self.contentBlocks.itemsToDisplay.count;
}
```

Handle ContentContentBlock Clicks

```objective-c
- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath {
  [tableView deselectRowAtIndexPath:indexPath animated:NO];
  if ([(self.contentBlocks.itemsToDisplay)[indexPath.row] isKindOfClass:[XMMContentBlockType6 class]]) {
    XMMContentBlockType6 *cell = (self.contentBlocks.itemsToDisplay)[indexPath.row];
    
    NSLog(@"ContentId: %@", cell.contentId);
    //open new view with contentId
  }
}
```

Call notification when view gets closed:

```objective-c
- (void)viewWillDisappear:(BOOL)animated {
  [[NSNotificationCenter defaultCenter] postNotificationName:@"pauseAllSounds" object:self];
}
```

### Display your results

Depending on you result, call either

```objective-c
-(void)displayContentBlocksWithIdResult:(XMMResponseGetById *)idResult;
```
or 
```objective-c
- (void)displayContentBlocksWithLocationIdentifierResult:(XMMResponseGetByLocationIdentifier *)locationIdentifierResult;
```

### Landscape mode for Videoplayer

When your app is portrait only, but you want to watch videos in landscape mode, than copy this code in your AppDelegate.m. 

```objective-c
- (NSUInteger) application:(UIApplication *)application supportedInterfaceOrientationsForWindow:(UIWindow *)window {
  if ([[window.rootViewController presentedViewController]
       isKindOfClass:[MPMoviePlayerViewController class]] || [[window.rootViewController presentedViewController] isKindOfClass:NSClassFromString(@"MPInlineVideoFullscreenViewController")] || [[window.rootViewController presentedViewController] isKindOfClass:NSClassFromString(@"AVFullScreenViewController")]) {
    
    return UIInterfaceOrientationMaskAllButUpsideDown;
  }else {
    
    if ([[window.rootViewController presentedViewController]
         isKindOfClass:[UINavigationController class]]) {
      
      // look for it inside UINavigationController
      UINavigationController *nc = (UINavigationController *)[window.rootViewController presentedViewController];
      
      // is at the top?
      if ([nc.topViewController isKindOfClass:[MPMoviePlayerViewController class]]) {
        return UIInterfaceOrientationMaskAllButUpsideDown;
        
        // or it's presented from the top?
      } else if ([[nc.topViewController presentedViewController]
                  isKindOfClass:[MPMoviePlayerViewController class]]) {
        return UIInterfaceOrientationMaskAllButUpsideDown;
      }
    }
  }
  
  return UIInterfaceOrientationMaskPortrait;
}
```