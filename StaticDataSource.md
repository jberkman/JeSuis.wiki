A `StaticDataSource` lets you build simple, static table views. It works well as the root for a [[CompoundDataSource]], but supports [[SectionOffsetting]] so it can be used inside a `CompoundDataSource` as well.

```swift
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