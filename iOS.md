# 自定义cell左滑按钮

### 设置UITableViewRowAction
```
- (NSArray*)tableView:(UITableView*)tableView editActionsForRowAtIndexPath:(NSIndexPath*)indexPath {``
    UITableViewRowAction*rowAction = [UITableViewRowActionrowActionWithStyle:UITableViewRowActionStyleDefaulttitle:@"删 除"handler:^(UITableViewRowAction*_Nonnullaction,NSIndexPath*_NonnullindexPath) {
     NSLog(@"删除要实现的代码");
    }];

    UITableViewRowAction*rowAction1 = [UITableViewRowActionrowActionWithStyle:UITableViewRowActionStyleDefaulttitle:@"标为已读"handler:^(UITableViewRowAction*_Nonnullaction,NSIndexPath*_NonnullindexPath) {

    NSLog(@"标为已读要实现的代码");
    }];

    rowAction.backgroundColor=RGB(231,96,35);

    rowAction1.backgroundColor=RGB(150,150,150);

    NSArray*arr =@[rowAction,rowAction1];

    return arr;

}
```

###自定义cell中在视图之外填充图片图层
