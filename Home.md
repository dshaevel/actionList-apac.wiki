Welcome to the actionList-apac wiki!

Define initial use case: Item Entry
* Present a simple Item Entry UI 
* Add item to the list
* Display item as now being in the list

Define subsequent user case: Item Proximity Notification
* Present a simple Settings UI with a checkbox to enable / disable Proximity Notification
* Receive notification when item in list is available when you are located within a certain proximity of a store that has the item

Implementation details of initial use case:
* Item Entry input form with a textfield and a submit button
* Create a data store
  * Users
  * Lists
  * Items
* Create Item Entry API
  * inputs to the API are the item keyword, user ID, list ID
  * using the item keyword, identify a unique item using APAC
  * add unique item id to the appropriate list