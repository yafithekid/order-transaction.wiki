# Image Upload

Upload image as base64 string to server and return the URL

```
POST /api/v1/images/upload
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache
```

### Parameters

* **image**: required. The image content represented as base64

### Response

* **status**: "ok" or "error"
* **url**: the result url of uploaded images

### Example Request

```
POST /api/v1/images/upload
Host: yafithekid-transaction.herokuapp.com
Content-Type: application/json
Accept: application/json
Cache-Control: no-cache

{"image":"base64:1234"}
```

### Example Response

```
{
  "status": "ok",
  "url": "http://lorempixel.com/200/200/"
}
```


 
