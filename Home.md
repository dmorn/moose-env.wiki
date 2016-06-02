# Welcome to the moose-env wiki!

## Database 

### Temp stuff
Here I put some things that are hard to remember and we'll have to add them to the documentation  

**DB explanations**
* `status` in `item` can be:
  * 1: Item in the stock
  * 2: Item ordered
  * 3: Item in the wishlist

* `type` in `user` can be:
  * 1: User is a normal user
  * 2: User is a Stock taker, i.e. is a superuser


## Server API

* **Route**: `/objects`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/categories`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/groups`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/stocks`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/items`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/objects/id={object_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/user
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/objects/cat={category_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/objects/start_cat_id={category_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/items/id={item_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/items/cat={category_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/items/start_cat_id={category_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/stock/id={stock_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/categories/id={category_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/categories/start_id={category_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
  
* **Route**: `/categories/parent_id={parent_id}`    
  **HTTP Request**: `GET`   
  **Description**:  
  
   
    
    

* **Route**: `/login`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/register`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/add_stock_taker/{username}/{stock_id}`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/balance/{username}/withdraw={amount}`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/balance/{username}/add={amount}`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/object`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/item`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/purchase/{item_id}`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/purchase_wishlist/{stock_id}`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/into_stock/{stock_id}`       
  **HTTP Request**: `POST`      
  **Description**:     
  
* **Route**: `/category`       
  **HTTP Request**: `POST`      
  **Description**:     
  

  
	

  
  
  

  
	