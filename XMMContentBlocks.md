### - (instancetype)initWithTableView:(UITableView *)tableView api:(XMMEnduserApi *)api

/**
 * Initialize XMMContentBlocks with tableview and an api.
 * TableView will get set up.
 * XMMEnduserApi will be used to download other contentBlocks or map-pins.
 *
 * @param tableView Instance of an UITableView.
 * @param api Instance of XMMEnduserApi.
 */

- (instancetype)initWithTableView:(UITableView *)tableView api:(XMMEnduserApi *)api;

### - (void)viewWillAppear
/**
 * Call this method, when your view will appear.
 * This will show the content in the tableview.
 */
- (void)viewWillAppear;

### - (void)viewWillDisappear;
/**
 * Call this method, when your view will disappear.
 * This will pause sounds and remove observer.
 */
- (void)viewWillDisappear;

### - (void)displayContent:(XMMContent *)content;
/**
 * Display contentBlocks with header.
 *
 * @param content XMMContent object.
 */
- (void)displayContent:(XMMContent *)content;

### - (void)displayContent:(XMMContent *)content addHeader:(Boolean)addHeader;
/**
 * Display contentBlocks with or without header.
 *
 * @param content XMMContent object.
 * @param addHeader boolean for adding header or not.
 */
- (void)displayContent:(XMMContent *)content addHeader:(Boolean)addHeader;

### - (void)updateFontSizeTo:(TextFontSize)newFontSize;
/**
 * Can be used to change the fontSize of the text contentBlock
 * for better readability.
 *
 * @param newFontSize New fontSize of the text contentBlock
 */
- (void)updateFontSizeTo:(TextFontSize)newFontSize;
