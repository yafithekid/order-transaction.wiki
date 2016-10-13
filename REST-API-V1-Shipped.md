# Shipped

Change the transaction status to "shipped", along with its shipping ID

```
POST /api/v1/transactions/{transaction_id}/shipped
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **token**: required. Admin access token.

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server

### Example Request

```
POST /api/v1/transactions/5/shipped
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
POST /api/v1/transactions/5/shipped
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"aaa"}
```

### Example Response

```
{
  "status": "error",
  "message": "Invalid admin token",
  "code": "adit"
}
```

