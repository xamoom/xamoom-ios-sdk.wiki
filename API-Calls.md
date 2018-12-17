To make any API Call you want the [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h) class is needed. For a more detail description read the [API Model Specifications](https://github.com/xamoom/xamoom.github.io/wiki/API-Model-Specifications) topic.

## Make a call

```swift
let api = XMMEnduserApi(apiKey: "API-KEY")
api.system(completion: { (system, error) in
   if let error == error {
      print("Error: \(error)")
   } else if let system = system {
      print("System name: \(system.name)")
   }
})
```

XMMEnduserApi functions, handle the api call results with a completion. These compilations always have a result and an error parameter. Both of them are optional, so please implement a null check to avoid NullPointerExceptions.