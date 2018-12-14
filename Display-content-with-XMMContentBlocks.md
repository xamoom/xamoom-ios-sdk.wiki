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