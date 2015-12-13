Access to these endpoints are controlled by the permissions field on the AccessKeyApplicationEdge model. Each of these endpoints requires a particular permission. There is no restriction on what can be accessed or modified with this API, granted that you have permission to do so. Each endpoint represents a set of [actions](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-actions).

### [Group](https://github.com/newscred/sso/wiki/Models#wiki-group)

* #### ``` /api/v1/group ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:group```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:group```

* #### ``` /api/v1/group/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:group```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:group```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:group```

### [Users](https://github.com/newscred/sso/wiki/Models#wiki-user)

* #### ``` /api/v1/user ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:user```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:user```

* #### ``` /api/v1/user/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:user```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:user```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:user```

### [Applications](https://github.com/newscred/sso/wiki/Models#wiki-application)

* #### ``` /api/v1/application ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:application```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:application```

* #### ``` /api/v1/application/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:application```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:application```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:application```

### [AccessKeys](https://github.com/newscred/sso/wiki/Models#wiki-accesskey)

* #### ``` /api/v1/accesskey ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:accesskey```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:accesskey```

* #### ``` /api/v1/accesskey/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:accesskey```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:accesskey```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:accesskey```

### [User Edge](https://github.com/newscred/sso/wiki/Models#wiki-user-edge)

* #### ``` /api/v1/useredge ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:useredge```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:useredge```

* #### ``` /api/v1/useredge/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:useredge```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:useredge```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:useredge```

### [AccessKey-Application Edge](https://github.com/newscred/sso/wiki/Models#wiki-accesskey-application-edge)

* #### ``` /api/v1/accesskeyapplicationedge ```
  * **[Collection](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-collection)** (GET)
    * Requires permission ```collection:accesskeyapplicationedge```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Requires permission ```create:accesskeyapplicationedge```

* #### ``` /api/v1/accesskeyapplicationedge/:id ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * Requires permission ```read:accesskeyapplicationedge```
  * **[Update](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-update)** (PUT)
    * Requires permission ```update:accesskeyapplicationedge```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Requires permission ```delete:accesskeyapplicationedge```

### [Group Invite](https://github.com/newscred/sso/wiki/Models#wiki-group-invite)

* #### ``` /api/v1/invite ```
  * **[Create](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-create)** (POST)
    * Creates an invitation token
    * Requires ```group``` and ```email``` to be in request body, where ```group``` is the id of the group, and ```email``` is the email to send the invitation to
    * Optional body parameters are ```admin```, and ```redirect```. ```admin``` must be a boolean specifying if the invited user is an admin of the group, and ```redirect``` is a URL to redirect once the invited user has accepted the group invite

* #### ``` /api/v1/invite ```
  * **[Read](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-read)** (GET)
    * List of all invitations sent out for this group that are pending
    * Requires a ```group``` query parameter specifying the id of the group we wish to list invites for

* #### ``` /api/v1/invite/:id ```
  * **[Delete](https://github.com/newscred/sso/wiki/API-Overview-v1#wiki-delete)** (DELETE)
    * Deletes an invitation token

### Access Key model Options

* #### ``` /api/v1/options/accesskey/class ```
  * Options for possible values that can be assigned to [AccessKey](https://github.com/newscred/sso/wiki/Models#wiki-class-1) model ```class``` attribute.

* #### ``` /api/v1/options/accesskey/type ```
  * Options for possible values that can be assigned to [AccessKey](https://github.com/newscred/sso/wiki/Models#wiki-type-1) model ```type``` attribute.

### Group model Options

* #### ``` /api/v1/options/group/class ```
  * Options for possible values that can be assigned to [Group](https://github.com/newscred/sso/wiki/Models#wiki-class) model ```class``` attribute.

* #### ``` /api/v1/options/group/type ```
  * Options for possible values that can be assigned to [Group](https://github.com/newscred/sso/wiki/Models#wiki-type) model ```type``` attribute.

### AccessKeyApplicationEdge model Options

* #### ``` /api/v1/options/accesskeyapplicationedge/permissions ```
  * Options for possible values that can be assigned to AccessKeyApplicationEdge model ```permissions``` attribute.

* #### End ####