xamoom has a lot of different contentBlocks. With XMMContentBlocks you have a easy way to display them. 

## Init

```objective-c
XMMContentBlocks *contentBlocks = [[XMMContentBlocks alloc] initWithLanguage:[XMMEnduserApi sharedInstance].systemLanguage withWidth:self.tableView.bounds.size.width];
```

## Settings

```objective-c
contentBlocks.linkColor = [UIColor redColor];
contentBlocks.showAllStoreLinks = YES;
```

## Display content

```objective-c
//with XMMContentById
[self.contentBlocks displayContentBlocksWithIdResult:result];

//with XMMContentByLocationIdentifier
[self.contentBlocks displayContentBlocksWithLocationIdentifierResult:result];

//with XMMContent
[self.contentBlocks displayContentBlocksWith:content];
```

## Change FontSize

```objective-c
[contentBlocks updateFontSizeTo:NormalFontSize];
[contentBlocks updateFontSizeTo:BigFontSize];
[contentBlocks updateFontSizeTo:BiggerFontSize];
```