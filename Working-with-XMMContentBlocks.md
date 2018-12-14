At this page you can find a explanation, how to display a loaded content and how to handle the XMMContentBlocks class.

## Initialization

First, import our SDK to your UIViewController.

```swift 
import XamoomSDK
```

XMMContentBlocks needs a UITableView and a XMMEnduserApi in the constructor to get successfully initialized. So implement a UITableView in your .storyboard, .nib or programmatically and initialize the XMMContentBlock object. The best place for the initialization is in **viewDidLoad()**.

```swift 
override func viewDidLoad() {
      super.viewDidLoad()
      let api = XMMEnduserApi(apiKey: "API-KEY")
      contentBlocks = XMMContentBlocks(tableView: tableView,
                                       api: api)
}
```

## XMMContentBlocks and UITableView

With the XMMContentBlocks class you do not need to worry how your tableView gets handled anymore. With setting the tableViews **datasource** to contentBlocks **dataSource**, the XMMContentBlocks class will handle all **dataSource** functions automatically for you.

```swift 
tableView.dataSource = contentBlocks
```  

For handling the click action of an UITableViewCell, just set the tableView **delegate** to self and implement the **didSelectRow** function of the UITableView. To react to the specific content block click action you have to call **didSelectRowAt** in the UITableView datasource function.

```swift
extension ContentViewController : UITableViewDelegate {
  func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    // Extends tableView didSelectRowAtIndexPath function
    // Checks automatically contentBlockType and handles click event for image, video, link, etc.
    contentBlocks?.tableView(tableView, didSelectRowAt: indexPath)
  }
}
```

Also set the XMMContentBlocks **delegate** to self for handling XMMContentBlock **blockType** "6". 

```swift
contentBlocks.delegate = self
```

Now you just have to implement the XMMContentBlocksDelegate in your UIViewController.

```swift
extension ContentViewController : XMMContentBlocksDelegate {
  func didClickContentBlock(_ contentID: String!) {
    // handles contentBlock click action, if contentBlock type is 6 (Type = ContentBlock).
  }
}
```

## Lifecycle

To show content in the UITableView you have to call **contentBlocks.viewWillAppear()** in the UIViewControllers **viewWillAppear** function.
After calling this line, XMMContentBlocks is able to show any content.

```swift
override func viewWillAppear(_ animated: Bool) {
   contentBlocks?.viewWillAppear()
}
```

When the UIViewController calls the **viewWillDisappear** function, also call ** contentBlocks?.viewWillDisappear()**. This will ensure that all observers will be removed and every played sound will be stoped.

```swift
override func viewWillDisappear(_ animated: Bool) {
   contentBlocks?.viewWillDisappear()
}
```

## Next Step
* [Display content with XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/wiki/Display-content-with-XMMContentBlocks)
## Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/wiki/XMMEnduserApi-Documentation)
* [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-XMMContentBlocks)