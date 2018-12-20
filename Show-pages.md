For showing a page properly you need to know how to load a page and how API Calls work in the SDK, if you have not read [Load pages](https://github.com/xamoom/xamoom-ios-sdk/wiki/Load-pages) and [API Calls](https://github.com/xamoom/xamoom-ios-sdk/wiki/API-Calls) you should do this before. When you already read this topics you are ready to go on. First of all you need to know that a page is called content in our SDK and the [XMMContent](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContent.h) class maps any content JSON result, to a usable object to work with.
This content object holds the [contentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContent.h#L45) parameter, this is an array of [XMMContentBlock](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContentBlock.h). The XMMContentBlock class can hold any parameter which can be set in the CMS, but the most important parameter is the [blockType](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContentBlock.h#L33) parameter. In our SDK we implemented for each of the available values a single TableViewCell. What this blockType is and which value represents which block can you read [here]. For handling these TableViewCells the [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h) class will be used. XMMContentBlocks handles the UITableViewDataSource and the UITableViewDelegate and sets the correct XMMContentTableViewCell for each blockType.

## Preperations

First of all you have to implement a UITableView in the Controller you want to show a content. Also you have to create a XMMContentBlocks object.

```swift
contentBlocks = XMMContentBlocks(tableView: tableView,
                                     api: api)
```

After successfully done this you will set the contentBlock´s and the tableView´s delegate to self. These delegates will handle any click action for the TableViewCells.
Also you have to outsource the UITableViewDelegate functionality to your XMMContentBlocks object.

```swift 
contentBlocks.delegate = self
tableView.delegate = self
tableView.dataSource = contentBlocks
```  

For understanding how the delegate functions work and how different blokckTypes affect the click behavior, check the [didSelectRowAtIndexPath](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.m#L274) of contentBlocks.

### XMMContentBlocksDelegate

The only blockType which work differently than everyone else, is the blockType 6. For handling this click event you need to implement the [XMMContentBlocksDelegate](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L52) in your Controller, for reacting to a click action of this content. 

```swift
extension ContentViewController : XMMContentBlocksDelegate {
  func didClickContentBlock(_ contentID: String!) {
    // handles contentBlock click action, if contentBlock type is 6 (Type = ContentBlock).
  }
}
```

### UITableViewDelegate

For handling any other blockType click action, just set the tableView **delegate** to self and implement the **didSelectRow** function of the UITableView. To react to the specific content block click action you have to call **didSelectRowAt** in the UITableView datasource function.

```swift
extension ContentViewController : UITableViewDelegate {
  func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    // Extends tableView didSelectRowAtIndexPath function
    // Checks automatically contentBlockType and handles click event for image, video, link, etc.
    contentBlocks?.tableView(tableView, didSelectRowAt: indexPath)
  }
}
```

### viewWillAppear

To show content in the UITableView you have to call [contentBlocks.viewWillAppear()](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L91) in the UIViewControllers **viewWillAppear** function.
After calling this line, XMMContentBlocks is able to show any content.

```swift
override func viewWillAppear(_ animated: Bool) {
   contentBlocks?.viewWillAppear()
}
```

### viewWillDisappear
When the UIViewController calls the **viewWillDisappear** function, also call [contentBlocks.viewWillDisappear()](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L97). This will ensure that all observers will be removed and every played sound will be stoped.

```swift
override func viewWillDisappear(_ animated: Bool) {
   contentBlocks?.viewWillDisappear()
}
```

## Show content

After properly setup the XMMContentBlocks class and implementing the delegates the contentBlocks object is ready for show a content. To show a content call [displayContent(content)](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L104) of the XMMContentBlocks class.

```swift
self.contentBlocks.display(self.content)
```

If you do not want to show the contents **title** and **contentsDescription** on the top, just call the [display(content, addHeader)](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h#L104) function.

```swift
self.contentBlocks.display(self.content, addHeader: false)
```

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
* [Customize the SDK](https://github.com/xamoom/xamoom-ios-sdk/wiki/Customize-XMMContentBlocks-cell)

## Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/XMMEnduserApi.h)
* [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h)
* [XMMContentBlock](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContentBlock.h)
* [ContentViewController](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Content/ContentViewController.swift)