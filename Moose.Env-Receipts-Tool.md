## Usage

I leave the rsa keys here for now, I now that is not a good practise but for testing it's better to keep them here in order to be faster.  

* Use `rsaKeysGenerator` to generate the 2 keys, one used by the tool and the other one by the server when creating a receipt
  * Be aware that if you run this you have to subsitute the keys here and in the server/api/v1
  * *this feature will be removed when we're done with testing*    
     
* When a user receives a receipt, he has to copy the whole json and bring it to the stock_taker when he wants to get this stuff
* The stock taker has to put the json inside `source.json` and run `moose_receipts`
    
* The item will be desripted and you'll see if the signature is accepted    
    
### Example   
  
* Receipt After Purchase   
`{"data":"02b9906c39f31035022c885c86578b4edfb9665deb14b56dee1b9522133396e8d4fa178e0c96e1a68d356a4a1fea25bb503fc6baa1cdd1c39b384791a7e2fe80b9ff516d79abe774d9832367268ecc93c6449dba8b430e8298d7dd13f95504257a011d1bb044158c136d3d69a17f04697cb1370321c7d4325b636e3876011d27e3d48feaee8fa1409155a91567fc9b689806cf29216d60469148db78bc89430652a023106278e1ffc0a7d56464abc0d07b61eceb5482818d2196575a10d2da5bb3be446ded87d413f0c93b6ffe941b6f0022936ffd6149522fae6f1ae2c2008588f0d5ae1ae8f99c7d0bfc3a0642aeb4786765a481fe38aa5193329190168104","signature":"3a2f8fa9cd67b05bec602fb93920ee29522eecde398e9a3cfab45f883478c6b2c19b88b08eb7a92f1621827941954069697e732af478b9307a8d444693d20117f708ddcf3902b8b6d9caf35f3882ad0771793995d601e4dcf30134ce239cf401d138a0692a128e11d3d5665f71781b2cf908d5f9237c86d870615d3b37519fd8918333e6805c024bfe199759d9cef786634a22fba0a117a393ba8348896a185cea9d250d8210bd5581891c230ca731ab1b02add0325d2f83076d385887342f87425a3bf99e1c28a738509ab7c625ae4583078610314ad79d6fb05e41afcadf37bd39c5377878083a7d59022ff8047e623bacb5cfd77a0abfecddfb5ca3370087"}`

**Put this inside source.json**   
   
* Run `moose_receipts`   
`     
  Receipt:         
    
     
  ItemID:			3     
  Name:			Gardena Stock 1       
  Coins:			20     
  Quantity:		5     
  StockID:		2    
  ObjectID:		2    
      
  Verify Signature successful    
`  


    