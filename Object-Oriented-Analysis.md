### Classes and Responsibilities

#### ITEMS

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| Item          | - Keeps a brief description of the item<br>- Keeps a date of purchase/acquisition of the item<br>- Keeps make of the item<br>- Keeps model of the item<br>- Keeps serial number of the item (if applicable)<br>- Keeps estimated value of the item<br>- Keeps comments of the item<br>- Keeps tags of the item<br>- Keeps the photograph of the item - Keeps tags associated with the item<br>| Tag                        |

#### ItemDB

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemDB         | - Connects to the Firebase Firestore database<br>- Create, update, read, and delete items in the database | Item                        |

#### ItemDisplayActivity

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemDisplayActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Special case: Displays ItemFilteredList when a filter is selected<br>- Displays an image icon for each item in ItemList<br>- Displays a button for editing items in either ItemUpdateActivity or ItemDeleteActivity | ItemList, ItemUpdateActivity, ItemDeleteActivity, ItemManageStorage, ItemFilterActivity |

#### ItemUpdateActivity

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemUpdateActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Allows editing of displayed items<br>- Validates edits made by the user<br>- Sends changes to ItemManageStorage once edits are made | Item, ItemManageStorage    |

#### ItemDeleteActivity

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemDeleteActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Allows deleting displayed items<br>- Sends changes to ItemManageStorage once deletions are made | Item, ItemManageStorage    |

#### ItemManageStorage

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemManageStorage | - Creates and stores an ItemList containing all items from ItemDB<br>- Maintains most current attributes of every item in ItemList<br>- Informs ItemDB about changes made in ItemUpdateActivity and ItemDeleteActivity<br>- Informs Item class to update its values<br>- Sends recent ItemList to HomePageActivity for display | ItemDB, Item, HomePageActivity |

#### HomePageActivity

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| HomePageActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Displays total estimated value from ItemsTotalValue<br>- Provides options for filtering, sorting, adding tags, and editing items<br>- Allows user to add new items and photographs<br>- Allows user to select, sort, and filter items | ItemManageStorage, ItemsTotalValue, Item, ItemUpdateActivity, ItemDeleteActivity, ItemFilterFragment, ItemSelectActivity, ItemSortFragment, ItemAddPhotograph |

### Additional Classes and Responsibilities

#### ItemSortFragment

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemSortFragment | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Provides sort options for sorting ItemList by date, description, make, tags, and estimated value in ascending or descending order<br>- Sends sorted ItemList to HomePageActivity for display | ItemManageStorage, Item |

#### ItemSelectActivity

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemSelectActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Displays total estimated value from ItemsTotalValue<br>- Allows user to select multiple items, add tags, and delete items<br>- Sends selected items to ItemAddTag or ItemDeleteActivity as appropriate | ItemManageStorage, HomePageActivity, ItemDeleteActivity, ItemAddTag |

#### ItemFilterFragment

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemFilterFragment | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Provides options for filtering ItemList by date range, description keywords, make, and tags<br>- Sends filtered ItemList to ItemDisplayActivity and ItemsTotalValue for display | ItemManageStorage, ItemsTotalValue, ItemDisplayActivity |

#### ItemsTotalValue

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemsTotalValue | - Displays total estimated value of items<br>- Gets estimated values from ItemList and sums them up to set/display total value<br>- Special case: Gets estimated values from ItemFilteredList and sums them up when a filter is applied | ItemManageStorage, ItemFilteredActivity |

#### ItemAddTag

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemAddTag     | - Gets a list of items needing a tag, ItemTagList<br>- Allows user to add tags to ItemTagList<br>- Adds tags to ItemDB using item name | ItemDB, Item                |

#### Tag

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| Tag            | - Keeps tag names                                                                               | ItemDB, Item                |

#### AddTagsFragment

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| AddTagsFragment| - Displays a searchable list of existing tags<br>- Lets user type a new tag name<br>- Sends selected tags back to its caller |                             |

#### Photograph

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| Photograph     | - Keeps photographs of an item                                                                  |                             |

#### PhotographAddActivity

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| PhotographAddActivity | - Allows user to take photos using camera from the app and attach one or more photographs to an item<br>- Allows user to use photos from their photo gallery, and attach one or more photographs to an item<br>- Informs the photograph class | Photograph                   |

#### PhotographDeleteActivity

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| PhotographDeleteActivity | - Allows user to delete an attached photograph of