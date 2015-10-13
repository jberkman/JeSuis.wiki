A `FetchedDataSource` is a simple implementation of an `NSFetchedResultsController`-based `UITableViewDataSource`. One you've implemented dozens of times, but, since this one uses Swift generics, you need not implement again.

`FetchedDataSource` conforms to [[SectionOffsetting]], so it's a great way to add some dynamic content to a storyboard-based `UITableViewController` by using [[CompoundDataSource]].

```swift

class MyTableViewController: UITableViewController {

  private class DataSource: [[FetchedDataSource]]<Banana, UITableViewCell> {

    override init(sectionOffset: Int = 0) {
      super.init(sectionOffset: sectionOffset)
      reuseIdentifier = "BananaCell"
      fetchRequest.sortDescriptors = [NSSortDescriptor(key: "price", ascending: true)]
    }

    override func configureCell(cell: UITableViewCell, forElement banana: Banana) {
      cell.detailTextLabel?.text = banana.displayPrice
    }

  }

  private lazy var dataSource = DataSource()

  override func viewDidLoad() {
    super.viewDidLoad()
    tableView.dataSource = dataSource
  }

}

```