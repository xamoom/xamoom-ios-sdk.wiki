The [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/mapping/XMMContentBlock.h) we use to display content has 9 different block types to display. For every single blockType we have one UITableViewCell. To fit these UITableViews to your design follow the following steps.

## 1. Create custom UITableViewCell
Create a new class and inherit from UITableView.


## 2. Add SDK´s UITableView function

```swift
func configure(forCell block: XMMContentBlock!, tableView: UITableView!, indexPath: IndexPath!, style: XMMStyle!, offline: Bool) {
      // customize your cell here.
}

```  

## 3. Design and implement your cell

Also implement a .nib for designing your custom cell and set up the UI in **configure(forCell block: XMMContentBlock!, tableView: UITableView!, indexPath: IndexPath!, style: XMMStyle!, offline: Bool)**

## 4. Register your cell

```swift
let contentBlocks = XMMContentBlocks(tableView: tableView,
                                     api: ApiHelper.shared.api)
contentBlocks.delegate = self
tableView.delegate = self
tableView.dataSource = contentBlocks

self.contentBlocks.tableView.register(UINib(nibName: "CustomTableViewCell", bundle: .main), forCellReuseIdentifier: "XMMContentBlock6TableViewCell")
self.contentBlocks.delegate = self;
```

To **register(nib, forCellReuseIdentifier)** function will register your custom tableViewCell. The reuseIdentifier must me equal to the XMMContentBlockTableViewCell identifier you want to replace.

## 5. Create XMMContentBlock2TableViewCell, XMMContentBlock3TableViewCell or XMMContentBlock6TableViewCell
If you want to customize [XMMContentBlock2TableViewCell](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/Blocks/XMMContentBlock2TableViewCell.h), [XMMContentBlock3TableViewCell](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/Blocks/XMMContentBlock3TableViewCell.h) or [XMMContentBlock6TableViewCell](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/Blocks/XMMContentBlock6TableViewCell.h) you have to create a new class and inherit from [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h). In this class you have to override **tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath)**
This is needed because [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/blob/master/XamoomSDK/Classes/ContentBlocks/XMMContentBlocks.h) handles the click action for these three cells and otherwise it will not trigger your custom cell click action.

```swift 
override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
   // Your logic here
}
```

For a more detailed implementation guide, read in [custom content block table view cell](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentBlock6TableViewCell.swift), [custom content block](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentBlocks.swift) and the [custom content view controller](https://github.com/xamoom/xamoom-demo/blob/master/XamoomDemo/Customization/CustomContentViewController.swift) of our [Demo App](https://github.com/xamoom/xamoom-demo).