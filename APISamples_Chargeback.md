#Chargeback API

|Method|Resource|Notes|
|---|---|---|
|GET|/chargebacks/{transactionId}|Performs the transaction chargeback.| 
|GET|/chargebacks/{transactionId}/partial|Performs a partial chargeback|

####Here are some samples resquest and responses of the Chargeback API using fiddler:

## Requests

**Valid GET request at /chargebacks/{transaction}:**
```
GET /chargebacks/c3d6f7e5-1623-45b0-a581-c1f47f201816 HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json;
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…
Content-Length: 2

```
<br/>

**Valid GET request at /chargebacks/{transaction}/partial:**
```
GET /chargebacks/c3d6f7e5-1623-45b0-a581-c1f47f201816/partial HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json;
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

"10.50"
```
> 10.50 is the value of the partial chargeback

## Responses
**Success GET response from /chargebacks/{transaction} and /chargebacks/{transaction}/partial:**
```
HTTP/1.1 200 OK
Content-Length: 91
Content-Type: application/json; charset=utf-8

{
    "id":"9d497c60-e185-11e5-9405-00155dc23834",
    "status":"Finished",
    "amount":10.00,
    "links":[]
}
```
> OBS: The response id is the chargeback transactionId.

<br/>
**Invalid GET response from /chargebacks/{transaction}:**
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
> OBS: This error happens when you try to chargeback a transaction that was already chargebacked or when the transaction you tried to chargeback isn't finished.

<br/>
