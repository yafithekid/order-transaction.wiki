# Order Transaction Status

Get the transaction statuses of order

```
GET /api/v1/transactions/{transaction_id}/status
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

(No params)

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server
* **data**: array of status: ['id','transaction_id','status','description','created_at','updated_at']

### Example Request

```
GET /api/v1/transactions/2/status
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
      "id": 49,
      "transaction_id": 2,
      "status": "need_payment_proof",
      "description": null,
      "created_at": "2016-10-13 12:54:44",
      "updated_at": "2016-10-13 12:54:44"
    },
    {
      "id": 48,
      "transaction_id": 2,
      "status": "unsubmitted",
      "description": null,
      "created_at": "2016-10-13 12:54:44",
      "updated_at": "2016-10-13 12:54:44"
    }
  ]
}
```


 
