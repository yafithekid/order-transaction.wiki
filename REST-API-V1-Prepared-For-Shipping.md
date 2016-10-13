# Transaction has been Prepared For Shipping

The transaction is valid, and its being prepared for shipping

```
POST /api/v1/transactions/{transaction_id}/prepare_shipment
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **token**: Admin token.

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server

### Example Request

```
POST /api/v1/transactions/3/prepare_shipment
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"token1"}	
```

### Example Response

```
{
  "status": "ok",
  "message": ""
}
```

### Example Request

```
POST /api/v1/transactions/3/prepare_shipment
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"aaaa"}	
```

### Example Response

```
{
  "status": "error",
  "message": "Invalid admin token",
  "code": "adit"
}
```
