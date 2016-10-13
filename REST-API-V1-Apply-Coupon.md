# Apply Coupon

Apply coupon to customer transaction cart. If the customer had applied other coupon, the old coupon will be replaced with the recent.

```
POST /api/v1/transactions/apply_coupon
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **code**: required. Coupon code
* **token**: required. Customer access token.

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server


### Example Request

```
POST /api/v1/transactions/apply_coupon
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"token1","code":"k1"}	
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
POST /api/v1/transactions/apply_coupon
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"token1","code":"k5"}	
```

### Example Response

```
{
  "status": "error",
  "message": "Not enough coupon quantity",
  "code": "cpnq"
}
```