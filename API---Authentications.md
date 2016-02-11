#Authentications

|Method	|Resource|Notes	|
|---	|---	 |---	    |
|POST|/token|Retrieves an access token to use the system|

**Here are some samples resquest and responses of the Authentication API:**

**Valid token request:**
```
POST /token HTTP/1.1
Host: api.sandbox.inpdv.com.br
content-type: application/x-www-form-urlencoded;charset=utf-8
Content-Length: 92

grant_type=client_credentials&client_id=10001&client_secret=3ad1442fec...
```