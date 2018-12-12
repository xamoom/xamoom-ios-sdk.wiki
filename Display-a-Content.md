Displaying a XMMContent is very easy. You have to create a UIViewController, which must have a UITableView.
After creating a ViewController and adding a UITableView via Storyboard or programmatically, you should add the XMMContentBlock related functionalities. 

```swift 
import UIKit
import XamoomSDK

class ContentViewController: UIViewController {
   @IBOutlet weak var tableView: UITableView!

   var content: XMMContent?
   var contentBlocks: XMMContentBlocks?
   var api: XMMEnduserApi?

   override func viewDidLoad() {
      super.viewDidLoad()
      
      let api = XMMEnduserApi(apiKey: "API-KEY")
      contentBlocks = XMMContentBlocks(tableView: tableView,
                                       api: api)
      contentBlocks?.delegate = self
      tableView.delegate = self
      tableView.dataSource = contentBlocks
   }

   override func viewWillAppear(_ animated: Bool) {
      contentBlocks?.viewWillAppear()
      if let contentId = self.content?.id {
         loadContent(contentId: id as! String) 
      }
   }

   override func viewWillDisappear(_ animated: Bool) {
      contentBlocks?.viewWillDisappear()
   }

   private func loadContent(contentId: String) {
      let options = XMMContentOptions(rawValue: 0) //rawValue 0 means no options
      let reason: XMMContentReason = .unknown 
      api?.content(withID: contentId, options: options, reason: reason) { (content, error) in
         if let error = error {
            print("Error: \(error)")
         }
         if let content = content {
            self.contentBlocks?.display(self.content)
         }
      }
   }
}

extension ContentViewController : XMMContentBlocksDelegate {
  func didClickContentBlock(_ contentID: String!) {
    // handles contentBlock click action, if contentBlock type is 6 (Type = ContentBlock).
  }
}

extension ContentViewController : UITableViewDelegate {
  func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    // Extends tableView didSelectRowAtIndexPath function
    // Checks automatically contentBlockType and handles click event for image, video, link, etc.
    // Only contentBlockType "contentBlock" will be handled by "didClickContentBlock" (XMMContentBlocksDelegate)
    // Check out XMMContentBlocks "tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath"
    contentBlocks?.tableView(tableView, didSelectRowAt: indexPath)
  }
}
```

To pass a content to ContentViewController, you have to pass the content when pushing the ContentViewController. 

```swift
let controller = ContentViewController(nibName: "ContentViewController", bundle: Bundle.main)
controller.content = content
navigationController?.pushViewController(controller, animated: true)
```

## Hide ContentBlock Header

If you want to show the content without the title, excerpt and content-image you have to call:
```swift
self.contentBlocks.display(self.content, addHeader: false)
```

instead of:

```swift
self.contentBlocks.display(self.content)
```

## Custom Style

You can change the [Style](http://xamoom.github.io/xamoom-ios-sdk/2.0.0/html/Classes/XMMStyle.html) by calling:

```swift
contentBlocks.style = self.style;
```

## Enable Playstore links

Per default we hide Windows and Playstore app links. To display them just set **showAllStoreLinks** to true

```swift
self.contentBlocks.showAllStoreLinks = true;
```

## Change the fontSize

Update the fontsize with **updateFontSize(to: TextFontSize)**

```swift
self.contentBlocks.updateFontSize(to: .BigFontSize) //.BigFontSize, .BiggerFontSize, .NormalFontSize
```

# Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/wiki/XMMEnduserApi-Documentation)
* [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-XMMContentBlocks)