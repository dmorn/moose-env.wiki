##Usage

This Api uses a token based Authorization.   
Steps to get it work:   
* Retrive your token with `/login` call. If you don't have an account, please make one with `/register`. This two calls are the only ones that do not require the user to be authenticated.    

* Set the HTTP header field **Authorization** with the value `Bearer your_token`, where your_token is the token retrieved from the step listed above.    

* Set the HTTP header field **Content/Type** with the value `application/json`    
     
     
**Done**! enjoy our Api ;) 
 
##HTTP Requests 
###GET  



* **Route**: `/objects`    
  **Parameters**:    
  **Returns**: array of objects     
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories`    
  **Parameters**:    
  **Returns**: array of categories     
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/groups`    
  **Parameters**:    
  **Returns**: array of groups     
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/stocks`    
  **Parameters**:    
  **Returns**:  array of stocks    
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/items`    
  **Parameters**:    
  **Returns**: array of items     
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/objects/id={object_id}`    
  **Parameters**:    
  **Returns**: array of objects     
  **Description**: objects with the given object_id       
  **Example**:           
    
  
  
* **Route**: `/user`     
  **Parameters**:    
  **Returns**: user     
  **Description**: returns the user connected to the token       
  **Example**:           
    
  
  
* **Route**: `/objects/cat={category_id}`    
  **Parameters**: `GET`   
  **Returns**: array of objects     
  **Description**: objects with the given category_id       
  **Example**:           
    
  
  
* **Route**: `/objects/start_cat_id={category_id}`    
  **Parameters**:   
  **Returns**:      
  **Description**: gets objects with the given category id. Then takes iteratively every object that has a category as subcategory of the given category (mind blowing stuff here)       
  **Example**:           
    
  
  
* **Route**: `/items/id={item_id}`    
  **Parameters**:    
  **Returns**:  item    
  **Description**: item with the given id       
  **Example**:           
    
  
  
* **Route**: `/items/cat={category_id}`    
  **Parameters**:    
  **Returns**: array of items     
  **Description**: items with the given category_id       
  **Example**:           
    
  
  
* **Route**: `/items/start_cat_id={category_id}`    
  **Parameters**:    
  **Returns**:  array of items         
  **Description**: gets items with the given category id. Then takes iteratively every item that has a category as subcategory of the given category (mind blowing stuff here)       
  **Example**:   
   
   
   
* **Route**:  `"/items/{status}/{stock_id}/{start_cat_id}"`     
  **Parameters**:     
  **Returns***  array of items    
  **Description**: gets items with the same logic of `/items/start_cat_id`, but filters the result by status and stock_id     
  **Example**:    
        
     
     
* **Route**: `/stock/id={stock_id}`    
  **Parameters**:    
  **Returns**: A stock with the give id     
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories/id={category_id}`    
  **Parameters**:    
  **Returns**: A category with the given id     
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories/start_id={category_id}`    
  **Parameters**:    
  **Returns**: array of categories with every subcategory (iterative) of the given category     
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories/parent_id={parent_id}`    
  **Parameters**:    
  **Returns**: array of categories with the given parent_id     
  **Description**:        
  **Example**:           
    
  
   
    
### POST    
  

* **Route**: `/login`       
  **Parameters**: `{"username":string, "password": string}`      
  **Returns**: `{"token":"dRBCRdLaRnNGTZGBxhVjYY8f9PM="}`        
  **Description**: The token that you need to append to every request in the Authentication header        
  **Example**: `curl -H "Content-Type: application/json" -X POST -d '{"username":"faker", "password": "faker"}' http://localhost:8080/login`           
    
  
* **Route**: `/register`       
  **Parameters**: `{"username":string, "password": string, "email": string, "name": string, "surname": string, "group_id": int}`        
  **Returns**: The created user     
  **Description**: Use this to register a new user. It will be registered has a Normal user (type 1)       
  **Example**: `curl -H "Content-Type: application/json" -X POST -d '{"username":"faker", "password": "faker", "email": "faker@com", "name": "faker", "surname": "faker", "group_id": x}' http://localhost:8080/register`           
       
  
* **Route**: `/add_stock_taker/{username}/{stock_id}`       
  **Parameters**:      
  **Returns**:  The updated user    
  **Description**: Use this if you want to change the type of a user from Normal to Stock Taker. Only users that are already Stock Takers can perform this.         
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/add_stock_taker/faker/x`           
       
  
* **Route**: `/balance/{username}/withdraw={amount}`       
  **Parameters**:       
  **Returns**: Updated user     
  **Description**: Used if a Stock Taker has to withdraw some money to another user's account. Only Stock takers can perform this operation       
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/balance/faker/withdraw=x`          
       
  
* **Route**: `/balance/{username}/add={amount}`       
  **Parameters**:       
  **Returns**: Updated user     
  **Description**: Used if a Stock Taker has to add some money to another user's account. Only Stock takers can perform this operation         
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/balance/faker/add=x`           
       
  
* **Route**: `/object`       
  **Parameters**: json object    
  **Returns**: the object     
  **Description**: Adds a new object       
  **Example**:           
       
  
* **Route**: `/item`       
  **Parameters**: json item     
  **Returns**: the item     
  **Description**: adds a new item to the system with `status = 3`. It means that the item has been added to the wishlist.       
  **Example**:           
       
  
* **Route**: `/purchase/{item_id}/{quantity}`  
  **Parameters**: json of the item      
  **Returns**: **A QR Image that the user can print/save and bring as receipt to the stock_taker**     
  **Description**: used to purchase an item       
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/purchase/3/5`          
       
  
* **Route**: `/purchase_from_wishlist/{stock_id}/{item_id}`       
  **Parameters**:       
  **Returns**: `Done`     
  **Description**: Used from a stock taker to buy the item that is in the wishlist of his own stock. Only Stock Takers can perform this operation and only if they own the stock with the required stock_id              
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/purchase_wishlist/x`            
       
  
* **Route**: `/put_into_stock/{stock_id}`       
  **Parameters**:        
  **Returns**: `Done`     
  **Description**: Used when the stock taker receives the orderer items and puts them into the stock.       
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/into_stock/x`          
    
   
* **Route**: `/new_item_into_stock/{username}`    
  **Parameters**: json item       
  **Returns**: user updated    
  **Description**: Use this when a stock taker wants to add a new item directly inside the stock. `username` is the user that brought the item and will get the coins as payment.    
     
    
* **Route**: `/category`       
  **Parameters**: json category      
  **Returns**: the category     
  **Description**: Adds a new cateogry      
  **Example**:     
    
    
* **Route**: `/stock`       
  **Parameters**: json stock      
  **Returns**: the stock     
  **Description**: Adds a new stock      
  **Example**:        
        