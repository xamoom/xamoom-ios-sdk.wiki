# Nice to know

Before you can start implementing our SDK, start your XCode project .During the project setup please implement CocoaPods. You can find detailed instructions [here](https://cocoapods.org/).

If you've successfully set up CocoaPods, then you're ready to install the xamoom iOS SDK. Before you begin, please check a few little things to get later no problems.

* xamoom iOS SDK [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/wiki/XMMEnduserApi-Documentation)
* xamoom Sample App “[pingeborg App”](https://github.com/xamoom/xamoom-pingeborg-ios)

# Installation

The installation of our SDK works like any other Pod installation. Open your podfile in XCode and add the following line

```swift
pod 'XamoomSDK', '~> 3.10.5'
```

Then you open the terminal, navigate to the folder of the podfile and install your pods
```swift
pod install
```

After successfully installing the xamoom SDK, you are now ready to use xamoom in your app.

# Usage

If you want to use the [xamoom consumer endpoint](https://github.com/xamoom/xamoom.github.io/wiki) and already have an API-KEY for our system, then you are now able to make your the first "xammom" steps.

## Setup XMMEnduserApi

To place a call against the backend, you use the XMMEnduserApi class. In this class, all API calls which run against the backend are defined, no matter if you want to load contents, spots or markers.
To load data from your system you need to create an XMMEnduserApi object with your system's API KEY. 

First, import our SDK in the class where you want to use it.

```swift
import XamoomSDK
```

After that, create a XMMEnduserApi object.

```swift
let api = XMMEnduserApi(apiKey: "API-KEY")
```

## Load contents with tag
Once you have created your XMMEnduserApi object, you can load everything you want. Let's start with a simple example. You already set up your [system](https://xamoom.com) and added some pages and you can set "tags" to every page. So now we are loading all contents/pages with one specific tag.

```swift
let pageSize = 10 as Int32
let api = XMMEnduserApi(apiKey: "API-KEY")
api.contents(withTags: ["Example-Usage"], pageSize: pageSize, cursor: nil, sort: XMMContentSortOptions.title, completion: { (result, cursor, hasMore, error) in
   if let contents = result as? [XMMContent] {
      print("Contents: \(contents)") 
   }      
})
 ```

We are loading ten contents with the given tag name "Example-Usage". The result of this call will be an array of XMMContent ordered ascending by their titles/names.

**Note:** You can also load contents by id, but **never** use a hard coded contentId, because this id could be changed and so you are not able to load the specific content anymore. **Always** load a list of contents by tag and then load the contents per loaded id.

## Display a content

Displaying a XMMContent is very easy. First of all you have to create a UIViewController, this ViewController must have a tableView. Without a tableView the XMMContentBlocksDelagate will not work, because all XMMContentBlocks are UITableViewCells and will be set automatically with the correct type.

After creating a ViewController and adding a tableView via Storyboard reference or programmatically, you should add the XMMContentBlock related functionalities. 

Check out this code example.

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

# Related sources
* [XMMEnduserApi](https://github.com/xamoom/xamoom-ios-sdk/wiki/XMMEnduserApi-Documentation)
* [XMMContentBlocks](https://github.com/xamoom/xamoom-ios-sdk/wiki/Working-with-XMMContentBlocks)
