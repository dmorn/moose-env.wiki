##HTTP Requests  
###GET  



* **Route**: `/objects`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/groups`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/stocks`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/items`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/objects/id={object_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/user`     
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/objects/cat={category_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/objects/start_cat_id={category_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/items/id={item_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/items/cat={category_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/items/start_cat_id={category_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/stock/id={stock_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories/id={category_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories/start_id={category_id}`    
  **Parameters**: `GET`   
  **Returns**:      
  **Description**:        
  **Example**:           
    
  
  
* **Route**: `/categories/parent_id={parent_id}`    
  **Parameters**: `GET`   
  **Returns**:      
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
  **Parameters**: `POST`      
  **Returns**:      
  **Description**:        
  **Example**:           
       
  
* **Route**: `/item`       
  **Parameters**:      
  **Returns**:      
  **Description**:        
  **Example**:           
       
  
* **Route**: `/purchase/{item_id}/{quantity}`  
  **Parameters**: json of the item      
  **Returns**: TODO: should return a receipt!     
  **Description**: used to purchase an item       
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/purchase/3/5`          
       
  
* **Route**: `/purchase_wishlist/{stock_id}`       
  **Parameters**:       
  **Returns**: `Done`     
  **Description**: Used from a stock taker to buy the items that are in the wishlist of his own stock. Only Stock Takers can perform this operation and only if they own the stock with the required stock_id              
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/purchase_wishlist/x`            
       
  
* **Route**: `/into_stock/{stock_id}`       
  **Parameters**:        
  **Returns**: `Done`     
  **Description**: Used when the stock taker receives the orderer items and puts them into the stock.       
  **Example**: `curl -H "Content-Type: application/json" -H "Authorization: Bearer dRBCRdLaRnNGTZGBxhVjYY8f9PM=" -X POST http://localhost:8080/into_stock/x`          
       
  
* **Route**: `/category`       
  **Parameters**: `POST`      
  **Returns**:      
  **Description**:        
  **Example**:           
        