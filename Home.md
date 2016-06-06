# Welcome to the moose-env wiki!

## Little legenda
  
**Brief explanation of the main concepts of our environment:**    
   
* Users are divided into two categories: normal users and stock takers.   
  **Stock takers**
  * They can add items into the stock, create new users, give other users the "stock taker" power, make orders, add and withdraw money from other user's balance.
  
  **Everyone can**
    * Add items to the wishlist
    * Browse items in many different ways (filtering them by category for example)
    * Buy Items
  
   
* When you buy an item:      
  
Let's summarize what happens in this case. A normal user enters the application, whats to buy an item and selects a stock where the item is stored. He buys the item (let's say, a transistor) on the platform, but it's far from having it at home ready to be used. What we developed to handle this situation is an encrypted receipt system, helped by a QR code generator. We encode the informations that the stock taker will need about the payment (such as the item identifier, the username, coins payed, quantity..) and we sign it, then we generate a QR image from these data and we return it to the user, that will find (hopefully) the image saved into his main folder.  
He can then bring the image (in digital or hard format) to the stock taker of the stock were the item is stored and get his items. How?

* When a stock taker receives an Encrypted receipt:       
  
If you provide a system that encrypts somethings, it's obvious that you'll have something to decrypt it as well.
In the moose-env, this is the "receipts_verifier_tool". The stock taker can use any kind of QR scanner (we used "Barcode" on iOS for testing) to retrive the json data of the image brought by the user, move to the folder were the tool is kept and put the data inside the "source.json" file. Running "moose_receipts", if the receipt was actually created and signed by our server, he will see printed the info of the purchase and an identity confirmation.   




  

  
	

  
  
  

  
	