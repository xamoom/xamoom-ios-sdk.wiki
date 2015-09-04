# Installation

## Manual Installation
Download the xamoom-ios-sdk and add it to your project. Don't forget to install the [dependencies](https://github.com/xamoom/xamoom-ios-sdk/wiki/Installing#dependencies).

## Installation with [CocoaPods](https://cocoapods.org/)

Add in your podfile

    pod 'xamoom-ios-sdk', '~> 1.3.2'

Install pods via terminal

    pod install

# Usage

## Setup XMMEnduserApi

```objective-c
//set your api key
[[XMMEnduserApi sharedInstance] setApiKey:kApiKey];
```

## Make your first call

Grab a contentId from your [xamoom-system](https://xamoom.net/) (open a page and copy id from url) and make your first call like this:

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] contentWithContentId:kContentId includeStyle:YES includeMenu:YES withLanguage:[XMMEnduserApi sharedInstance].systemLanguage full:YES
                                            completion:^(XMMResponseGetById *result){
                                              NSLog(@"finishedLoadDataById: %@", result.description);
                                            } error:^(XMMError *error) {
                                              NSLog(@"LoadDataById Error: %@", error.message);
                                            }
   ];
```