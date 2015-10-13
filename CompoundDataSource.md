A `CompoundDataSource` lets you build data sources from multiple data sources. This lets you mix static content from a [[StaticDataSource]] with fetched content from a [[FetchedDataSource]]. This is especially useful for building table views using storyboards that contain sections of dynamic fetched content.

Using a `CompoundDataSource` is simple:

```swift
import JeSuis
import UIKit

class MyTableViewController: UITableViewController {

  private lazy dataSource: CompoundDataSource = CompoundDataSource(dataSource: self)
  private lazy dyanmicDataSource: UITableViewDataSource = ...
  private lazy dynamicDataSource2: UITableViewDataSource = ...

  ...

  override func viewDidLoad() {
    super.viewDidLoad()
    
    dataSource[2] = dynamicDataSource
    dataSource[4] = dynamicDataSource2

    tableView.dataSource = dataSource
  }

}
```

`dataSource` will forward calls for sections 2 and 4 to `dynamicDataSource` and `dynamicDataSource2`, respectively, and other sections will be sent to `self`.

Extra sections can be added if the last section, according to the root data source, specifies that it contains multiple sections.

Index paths are always global, so your data source should probably implement [[SectionOffsetting]].