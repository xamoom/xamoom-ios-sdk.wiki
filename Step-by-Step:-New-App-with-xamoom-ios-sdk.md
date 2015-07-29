## Create a new project in Xcode

## Initialize cocoapods

Open a terminal, navigate to your project and type:

```pod init```

Open the Podfile and change the ios version to 8.0

```platform :ios, '8.0'```

Add xamoom-ios-sdk in your Podfile

```pod 'xamoom-ios-sdk', '~> 1.2.1'```

Install pod 

```pod install```

Open the new project.

## Set you API key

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