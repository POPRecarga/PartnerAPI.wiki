#Chargeback API

|Method|Resource|Notes|
|---|---|---|
|GET|/chargebacks/{transactionId}|Performs the transaction chargeback.| 

<br/>
####Here are some samples resquest and responses of the Chargeback API using fiddler:

**Valid /chargebacks/{transaction} request:**
```
GET /chargebacks/c3d6f7e5-1623-45b0-a581-c1f47f201816 HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json;
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…
Content-Length: 2

```

**Valid /chargebacks/{transaction} response:**
```
HTTP/1.1 200 OK
```