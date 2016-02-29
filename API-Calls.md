# API Version 2.0.0

## Content
[contentWithID:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/contentWithID:completion:)

[contentWithID:options:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/contentWithID:options:completion:)

[contentWithLocationIdentifier:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/contentWithLocationIdentifier:completion:)

[contentWitthBeaconMajor:minor:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/contentWithBeaconMajor:minor:completion:)

## Contents
[contentsWithLocation:pageSize:cursor:sort:completion](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/contentsWithLocation:pageSize:cursor:sort:completion:)

[contentsWithTags:pageSize:cursor:sort:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/contentsWithTags:pageSize:cursor:sort:completion:)

##Spots
[spotsWithLocation:radius:options:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/spotsWithLocation:radius:options:completion:)

[spotsWithLocation:radius:options:pageSize:cursor:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/spotsWithLocation:radius:options:pageSize:cursor:completion:)

[spotsWithTags:options:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/spotsWithTags:options:completion:)

[spotsWithTags:pageSize:cursor:options:sort:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/spotsWithTags:pageSize:cursor:options:sort:completion:)

##System, Settings, Menu, Style
[systemWithCompletion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/systemWithCompletion:)

[systemSettingsWithID:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/systemSettingsWithID:completion:)

[styleWithID:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/styleWithID:completion:)

[menuWithID:completion:](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMEnduserApi.html#//api/name/menuWithID:completion:)

# API Version 1.4.2

### [contentWithContentId: includeStyle: includeMenu: withLanguage: full: completion: error:](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/contentWithContentId:includeStyle:includeMenu:withLanguage:full:preview:completion:error:)

#### Parameters
| parameter | description |
| --- | --- |
| contentId | The id of the content from xamoom backend |
| style | True or False for returning the style from xamoom backend as [XMMSpot](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMSpot.html)
| menu | True or False for returning the menu from xamoom backend as Array of [XMMMenuItem](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMMenuItem.html)
| language | The requested language of the content from xamoom backend
| full | True or false for returning “unsynced” data or not
| completionHandler	| CompletionHandler returns the result
| errorHandler | ErrorHandler returns an error if one occures

#### Response

The response is a [XMMContentById](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMContentById.html) object.

#### Example 

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] contentWithContentId:kContentId includeStyle:YES includeMenu:YES withLanguage:[XMMEnduserApi sharedInstance].systemLanguage full:YES
                                            completion:^(XMMContentById *result){
                                              NSLog(@"finishedLoadDataById: %@", result.description);
                                            } error:^(XMMError *error) {
                                              NSLog(@"LoadDataById Error: %@", error.message);
                                            }
   ];
```

### [contentWithLocationIdentifier: majorId: includeStyle: includeMenu: withLanguage: completion: error: ](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/contentWithLocationIdentifier:majorId:includeStyle:includeMenu:withLanguage:completion:error:)

#### Parameters
| parameter | description |
| --- | --- |
| locationIdentifier | The locationidentifier (code saved on NFC or QR) of the marker from xamoom backend |
| style | True or False for returning the style from xamoom backend as [XMMSpot](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMSpot.html)
| menu | True or False for returning the menu from xamoom backend as Array of [XMMMenuItem](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMMenuItem.html)
| language | The requested language of the content from xamoom backend
| completionHandler	| CompletionHandler returns the result
| errorHandler | ErrorHandler returns an error if one occures

#### Response

The response is a [XMMContentByLocationIdentifier](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMContentByLocationIdentifier.html) object.

#### Example 

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] contentWithLocationIdentifier:kLocationIdentifier withMajor:"" includeStyle:YES includeMenu:YES withLanguage:[XMMEnduserApi sharedInstance].systemLanguage
                                                     completion:^(XMMContentByLocationIdentifier *result){
                                                       NSLog(@"finishedLoadDataByLocationIdentifier: %@", result.description);
                                                       self.outputTextView.text = result.description;
                                                     } error:^(XMMError *error) {
                                                       NSLog(@"LoadDataByLocationIdentifier Error: %@", error.message);
                                                     }];
```

### [contentWithLat: withLon: withLanguage: completion: error:](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/contentWithLat:withLon:withLanguage:completion:error:)

#### Parameters
| parameter | description |
| --- | --- |
| lat | The latitude of a location |
| lon | The longitude of a location |
| language | The requested language of the content from xamoom backend |
| completionHandler	| CompletionHandler returns the result
| errorHandler | ErrorHandler returns an error if one occures

#### Response

The response is a [XMMContentByLocation](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMContentByLocation.html) object.

#### Example 

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] contentWithLat:@"46.615" withLon:@"14.263" withLanguage:[XMMEnduserApi sharedInstance].systemLanguage
                                      completion:^(XMMContentByLocation *result){
                                        NSLog(@"finishedLoadDataByLocation: %@", result.description);
                                      } error:^(XMMError *error) {
                                        NSLog(@"LoadDataByLocation Error: %@", error.message);
                                      }
   ];
```

### [spotMapWithMapTags: withLanguage: completion: error:](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/spotMapWithMapTags:withLanguage:includeContent:completion:error:)

#### Parameters
| parameter | description |
| --- | --- |
| mapTags | The tags of the wanted spots |
| language | The requested language of the content from xamoom backend |
| completionHandler	| CompletionHandler returns the result
| errorHandler | ErrorHandler returns an error if one occures

#### Response

The response is a [XMMSpotMap](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMSpotMap.html) object.

#### Example 

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] spotMapWithMapTags:@[@"Cars",@"Banks"] withLanguage:[XMMEnduserApi sharedInstance].systemLanguage
                                           completion:^(XMMSpotMap *result) {
                                             NSLog(@"finishedGetSpotMap: %@", result.description);
                                           } error:^(XMMError *error) {
                                             NSLog(@"GetSpotMap Error: %@", error.message);
                                           }
   ];
```

### [contentListWithPageSize: withLanguage: withCursor: withTags: completion: error:](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/contentListWithPageSize:withLanguage:withCursor:withTags:completion:error:)

#### Parameters
| parameter | description |
| --- | --- |
| pageSize | Number of items you will get returned |
| cursor | Cursor for paging |
| tags | Tags as an array |
| language | The requested language of the content from xamoom backend |
| completionHandler	| CompletionHandler returns the result
| errorHandler | ErrorHandler returns an error if one occures

#### Response

The response is a [XMMContentList](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMContentList.html) object.

#### Example 

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] contentListWithPageSize:5 withLanguage:[XMMEnduserApi sharedInstance].systemLanguage withCursor:@"null" withTags:@[@"artists"]
                                               completion:^(XMMContentList *result){
                                                 NSLog(@"finishedGetContentList full: %@", result.description);
                                               } error:^(XMMError *error) {
                                                 NSLog(@"GetContentList Error: %@", error.message);
                                               }
   ];
```

### [closestSpotsWithLat: withLon: withRadius: withLimit: withLanguage: completion: error:](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/closestSpotsWithLat:withLon:withRadius:withLimit:withLanguage:completion:error:)

#### Parameters
| parameter | description |
| --- | --- |
| lat | Latitude |
| lon | Longitude |
| radius | Radius in decimenter |
| limit | Limit of the results |
| language | The requested language of the content from xamoom backend |
| completionHandler	| CompletionHandler returns the result
| errorHandler | ErrorHandler returns an error if one occures

#### Response

The response is a [XMMClosestSpot](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMClosestSpot.html) object.

#### Example 

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] closestSpotsWithLat:46.615 withLon:14.263 withRadius:1000 withLimit:100 withLanguage:[XMMEnduserApi sharedInstance].systemLanguage
                                           completion:^(XMMClosestSpot *result){
                                             NSLog(@"finishedLoadClosestSpots: %@", result.description);
                                           } error:^(XMMError *error) {
                                             NSLog(@"LoadClosestSpots Error: %@", error.message);
                                           }
   ];
```

### [geofenceAnalyticsMessageWithRequestedLanguage:withDeliveredLanguage:withSystemId:withSystemName:withContentId:withContentName: withSpotId: withSpotName:](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/geofenceAnalyticsMessageWithRequestedLanguage:withDeliveredLanguage:withSystemId:withSystemName:withContentId:withContentName:withSpotId:withSpotName:)

Call this after a user interacts with a geofence (contentWithLat:andLon:...).

#### Parameters
| parameter | description |
| --- | --- |
| requestedLanguage | The language you requested from the xamoom system |
| deliveredLanguage | The language you got from the xamoom system |
| systemId | The systemId you got from the xamoom system |
| systemName | The systemName you got from the xamoom system |
| contentId | The contentId you got from the xamoom system |
| contentName | The contentName you got from the xamoom system |
| spotId | The spotId you got from the system |
| spotName | The spotName you got from the system |

#### Example 

```objective-c
//make your call
[[XMMEnduserApi sharedInstance] geofenceAnalyticsMessageWithRequestedLanguage:[XMMEnduserApi sharedInstance].systemLanguage
                                                          withDeliveredLanguage:self.savedResponseContent.language
                                                                   withSystemId:self.savedResponseContent.systemId
                                                                 withSystemName:self.savedResponseContent.systemName
                                                                  withContentId:self.savedResponseContent.contentId
                                                                withContentName:self.savedResponseContent.contentName
                                                                     withSpotId:self.savedResponseContent.spotId
                                                                   withSpotName:self.savedResponseContent.spotName];
```

### [startQRCodeReaderFromViewController:didLoad:](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html#//api/name/startQRCodeReaderFromViewController:didLoad:)

Starts a QRCodeReader from a specific view. ([QRCodeReaderViewController](https://github.com/dlazaro66/QRCodeReaderView) code on Github)

#### Parameters
| parameter | description |
| --- | --- |
| requestedLanguage | The language you requested from the xamoom system |
| completionHandler	| CompletionHandler returns the result |

#### Example 

```objective-c
//set the cancelButtonTitle
[[XMMEnduserApi sharedInstance] setQrCodeViewControllerCancelButtonTitle:@"Cancel"];
//open QRCodeReaderViewController
[[XMMEnduserApi sharedInstance] startQRCodeReaderFromViewController:self didLoad:^(NSString *locationIdentifier, NSString *url) {
    NSLog(@"LocationIdentifier: %@ und url: %@", locationIdentifier, url);
}];
```

Every call is also on our documentation: [XMMEnduserApi documentation](http://xamoom.github.io/xamoom-ios-sdk/docs/html/Classes/XMMEnduserApi.html)