## Classes and Responsibilities

### ITEMS

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| Item          | - Keeps a brief description of the item<br>- Keeps a date of purchase/acquisition of the item<br>- Keeps make of the item<br>- Keeps model of the item<br>- Keeps serial number of the item (if applicable)<br>- Keeps estimated value of the item<br>- Keeps comments of the item<br>- Keeps tags of the item<br>- Keeps the photograph of the item - Keeps tags associated with the item<br>| Tag                        |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemDB         | - Connects to the Firebase Firestore database<br>- Create, update, read, and delete items in the database | Item                        |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemDisplayActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Special case: Displays ItemFilteredList when a filter is selected<br>- Displays an image icon for each item in ItemList<br>- Displays a button for editing items in either ItemUpdateActivity or ItemDeleteActivity | ItemList, ItemUpdateActivity, ItemDeleteActivity, ItemManageStorage, ItemFilterActivity |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemUpdateActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Allows editing of displayed items<br>- Validates edits made by the user<br>- Sends changes to ItemManageStorage once edits are made | Item, ItemManageStorage    |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemDeleteActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Allows deleting displayed items<br>- Sends changes to ItemManageStorage once deletions are made | Item, ItemManageStorage    |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemManageStorage | - Creates and stores an ItemList containing all items from ItemDB<br>- Maintains most current attributes of every item in ItemList<br>- Informs ItemDB about changes made in ItemUpdateActivity and ItemDeleteActivity<br>- Informs Item class to update its values<br>- Sends recent ItemList to HomePageActivity for display | ItemDB, Item, HomePageActivity |

### LIST OF ITEMS


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| HomePageActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Displays total estimated value from ItemsTotalValue<br>- Provides options for filtering, sorting, adding tags, and editing items<br>- Allows user to add new items and photographs<br>- Allows user to select, sort, and filter items | ItemManageStorage, ItemsTotalValue, Item, ItemUpdateActivity, ItemDeleteActivity, ItemFilterFragment, ItemSelectActivity, ItemSortFragment, ItemAddPhotograph |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemSortFragment | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Provides sort options for sorting ItemList by date, description, make, tags, and estimated value in ascending or descending order<br>- Sends sorted ItemList to HomePageActivity for display | ItemManageStorage, Item |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemSelectActivity | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Displays total estimated value from ItemsTotalValue<br>- Allows user to select multiple items, add tags, and delete items<br>- Sends selected items to ItemAddTag or ItemDeleteActivity as appropriate | ItemManageStorage, HomePageActivity, ItemDeleteActivity, ItemAddTag |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemFilterFragment | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Provides options for filtering ItemList by date range, description keywords, make, and tags<br>- Sends filtered ItemList to ItemDisplayActivity and ItemsTotalValue for display | ItemManageStorage, ItemsTotalValue, ItemDisplayActivity |

### TOTAL ESTIMATED VALUE

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemsTotalValue | - Displays total estimated value of items<br>- Gets estimated values from ItemList and sums them up to set/display total value<br>- Special case: Gets estimated values from ItemFilteredList and sums them up when a filter is applied | ItemManageStorage, ItemFilteredActivity |

### TAGS

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| Tag            | - Keeps tag name<br>- Stores the tag under the Item in ItemDB                                 | ItemDB, Item                |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemAddTag     | - Gets a list of items needing a tag, ItemTagList<br>- Allows user to add tags to ItemTagList<br>- Adds tags to ItemDB using item name | ItemDB, Item                |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| AddTagsFragment| - Displays a searchable list of existing tags<br>- Lets user type a new tag name<br>- Sends selected tags back to Tag class<br>- Grabs tags of already existing items from ItemDB for convenient reuse | Tag, ItemDB                            |

### PHOTOGRAPHS

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| Photograph     | - Keeps photographs of an item<br>- Inform the item and ItemDB classes                        | Item, ItemDB  |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| PhotographAddActivity | - Allows user to take photos using camera from the app and attach one or more photographs to an item<br>- Allows user to use photos from their photo gallery, and attach one or more photographs to an item<br>- Informs the photograph class | Photograph                   |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| PhotographDeleteActivity | - Allows user to delete an attached photograph of an item<br>- Inform the photograph class | Photograph |

### SCANNING

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemScan | - Specifies the serial number of an item by automatically identifying the number from an image taken by the camera<br>- Inform the item and ItemDB classes to update its serial number value<br>- Specifies the description for an item by automatically identifying the product barcode from an image taken by the camera and using associated product information<br>- Inform the Item and ItemDB classes to update its brief description value | Item, ItemDB |

### USER PROFILE

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| UserProfile | - Keeps the username of the user<br>- Keeps the password of the user | |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| UserProfileDB | - Connects to the Firebase Firestore database<br>- Create a new user profile with a username and password<br>- Update and deleter an existing user in the Firebase Firestore database<br>- Check if the username is unique and if the password matches the one in database using queries | UserProfile |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| UserProfileActivity | - Displays a window where the user can sign up for the app<br>- Special case: If the user is already a registered member of the app, i.e. the username already exists in the UserProfileDB, displays a login in window<br>- Inform the UserProfile class to update its values<br>- Add the new UserProfile to UserProfileDB | UserProfile, UserProfileDB |

