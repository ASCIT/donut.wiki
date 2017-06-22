The new Donut Marketplace will function much like the current one, but it will be written in Python and Flask.

## Functionality

 * Searching by categories and specific queries
 * A nice interface to display the current available items, pictures, etc.
 * Ability to add items to sell, edit their details, add pictures or comments, etc.
     * Also to delete items, if they're bought or the seller decides not to sell the thing after all

## Would be nice to have

 * Chat-like thing between buyer and seller that can also easily take down the item when the buyer buys it
 * Integration with online payment APIs to smooth the process of buying an item
 * Possibly adding the option to put items up for bidding on, instead of just buying directly

## SQL item table (shamelessly copy-pasted from the old donut site)
|Key|Type|Comments|
|---|----|--------|
|item_id | int | Unique item ID|
|cat_id | int | Unique category ID|
|item_title | string | Title of item|
|item_details | string | Details of item|
|item_images | string array | Array of links to images|
|item_condition | string | Condition of item, from Poor to New (or can be blank)|
|item_price | string | Price of item|
|item_timestamp | int | Time posted; UNIX timestamp|
|item_active | boolean | Whether or not the item is active|
|user_id | int | All we need is the id, since from there we can look up the user's name and email using the REST API|
|textbook_id | int | If it's a textbook, which one?|

Additional rows, if we decide to implement bidding:

|Key|Type|Comments|
|---|----|--------|
|item_bidding | boolean | Whether or not the item is up for bidding|
|time_left | int | How much longer before the bidding ends|