# Resubmit Data

Resubmit transaction data (customer_name, email, address, phone, and payment proof) to the server

```
POST /api/v1/transactions/{transaction_id}/resubmit_data
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **customer_name**: required. Customer name.
* **email**: required. Customer email.
* **address**: required. Customer address.
* **phone**: required. Customer phone.
* **token**: required. Customer access token. **Must be same with the owner of this transaction**

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server


### Example Request

```
POST /api/v1/transactions/3/resubmit_data
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"customer_name" : "a", "email" :"a@a.com", "address" : "a" , "phone" : "01234", "token":"token1"}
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
POST /api/v1/transactions/3/resubmit_data
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"customer_name" : "a", "email" :"a@a.com", "address" : "a" , "phone" : "01234", "token":"token2"}
```

### Example Response

```
{
  "status": "error",
  "message": "Invalid customer token",
  "code": "cuit"
}
```