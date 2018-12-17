Since version 3.0.0 of the SDK you can also save the data offline. We use CoreData to save the entities in the XamoomSDK-Bundle.

There are two different ways to save entities offline. There is the manual approach, where you save the entities manually and have to remember in your project what you saved, so you can delete it again. The other approach is to use a storage module, that will manage the data.

## Manual approach

### Save offline

```objective-c
// download content
[self.api contentWithID:@"7cf2c58e6d374ce3888c32eb80be53b5"
               completion:^(XMMContent *content, NSError *error) {
                 
                 // save content offline
                 id object = [self saveOffline:content];
  }];
```

We automatically download files from `XMMContent`, `XMMContentBlock` and `XMMSpot`.
You can save these entities with an callback:

```objective-c
[content saveOffline:^(NSString *url, NSData *data, NSError *error) {
    if (error) {
      return;
    } 
  
    NSLog(@"Downloaded file: %@", url);
  }];
```

### Get offline data

We expanded the `XMMEnduserApi` to serve offline files when you enable the offline mode.

```objective-c
[self.api contentWithID:@"7cf2c58e6d374ce3888c32eb80be53b5" completion:^(XMMContent *content, NSError *error) {
    if (error) {
      return;
    } 
    
    NSLog("Loaded from offline storage: %@", content);
  }];
```

### Delete offline data

Delete entities by calling `deleteOfflineCopy`.

```objective-c
    [content deleteOfflineCopy];
```

## Module approach

Currently there is currently only one module provided by us: `XMMOfflineStorageTagModule`.

```objective-c
#import <XamoomSDK/XMMOfflineStorageTagModule.h>

XMMOfflineStorageTagModule *module = [[XMMOfflineStorageTagModule alloc] initWithApi:self.api];

// download all spots with connected contents by tags
[module downloadAndSaveWithTags:@[@"spot1"] downloadCompletion:^(NSString * _Null_unspecified url, NSData * _Null_unspecified data, NSError * _Null_unspecified error) {
    NSLog(@"Downloaded file: %@", url);
  } completion:^(NSArray * _Null_unspecified spots, NSError * _Null_unspecified error) {
    NSLog(@"Completly downloaded %lu spots", (unsigned long)spots.count);
  }];

// remove spots with connected contents by tags
[module deleteSavedDataWithTags:@[@"spot1"]];
```

# `XMMFileManager`

If you want to use offline saved files outside of `XMMContentBlocks` you can do that by using the `XMMFileManager`.

```objective-c
  // get data
  NSData *data = [fileManager savedDataFromUrl:url error:&error];

  // get image
  UIImage *image = [fileManager savedImageFromUrl:url error:&error];

  // get url to the saved file
  NSString *localUrl = [fileManager urlForSavedData:url];
```

# `XMMOfflineDownloadManager`

In the `XMMOfflineDownloadManager` you can find the `currentDownloads` to check how many files are to download.

```objective-c
NSLog(@"Not finished downloades: %lu",
    (unsigned long)[XMMOfflineDownloadManager sharedInstance].currentDownloads.count);
```