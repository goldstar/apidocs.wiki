To get a JSON representation of the currently logged in user, GET request the following URL:

`http://www.goldstar.com/user`

The response will be of the form: 

```json
{
  "_embedded":
  {"default_fulfillment_data":  
    {
      "last_name":null,
      "first_name":null,
      "address":null
    }
  },
  "has_red_velvet_membership?":false,
  "_links":{},
  "id":3347213
}
```