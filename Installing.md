# Installation

## Manual Installation
Download the xamoom-ios-sdk and add it to your project. Don't forget to install the [dependencies](https://github.com/xamoom/xamoom-ios-sdk/wiki/Installing#dependencies).

## Installation with [CocoaPods](https://cocoapods.org/)

Add in your podfile

    pod 'xamoom-ios-sdk', '~> 1.2.1'

Install pods via terminal

    pod install

# Usage

## Setup XMMEnduserApi

```objective-c
//set your api key
[[XMMEnduserApi sharedInstance] setApiKey:kApiKey];
```
