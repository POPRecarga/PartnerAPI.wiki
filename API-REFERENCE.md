#API RESOURCE REFERENCE
**For resources below use as base API URL https://api.sandbox.inpdv.com.br**

##1.Authentications

|Method	|Resource|Notes	|
|---	|---	 |---	    |
|POST|/token|Retrieves an access token to use the system|

##2.Payment
Only authenticated user can do this.

|Method|Resource|Notes|
|---	|---	|---	|
|POST|/payments|Creates a new payment in the system.|
|PUT|/payments/{transactionId}/execute| Execute the specified transaction.|
|GET|/payments/{transactionId}/token/|Resend a new token for a specified transaction.|
|PUT|/payments/{transactionId}/token/{token}| Authorize the specified transaction using specified token.|
|GET|/payments/{transactionId}|Retrieve payment transaction details.|
|PUT|/payments/{transactionId}/cancel|Cancel not executed transaction. Just pending, authorized and inactive transactions can be cancelled.|

##3.Recurring
> Only authenticated user can do this.

|Method|Resource|Notes|
|---	|---	|---	|
|POST|/recurring/{}|Generate an OTPassword for the client.|
|POST|/recurring/authorize|Authorize your application to use OCTB with the user recurringToken value.|
|POST|/recurring/payment|Creates and executes an approved payment in the system.|

##4.Chargeback
>Only authenticated user can do this.

|Method|Resource|Notes|
|---|---|---|
|GET|/chargebacks/{transactionId}|Performs the transaction chargeback.| 