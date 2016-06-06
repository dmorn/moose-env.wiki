# Main usage:
## Moving through items
The user can scroll through the elements listed on the screen using the up/down arrow keys, or scroll by 10 elements or to the end/top of the elements using the left/right arrow buttons.
If the desired element is reached, its function can be executed by pressing the enter button.

# Items list:
## General:
The items list shows all items of all types. Scrolling through them is done like explained before.

### Filtering by category:
When the TAB button is pressed while the user is inside the Item List, a List to select categories appears.
The user can then scroll through them and show their subcategories, if there are any, by using the enter key.
If there are no subcategories, the user is asked if he wants to use the currently selected category.
Otherwise the selection is done by pressing the TAB button again.

# The item page:
When an item is selected, its details are shown in the item page. If the user presses enter while on the description, a popup window appears, in order to show even long description texts.
The user can buy an item when inside the item page, by clicking the Buy "button".

### Buying process
If there are enough items in stock and the user has enough credits, the process is successfull and a reciept-qr-code is generated and stored locally, which can then be used when retrieving the item from the stocktaker to verify the order.
If the user has not enough credits or there are not enough items in stock, an error message is printed and the user gets redirected back.

# Stocktaker actions:
Some functions are accessible by the stocktaker only, which are as follows:
Taking items from the wishlist in order to order them and later on take them from the pending orders to the stock when they are in stock.
A stocktaker can also add other users/stocktakers.