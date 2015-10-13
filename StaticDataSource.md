A `StaticDataSource` lets you build simple, static table views. It works well as the root for a [[CompoundDataSource]], but supports [[SectionOffsetting]] so it can be used inside a `CompoundDataSource` as well.

```swift
import JeSuis
import UIKit

class MyTableViewController: UITableViewController {

  private lazy var dataSource: StaticDataSource([
    Section(rows: [
      Row(reuseIdentifier: "reuseIdentifier") { cell, _ in
        cell.textLabel?.text = "About"
        cell.accessoryType = .DisclosureIndicator
      }
    ]),

    Section(rows: [
      Row(reuseIdentifier: "reuseIdentifier") { cell, _ in
        cell.textLabel?.text = "Accessibility"
        cell.accessoryType = .DisclosureIndicator
      }
    ]),

    Section(rows: [
      Row(reuseIdentifier: "reuseIdentifier") { cell, _ in
        cell.textLabel?.text = "Keyboard"
        cell.accessoryType = .DisclosureIndicator
      },
      Row(reuseIdentifier: "reuseIdentifier") { cell, _ in
        cell.textLabel?.text = "Language & Region"
        cell.accessoryType = .DisclosureIndicator
      }
    ]),

    Section(rows: []),

    Section(rows: [
      Row(reuseIdentifier: "reuseIdentifier") { cell, _ in
        cell.textLabel?.text = "Reset"
        cell.accessoryType = .DisclosureIndicator
      }
    ])

  ])

  ...

  func viewDidLoad() {
    super.viewDidLoad()
    tableView.dataSource = dataSource
  }

  ...
}
```

You can subclass `Row` to store data in-line if you need to access it outside of the `configureCell` block:

```swift
class StringRow: Row {
    private let string: String

    init(reuseIdentifier: String, string: String, configureCell: (cell: UITableViewCell, indexPath: NSIndexPath, string: String) -> Void) {
        self.string = string
        super.init(reuseIdentifier: reuseIdentifier) {
            configureCell(cell: $0, indexPath: $1, string: string)
        }
    }
}

...

let string = (dataSource[indexPath] as! StringRow).string

```