Here you will learn how to setup the xamoom SDK and how to work with [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h). This class is the most important class in our SDK, because it includes all functions for loading any kind of data from our backend. 

## Installation

```swift
pod 'XamoomSDK', '~> 3.10.5'
```

## Usage

First, import our SDK where you want to use it.

```swift
import XamoomSDK
```

To get data from our backend you need to use the XMMEnduserApi class. To make it work properly, you only have to create an instance of the XMMEnduserApi class with your API KEY.

```swift
let api = XMMEnduserApi(apiKey: "API_KEY")
```

Now you are able to call any function you want from XMMEnduserapi.

## Next steps
* [API Calls](https://github.com/xamoom/xamoom-ios-sdk/wiki/API-Calls)