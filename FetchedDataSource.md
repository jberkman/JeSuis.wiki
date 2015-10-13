A `FetchedDataSource` is a simple implementation of an `NSFetchedResultsController`-based `UITableViewDataSource`. One you've implemented dozens of times, but, since this one uses Swift generics, you need not implement again.

`FetchedDataSource` conforms to [[SectionOffsetting]], so it's a great way to add some dynamic content to a storyboard-based `UITableViewController` by using [[CompoundDataSource]].

```swift
import CoreData
import JeSuis
import UIKit

class MyTableViewController: UITableViewController {

  private class DataSource: FetchedDataSource<Banana, UITableViewCell> {

    override func configureCell(cell: UITableViewCell, forElement banana: Banana) {
      cell.detailTextLabel?.text = banana.displayPrice
    }

  }

  private lazy var dataSource = DataSource()

  var managedObjectContext: NSManagedObjectContext? {
    didSet {
      dataSource.managedObjectContext = managedObjectContext
      guard isViewLoaded() else { return }
      dataSource.reloadData()
    }
  }

  override func viewDidLoad() {
    super.viewDidLoad()
    dataSource.reuseIdentifier = "BananaCell"
    dataSource.fetchRequest.sortDescriptors = [NSSortDescriptor(key: "price", ascending: true)]
    tableView.dataSource = dataSource
  }

  override func viewWillAppear(animated: Bool) {
    super.viewWillAppear(animated)
    guard dataSource.fetchedResultsController == nil else { return }
    dataSource.reloadData()
  }

}

```