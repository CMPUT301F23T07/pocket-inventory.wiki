## Classes and Responsibilities (Updated on Nov 10 to Match the code at this time)

### ITEMS

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| Item          | - Keeps a brief description of the item<br>- Keeps a date of purchase/acquisition of the item<br>- Keeps make of the item<br>- Keeps model of the item<br>- Keeps serial number of the item (if applicable)<br>- Keeps estimated value of the item<br>- Keeps comments of the item<br>- Keeps tags of the item<br>- Keeps the photograph of the item - Keeps tags associated with the item<br>|                         |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemDB         | - Connects to the Firebase Firestore database<br>- Create, update, read, and delete items in the database<br>- Keeps track of the current userID | Item                        |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemAdapter | - Displays item values obtained from ItemList (ItemDB)<br>- Special case: Displays ItemFilteredList when a filter is selected<br>- Displays an image icon for each item in ItemList<br>- Displays a button for adding items<br>- Has selection functionality (i.e., when long pressed on an item we can delete or add tags to selected items) | ItemDB, SelectionViewModel, ItemAddTagsFragment, HomePageActivity |

### LIST OF ITEMS


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| HomePageActivity | - Allows the first user to sign up and returning users to log in/ log out - Displays item values obtained from ItemList (from ItemDB)<br>- Displays total estimated value<br>- Provides options for filtering, sorting, selection (delete or add tags to selected items), and editing items<br>- Allows user to add new items and photographs<br>- Allows user to select, sort, and filter items | Item, ItemAdapter, ItemFilterFragment, ItemDB, ItemSorterFragment, UserProfileActivity|

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemAddActivity | - Allows the user to add a new item to the item list<br>- Allows the user to edit an existing item | ItemDB, Item, AddItemCallback |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| AddItemCallback | - Handles the result of adding an item | Item |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemSorterFragment | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Provides sort options for sorting ItemList by date, description, make, tags, and estimated value in ascending or descending order<br>- Sends sorted ItemList to HomePageActivity for display | ItemAdapter, Item |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| SelectionViewModel | - Represents the live data of the count of selected items | ItemAdapter |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemFilterFragment | - Displays item values obtained from ItemList (from ItemManageStorage)<br>- Provides options for filtering ItemList by date range, description keywords, make, and tags<br>- Sends filtered ItemList to ItemDisplayActivity and ItemsTotalValue for display | ItemAdapter, Item, TagAdapter, HomePageActivity, ItemFilterFragment_TagFragment |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemFilterFragment_TagFragment | - Allows the user to filter by tags | Item, ItemFilterFragment |


### TAGS

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| TagAdapter| - Displays a searchable list of existing tags on the Home Screen<br>- Grabs tags of already existing items from ItemDB for convenient reuse | HomePageActivity, Item|

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemAddTagsFragment| - Allows users to add tags to selected items | ItemAdapter, HomePageActivity, Item|

### PHOTOGRAPHS

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| CameraActivity     | - Allows the user to use their camera to upload photographs of items<br>- Allows the user to upload photographs of barcodes/serial numbers for scanning | ItemScan, ItemDB, Item, PhotographAddActivity|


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
| UserProfileActivity | - Displays a window where the user can sign up for the app<br>- Special case: If the user is already a registered member of the app, i.e. the username already exists in the FirebaseAuth, displays a login in window<br>- Inform the ItemDB class to update its values<br>- Add the new UserProfile to FirebaseAuth | LoginActivity |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| LoginActivity | - It allows returning users to sign into their accounts (searches/authenticates the user using FirebaseAuth)<br>- Redirects to sign-up screen when prompted| SignUpActivity |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| SignUpActivity | - It allows new users to sign up for the app (adds the user to the FirebaseAuth)<br>- Redirects to the login screen if prompted| LoginActivity |
