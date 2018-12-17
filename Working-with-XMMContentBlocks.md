At this page you can find a explanation, how to display a loaded content and how to handle the [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h) class.

## Initialization

First, import our SDK to your UIViewController.

```swift 
import XamoomSDK
```

XMMContentBlocks needs a UITableView and a XMMEnduserApi in the constructor to get successfully initialized. So implement a UITableView in your .storyboard, .nib or programmatically and [initialize](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L85) the XMMContentBlock object. The best place for the initialization is in **viewDidLoad()**.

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

Now you just have to implement the [XMMContentBlocksDelegate](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L52) in your UIViewController.

```swift
extension ContentViewController : XMMContentBlocksDelegate {
  func didClickContentBlock(_ contentID: String!) {
    // handles contentBlock click action, if contentBlock type is 6 (Type = ContentBlock).
  }
}
```

## Lifecycle

To show content in the UITableView you have to call [contentBlocks.viewWillAppear()](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L91) in the UIViewControllers **viewWillAppear** function.
After calling this line, XMMContentBlocks is able to show any content.

```swift
override func viewWillAppear(_ animated: Bool) {
   contentBlocks?.viewWillAppear()
}
```

When the UIViewController calls the **viewWillDisappear** function, also call [contentBlocks.viewWillDisappear()](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L97). This will ensure that all observers will be removed and every played sound will be stoped.

```swift
override func viewWillDisappear(_ animated: Bool) {
   contentBlocks?.viewWillDisappear()
}
```

## Display content with XMMContentBlocks

There are two way to display the a content. With or without a header. 
If you want to show content with the header, just call the [displayContent(content)](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L104) function of XMMContentBlocks.

```swift
self.contentBlocks.display(self.content)
```

To display a content without the header you have to call the [display(content, addHeader)](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L104)  function

```swift
self.contentBlocks.display(self.content, addHeader: false)
```

When you are not displaying the header, the contents **title** and **contentsDescription** will not be shown on the top of the UIViewController.

## Custom Style

You are also be able to change the [XMMStyle](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMStyle.h) by calling the **style** function of XMMContentBlocks.
```swift
contentBlocks.style = self.style;
```
                           
## Enable Playstore links
                           
Per default we hide Windows and Playstore app links. To display them just set **showAllStoreLinks** to true
                           
```swift
self.contentBlocks.showAllStoreLinks = true;
```
                           
## Change the fontSize

Per default we set the font size to **.NormalFontSize** in all of our UI components. If you want to override call **updateFontSize()** and choose between three different [font sizes](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L37).

Update the font size with **updateFontSize(to: TextFontSize)**
```swift
self.contentBlocks.updateFontSize(to: .BigFontSize) //.BigFontSize, .BiggerFontSize, .NormalFontSize
```

## Next Steps
* [Customize XMMContentBlocks cells](https://github.com/xamoom/xamoom-ios-sdk/wiki/Customize-XMMContentBlocks-cell)

## Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h)
* [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h)

For a more detailed implementation guide, read in the [ContentViewController](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Content/ContentViewController.swift) of our [Demo App](https://github.com/xamoom/xamoom-demo).