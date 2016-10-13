# Received

The ordered products on transactions has arrived on destination, change its status as received

```
POST /api/v1/transactions/{transaction_id}/received
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **token**: required. Admin access token.

### Response
* **status**: 'ok' or 'error'
* **code**: response code from server
* **message**: message from server

### Example Request

```
POST /api/v1/transactions/6/received
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"token1"}
```

### Example Response

```
{
"status": "ok"
"message": ""
}
```

### Example Request

```
POST /api/v1/transactions/6/received
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"aaa"}
```

### Example Response

```
403 Forbidden
{
"status": "error"
"message": "Invalid admin token"
"code": "adit"
}
```
