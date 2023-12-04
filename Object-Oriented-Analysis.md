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
| ItemAdapter | - Displays item values obtained from ItemList (ItemDB)<br>- Special case: Displays ItemFilteredList (taken care of in HomePageActivity) when a filter is selected<br>- Displays an image icon for each item in ItemList<br>- Displays a button for adding items<br>- Has selection functionality (i.e., when long pressed on an item we can delete or add tags to selected items) | ItemDB, SelectionViewModel, ItemAddTagsFragment, HomePageActivity |

### LIST OF ITEMS


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| HomePageActivity | - Allows the first user to sign up and returning users to log in/ log out - Displays item values obtained from ItemList (from ItemDB)<br>- Displays total estimated value<br>- Provides options for filtering, sorting, selection (delete or add tags to selected items), and editing items<br>- Allows user to add new items and photographs<br>- Allows user to select, sort, and filter items | Item, ItemAdapter, ItemFilterFragment, ItemDB, ItemSorterFragment, UserProfileActivity|

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemAddActivity | - Allows the user to add a new item to the item list<br>- Allows the user to see an Item's details<br>- Allows the user to edit an existing item<br>- Allows the user to add photographs/images to an item either through camera or gallery<br>- Allows the user to delete image/s of an item<br>- Allows the user to initiate scanning features, that is, scanning serial number or barcode | ItemDB, Item, AddItemCallback, ScanSerialNumberActivity, CarouselAdapter |

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| AddItemCallback | - Handles the result of adding an item | Item |


| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemSorterFragment | - Displays item values obtained from ItemList (from ItemDB)<br>- Provides sort options for sorting ItemList by date, description, make, tags, and estimated value in ascending or descending order<br>- Sends sorted ItemList to HomePageActivity for display | ItemAdapter, Item |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| SelectionViewModel | - Represents the live data of the count of selected items | ItemAdapter |



| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ItemFilterFragment | - Displays item values obtained from ItemList (from ItemDB)<br>- Provides options for filtering ItemList by date range, description keywords, make, and tags<br>- Sends filtered ItemList to HomePageActivity for display | ItemAdapter, Item, TagAdapter, HomePageActivity, ItemFilterFragment_TagFragment |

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
| CarouselAdapter | - Adapter for the image carousel<br>- Displays the image taken on camera/gallery to the Item details<br>-Allows for the deletion of the photographs within the item details | ItemAddActivity, Item |

### SCANNING

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| ScanSerialNumberActivity | - Specifies the serial number of an item by automatically identifying the number from an image taken by the camera<br>- Inform the Item and ItemAddActivity classes to update its serial number value | ItemAddActivity, Item |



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

| **Class Name** | **Responsibilities**                                                                           | **Collaborators**           |
|----------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| CaptureAct| - It allows scan the barcodes into their app.| CaptureActivity|

