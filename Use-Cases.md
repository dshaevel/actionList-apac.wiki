## Welcome to the actionList-apac wiki!

**Use Case: Item Entry**
* Present a simple Item Entry UI 
* Add item to the list
* Display item as now being in the list

**Use Case: Item Proximity Notification**
* Present a simple ActionList Settings UI
* Receive notification when item in list is available when you are located within a certain proximity of a store that has the item

**Implementation Details:**
* Create the ActionList data store
  * Users
  * Lists
  * Items
* Create Item in a list API
  * POST /list/:id/items
  * request body:
    `{
        keyword: ""
    }`
  * inputs to the API are the item keyword, user ID, list ID
  * using the item keyword, identify a unique item using APAC
  * add unique item id to the appropriate list
* Retrieve Items from a list API
  * GET /list/:id/items
* Retrieve Item details
  * GET /item/:id
* Item Entry UI Input Form
  * item keyword textfield
  * submit button
* ActionList UI (list of items)
* ActionList Settings UI with a checkbox to enable / disable Proximity Notification