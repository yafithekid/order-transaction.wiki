# Send Payment Proof

Send payment proof of a transaction

```
POST /api/v1/transactions/{transaction_id}/send_payment_proof
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **payment_url**: required. Payment URL to be verfied by admin.
* **token**: required. Customer access token. 

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message**: message from server

### Example Request

```
POST /api/v1/transactions/2/send_payment_proof
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"payment_url":"http://lorempixel.com/200/200","token":"token1"}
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
POST /api/v1/transactions/2/send_payment_proof
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"payment_url":"http://lorempixel.com/200/200","token":"aaaa"}
```

### Example Response

```
{
  "status": "error",
  "message": "Invalid customer token",
  "code": "cuit"
}
```


 
