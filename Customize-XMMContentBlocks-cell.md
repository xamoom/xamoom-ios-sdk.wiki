There are currently [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContentBlock.h) 9 different block types. There is a UITableViewCell for each of these in the SDK. All of them can be customized to fir your design. To do so just follow these steps.

# 1. Create custom cell
Create a new class that inherits from the [XMMContentBlockTableViewCell](https://github.com/xamoom/xamoom-ios-sdk/tree/master/XamoomSDK/Classes/ContentBlocks/Blocks) you want override.

# 2. Override cell

To setup your custom cell you have to override the **configure(forCell block:, tableView:, indexPath:, style:, offline:)** function. In this function you can set the block's values to your custom UI elements.

```swift
func configure(forCell block: XMMContentBlock!, tableView: UITableView!, indexPath: IndexPath!, style: XMMStyle!, offline: Bool) {
      // customize your cell here.
}
```  

# 3. Register your cell

To register your cell you have to call **register** with your new nib.

```swift
self.contentBlocks.tableView.register(UINib(nibName: "CustomTableViewCell", bundle: .main), forCellReuseIdentifier: "XMMContentBlockTableViewCell")
```

# 4. Create XMMContentBlock2TableViewCell, XMMContentBlock3TableViewCell or XMMContentBlock6TableViewCell

If you want to customize [XMMContentBlock2TableViewCell](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/Blocks/XMMContentBlock2TableViewCell.h), [XMMContentBlock3TableViewCell](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/Blocks/XMMContentBlock3TableViewCell.h) or [XMMContentBlock6TableViewCell](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/Blocks/XMMContentBlock6TableViewCell.h) you have to create a new class and inherit from [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h). In this class you have to override **tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath)**
This is needed because [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h) handles the click action for these three cells and otherwise it will not trigger your custom cell click action.

```swift 
override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
   // Your logic here
}
```

For a detailed implementation guide, check the [CustomContentBlocks](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentBlocks.swift) class and the [CustomContentBlock6TableViewCell](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentBlock6TableViewCell.swift) of our [Demo App](https://github.com/xamoom/xamoom-demo).

## Related sources
* [CustomContentBlock6TableViewCell](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentBlock6TableViewCell.swift)
* [CustomContentBlocks](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentBlocks.swift)
* [CustomContentViewController](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentViewController.swift)