### [Auth](#auth)

* #### ``` /api/auth ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:group```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:group```

### [Customer](https://github.com/russelmahmud/ecommerce-example/wiki/Models#customer)

* #### ``` /api/v1/customers ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:user```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:user```

* #### ``` /api/v1/customers/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:user```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:user```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:user```

### [Products](https://github.com/russelmahmud/ecommerce-example/wiki/Models#product)

* #### ``` /api/v1/products ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:application```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:application```

* #### ``` /api/v1/products/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:application```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:application```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:application```

### [Cart](https://github.com/russelmahmud/ecommerce-example/wiki/Models#cart)

* #### ``` /api/v1/cart ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:accesskey```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:accesskey```