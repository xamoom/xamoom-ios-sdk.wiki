In this topic you will learn how to download spots and how to show loaded spots on a [MKMapView](https://developer.apple.com/documentation/mapkit/mkmapview). If your app uses the current user location do not forget to add NSLocationAlwaysAndWhenInUseUsageDescription and NSLocationWhenInUseUsageDescription to your Info.plist file. Without these informations you are not allowed to use any location based function. Read in Apples [Requesting Always Authorization](https://developer.apple.com/documentation/corelocation/choosing_the_authorization_level_for_location_services/requesting_always_authorization) guidelines.

## Load XMMSpots

First of all you need to know how to download a spot. This works with the [spotsWithTags:pageSize:cursor:options:sort:completion:](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h#L540) function of [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h).  

```swift
api.spots(withTags:["tag"], pageSize: 100, cursor: cursor, options: .includeContent, sort: .init(rawValue: 0), completion: { (spots, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let spots = spots {
      print("Spot count: \(spots.count)")
   }
})
```

Here we are loading all spots for the tag "tag". With the [options parameter](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L33) we include contentID to the spot and the [sort parameter](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMOptions.h#L89) is "none". 

## MKMapView setup

First, implement a new UIViewController to your project where you add a MKMapView. Then set the mapView delegate to self.

```swift
mapView.delegate = self
```

This delegate will allow you to handle your annotion design and the annotation click action later.

## Custom MKAnnotation

When you the MKMapView setup, it´s time to add annotations to your mapView. To combine a [XMMSpot](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMSpot.h) with [MKAnnotation](https://developer.apple.com/documentation/mapkit/mkannotation) you will have to create a custom class which inherit from MKAnnotation. In your custom annotation [init function](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Spot/CustomAnnotation.swift#L23) you have to set the location with the spots latitude and longitude.

```swift
init(spot: XMMSpot) {
   coordinate = CLLocationCoordinate2D.init(latitude: spot.latitude,
                                             longitude: spot.longitude)    
   super.init()
}
``` 

See [CustomAnnotation](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Spot/CustomAnnotation.swift) of our [Demo App](https://github.com/xamoom/xamoom-demo) for more details.

## Add MKAnnotation to MKMapView

Now its time to add the custom annotation to your mapView. You have to load your spots like a few steps earlier and create your custom annotation from the loaded spots.

```swift
api.spots(withTags:["tag"], pageSize: 100, cursor: cursor, options: .includeContent, sort: .init(rawValue: 0), completion: { (spots, hasMore, cursor, error) in
   if let error = error {
      print("Error: \(error)")
   } else if let spots = spots {
      var annotations: [MKAnnotation] = []
      for spot in spots {
         annotations.append(CustomAnnotation(spot: spot))
      }
      self.mapView.addAnnotations(annotations)
   }
})
```

## Annotation Design

The annotation design customization will be done in the **mapView(_ mapView, viewFor annotation:)** function of [MKMapViewDelegate](https://developer.apple.com/documentation/mapkit/mkmapviewdelegate). Here you can set [MKAnnotationView](https://developer.apple.com/documentation/mapkit/mkannotationview) to set your own style for the MKAnnotation.

```swift
func mapView(_ mapView: MKMapView, viewFor annotation: MKAnnotation) -> MKAnnotationView? {
   if annotation.isKind(of: CustomAnnotation.self) {
      let mapAnnotation = annotation as! CustomAnnotation
      let annotationView = MKAnnotationView.init(annotation: mapAnnotation,
                                                 reuseIdentifier: mapAnnotation.identifier)
      
      annotationView.isEnabled = true
      annotationView.canShowCallout = true
      annotationView.image = annotationImage
      
      return annotationView
    }
    
    return nil
  }
```

First, check if the the annotation is kind of your custom annotation class. After that initialize the MKAnnotationView and set your custom properties and your custom image.

## Annotation selection

To handle click events on your annotation you have to implement **mapView(_ mapView:, didSelect view:)** of the  MKMapViewDelegate. Thats the place where you can define your click action for your annotations.

## Related sources
* [CustomAnnotation](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Spot/CustomAnnotation.swift)
* [MapViewController](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Spot/MapViewController.swift)
* [MKMapView](https://developer.apple.com/documentation/mapkit)
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h)