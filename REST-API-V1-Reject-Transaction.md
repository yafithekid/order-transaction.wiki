# Reject Transaction

Reject the given transaction and gives it description

```
POST /api/v1/transactions/{transaction_id}/reject
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **description**: optional. The reason why the transaction is rejected. 
* **token**: required. Admin access token.

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server

### Example Request

```
POST /api/v1/transactions/3/reject
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"description":"aaaa", "token":"token1"}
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
POST /api/v1/transactions/3/reject
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"description":"aaaa", "token":"token2"}
```

### Example Response

```
{
  "status": "error",
  "message": "Invalid admin token",
  "code": "adit"
}
```