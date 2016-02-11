#Chargeback API

|Method|Resource|Notes|
|---|---|---|
|GET|/chargebacks/{transactionId}|Performs the transaction chargeback.| 

<br/>
####Here are some samples resquest and responses of the Chargeback API using fiddler:

**Valid GET at /chargebacks/{transaction} request:**
```
GET /chargebacks/c3d6f7e5-1623-45b0-a581-c1f47f201816 HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json;
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…
Content-Length: 2

```
<br/>

**Success GET at /chargebacks/{transaction} response:**
```
HTTP/1.1 200 OK
```
<br/>

**Invalid GET at /chargebacks/{transaction} response:**
```
HTTP/1.1 400 Bad Request
Content-Length: 140
Content-Type: application/json; charset=utf-8

{
    "code":4,
    "codeDescription":"InvalidTransaction",
    "extendedProperties":{"mS_LoggedBy":[{}]},
    "message":"The transaction have the wrong type."
}
```
> OBS: This error happens when you try to chargeback a transaction that was already charge backed or when the transaction you tried to chargeback isn't finished.
<br/>