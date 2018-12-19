All xamoom APIs follow the json:api convetions. These shared conventions, increase productivity, take advantage of generalized tooling. Before getting started with our APIs you should inform yourself about these conventions at the [jsonapi.org](http://jsonapi.org/).
After you've done that keep on reading of how the [xamoom APIs](https://github.com/xamoom/xamoom.github.io/wiki/Overall-API-concepts) are structured and how we implemented these conventions for different use cases. 

If you finished reading in our API concepts, its time to learn how to use the [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h) and how to handle calls against our backend. If you not know what XMMEnduserApi is, read in our [Getting started](https://github.com/xamoom/xamoom-ios-sdk/wiki/Getting-started) topic.

## Make your first call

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

XMMEnduserApi functions, handle the api call results with completions. These completions always have a result, an error and additional parameters in multiple cases. All of them are optional, so please implement a null check to avoid NullPointerExceptions.

## Never hardcode ids!

**This is very important!** Never ever hardcode any Id in your application. Not even the one of your system. Always use your API key to get your system, without id and from there on use the relationships to get objects like Style or Settings. Also never hardcode Content Ids, always query for them by tags or use location identifiers to get content that is connected to a place or object. This will make your life a lot easier and makes your solution a lot more flexible.

For a more detail description read the [API Model Specifications](https://github.com/xamoom/xamoom.github.io/wiki/API-Model-Specifications) topic.

## Next Steps
* [Working with Pages](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-pages)
* [Working with Spots](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-spots)