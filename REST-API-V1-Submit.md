### Submit

Submit the transaction cart of customer

```
POST /api/v1/transactions/submit
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **customer_name**: required. Customer name. Use customer data if not given.
* **email**: required. Customer email. Use customer data if not given.
* **address**: required. Customer address. Use customer data if not given.
* **phone**: required. Customer phone. Use customer data if not given.
* **token**: required. Customer access token. **Must be same with the owner of this transaction** 

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server
* **GANTI RESPONSE**: 

### Example Request

```
POST /api/v1/transactions/submit
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"customer_name" : "a", "email" : "a@a.com", "address" : "a" , "phone" : "01234","token":"token1"}
```

### Example Response

```
{
  "status": "ok",
  "message": ""
}
```
