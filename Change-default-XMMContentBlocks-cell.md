The `XMMContentBlocks` we use to display content has 9 different `UITableViewCells` to display different blocks. Follow the following steps to change one or more ContentBlocks to fit your design.

## 1. Create custom `UITableViewCell`

Create Objective-C class and inherit from `UITableViewCell`.

## 2. Add `XMMTableViewRepresentation` category in your header file

```objective-c
@interface ContentBlockTableViewCell (XMMTableViewRepresentation)

- (void)configureForCell:(XMMContentBlock *)block 
               tableView:(UITableView *)tableView 
               indexPath:(NSIndexPath *)indexPath 
                   style:(XMMStyle *)style 
                 offline:(BOOL)offline;

@end

```  

## 3. Design and implement your cell

Implement your custom logic and design your cell.

## 4. Register your cell

```objective-c
  self.contentBlocks = [[CustomContentBlocks alloc] initWithTableView:self.tableView api:self.api];
  self.contentBlocks.delegate = self;
  
  UINib *nib  = [UINib nibWithNibName:@"ContentBlockTableViewCell" bundle:[NSBundle mainBundle]];
  [self.contentBlocks.tableView registerNib:nib forCellReuseIdentifier:@"XMMContentBlock6TableViewCell"];
```

## Override didSelectRowAtIndexPath

When you register a new cell like XMMContentBlock2TableViewCell, XMMContentBlock3TableViewCell and XMMContentBlock6TableViewCell the click listener will not trigger, because in `XMMContentBlocks` the `didSelectRowAtIndexPath` handles it. The solution here:

1. Create new class and inherit from `XMMContentBlocks`
2. Override `- (void)tableView:(UITableView *)tableView didSelectRowAtIndexPath:(NSIndexPath *)indexPath`