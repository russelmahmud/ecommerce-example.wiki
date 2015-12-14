### [Auth](#auth)

#### ``` /api/auth ```
  * **[Login]()** (POST)
    * Requires permission ```collection:group```
  * **[LogOut]()** (DELETE)
    * Requires permission ```create:group```

### [Customer](https://github.com/russelmahmud/ecommerce-example/wiki/Models#customer)

* #### ``` /api/v1/customers ```
  * **[Collection]()** (GET)
    * Permission ```Authenticated User```
    * Example Response :
     ````
     {
         "id": 9,
         "username": "russel",
         "first_name": "Russel",
         "last_name": "Mahmud",
         "email": "russel@example.com"
     }
     ````
    * Permission ```Staff```
    * Example Response :
     ````
     {
        "count": 2,
        "next": null,
        "previous": null,
        "results": 
         [
             {
                 "id": 1,
                 "username": "admin",
                 "first_name": "Admin",
                 "last_name": "User",
                 "email": "admin@example.com"
            },{
                 "id": 2,
                 "username": "russel",
                 "first_name": "Russel",
                 "last_name": "Mahmud",
                 "email": "russel@example.com"
            }
        ]
     }
     ````
  
 * **[Create]()** (POST)
    * Permission ```Public```
    * Example Response :
     ````
     status_code : 201
     {
         "id": 9,
         "username": "russel",
         "first_name": "Russel",
         "last_name": "Mahmud",
         "email": "russel@example.com"
     }
     ````

* #### ``` /api/v1/customers/:id ```
  * **[Read]()** (GET)
    * Permission ```Authenticated User```
    * Example Response :
     ````
     {
         "id": 9,
         "username": "russel",
         "first_name": "Russel",
         "last_name": "Mahmud",
         "email": "russel@example.com"
     }
     ````

  * **[Partial Update]()** (PATCH)
    * Permission ```Authenticated User```

### [Product](https://github.com/russelmahmud/ecommerce-example/wiki/Models#product)

* #### ``` /api/v1/products ```
  * **[Collection]()** (GET)
    * Permission ```Public```
    * Example Response :
     ```
      {
        "count": 2,
        "next": null,
        "previous": null,
        "results": 
         [
             {
                 "id": 1,
                 "name": "iPad",
                 "quantity": 5,
                 "unit_price": 350.00
            },{
                 "id": 1,
                 "name": "iPad",
                 "quantity": 5,
                 "unit_price": 350.00
            }
        ]
      }
     ```

* #### ``` /api/v1/products/:id ```
  * **[Read]()** (GET)
    * Permission ```Public```
    * Example Response :
     ```
      {
          id: 1,
          name: "iPad",
          quantity: 5,
          unit_price: "350.00"
      }
     ```

### [Cart](https://github.com/russelmahmud/ecommerce-example/wiki/Models#cart)

#### ```/api/v1/cart```
  * **[Read]()** (GET)
    * Requires permission ```collection:accesskey```
  * **[Add]()** (POST)
    * Requires permission ```create:accesskey```
  * **[Update]()** (PUT)
    * Requires permission ```create:accesskey```
  * **[Remove]()** (DELETE)
    * Requires permission ```create:accesskey```