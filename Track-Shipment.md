# Track Shipment

Track the shipment using shipping id

```
GET /api/v1/transactions/track_shipment
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters (Query String)

* **shipping_id**: required 

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server
* **data**: array of [id,transaction_id,status,description,created_at,updated_at]

### Example Request

```
GET /api/v1/transactions/track_shipment?shipping_id=123
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

```

### Example Response

```
{
  "status": "ok",
  "message": "",
  "data": [
    {
      "id": 57,
      "transaction_id": 6,
      "status": "shipped",
      "description": null,
      "created_at": "2016-10-13 12:54:44",
      "updated_at": "2016-10-13 12:54:44"
    },
    {
      "id": 56,
      "transaction_id": 6,
      "status": "unsubmitted",
      "description": null,
      "created_at": "2016-10-13 12:54:44",
      "updated_at": "2016-10-13 12:54:44"
    }
  ]
}
```


 
