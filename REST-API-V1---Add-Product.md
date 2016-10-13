# Add Product

Add product to customer transaction cart

```
POST /api/v1/transactions/add_product
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **product_id**: required. ID of product. If the customer already placed the product in cart, then override its quantity.
* **quantity**: required. Amount to be bought. 
* **token**: required. Customer access token.

### Response

* **status**: "ok" or "error"
* **code**: response code from server
* **message** : message from server

### Example Request

```
POST /api/v1/transactions/add_product
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"token1","product_id":1,"quantity":1}	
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
POST /api/v1/transactions/add_product
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"token":"token1","product_id":1,"quantity":1000}	
```

### Example Response

```
{
  "status": "error",
  "message": "Not enough product",
  "code": "prnq"
}
```
