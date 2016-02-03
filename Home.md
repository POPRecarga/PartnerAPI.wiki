Welcome to the PartnerAPI wiki!
# Quick Links
 [[How To Use|HowToUse]]

# 1.HOW TO USE [HowToUse]

If you need a new payment method for your website, InDPV offers you the possibility to add POP option for online payment for those that does not have a bank account or credit card. They can purchase credits through points of sale and use this credits in your website. 

##1.1.AUTHENTICATION

There are three simple steps to make your first REST API call. 

###I. CREATE A APPLICATION 
Request your  client_id  and client_secret. 

###II. OBTAIN AN ACCESS TOKEN 
Before your application can access InPDV private data using the API, it must obtain an access token that grants access to that API.
To get an access token, use HTTP Basic Authentication in a /token call with the client id and secret and include a preset grant_type set to client_credentials in the request body. InPDV Authorization Server will send to your application an access token. The specific kind of access token that InPDV provides is called a “Bearer Token”.

Example Post
The following is an example POST request to obtain access token.
POST /token HTTP/1.1
Host: api.sandbox.inpdv.com.br 
content-type: application/x-www-form-urlencoded;charset=utf-8
Content-Length: 71

grant_type=client_credentials&client_id=XY1234ABC&client_secret=9&uajd0

The body of the request is all on one line. However, line feeds have been added to make the examples easier to read.

POST /token HTTP/1.1
Host: api.sandbox.inpdv.com.br 
content-type: application/x-www-form-urlencoded;charset=utf-8
Content-Length: 71

grant_type=client_credentials
&client_id=XY1234ABC
&client_secret=9&uajd0

Sample Response
The following is the sample response:
HTTP/1.1 200 OK

{
"access_token":"BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…",
"token_type":"bearer",
"expires_in":3599
}

###III. MAKE AN API CALL

Once you have your access token, you’re ready to make your call. Here’s a simple call to test InPDV API with only the required fields.

Example GET
The following is an example GET request to make an API Call.
GET /users/me HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

Sample Response:
The following is the sample response:
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
{
"identifier":"MyUserName",
"links":[]
}


 	Access token validity and expiration

InPDV-issued access tokens can be used to access all the REST API endpoints and have a finite lifetime. You must write code to detect when an access token expires. You can either do this by keeping track of the ‘expires_in’ value (returned as a value in seconds) in the token request, or handle the error response (401 Unauthorized) from the API endpoint when an expired token is used.
##1.2.	ONE-TIME PAYMENT

The one-time payment involve three steps:

###I.	Pass payment information to create a payment
First collect payment details from the user and pass them to InPDV.

###II.	Payment approval
The user must approve the payment before you can execute and complete the sale.

###III.	Execute the payment
When the user approves the payment you can complete the payment.


For all forms of payments using InPDV, the user must activate his account previously. If the user is not already active, he will finish the order upon completing his registration.


You can use one of the following method to integrate this payment option to your website:

Create Payment
The client application requests InPDV API to create a payment in the user account.

 Deliver SMS Token
The API triggers a SMS to the user with a valid Token for checkout. (The Token is a key formed by four random alphanumeric characters with an expiration.)

 Payment Approval
After receiving the SMS, the user insert the received token on the client application.
The client application calls InPDV API to execute the token validation. The API validates and reserves the payment on user account.

 Execute Payment
The client application, request to execute the payment calling InPDV API.

I. Make your first payment

There are three simple steps to make your first payment using API Integration – SMS Token call.

 CREATE PAYMENT
	
To create a payment transaction you must to make a POST request in /payments resource.

Example Post
The following is an example POST request to create a payment transaction.
POST /payments HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…
Content-Length: 190

{
    "brandId": 1,
    "identifier": "+5511XXXXXXXXX",
    "transaction": {
          "amount": 1.99,
          "currencyCode": "BRL",
          "description": "Product X"
    }
}

 	The parameters “brandId” and “currencyCode” are optional.
 	The parameter “identifier” is a user phone number in E.164 format. 
e.g., +5511999999999


Sample Response
The following is the sample response:
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
    "id":"5578a3ae-ee7f-4ed8-9e56-529da9f263d8",
    "links":[
      {
         "href":"https://api.sandbox.inpdv.com.br/payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8",
         "rel":"Self",
         "method":"Get"
      },
      {
         "href":"https://api.sandbox.inpdv.com.br/payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8/token/{token-value}",
         "rel":"Approval",
         "method":"Put"
      },
      {
         "href":" https://api.sandbox.inpdv.com.br/payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8/cancel",
         "rel":"Cancel",
         "method":"Put"
      }
    ]
}

 	The response of create payment operation has all links that you need to approval, execute or get the specified transaction.

 PAYMENT APPROVAL
	
To approve a payment transaction you must make a PUT request in /payments/{transactionId}/token/{token} resource, where {transactionId} is the identifier of a previously created transaction and {token} is alphanumeric value sent to the user.

Example PUT
The following is an example PUT request to approve a payment.
PUT /payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8/token/{token} HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…


Sample Response
The following is the sample response:
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
"id":"0cf4e997-2c5d-4bf3-8238-1c4915c5cada",
"links":[
{
"href":"https://api.sandbox.inpdv.com.br/payments/0cf4e997-2c5d-4bf3-8238-1c4915c5cada",
"rel":"Self",
"method":"Get"
},
{
"href":"https://api.sandbox.inpdv.com.br/payments/0cf4e997-2c5d-4bf3-8238-1c4915c5cada/execute",
"rel":"Execute",
"method":"Put"
                   },
                   {
                   "href":"https://api.sandbox.inpdv.com.br/payments/0cf4e997-2c5d-4bf3-8238-1c4915c5cada/cancel",
                   "rel":"Cancel",
                   "method":"Put"
                   }
]
}
 	The response of payment approval has all links that you need to execute or get the specified transaction.
 CANCEL PAYMENT
	
To cancel a payment transaction you must make a PUT request in /payments/{transactionId}/cancel resource, where {transactionId} is the  identifier of a previously created or approved transaction.

Example PUT
The following is an example PUT request to cancel a payment.
PUT /payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8/cancel HTTP/1.1
Host: sandbox.api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

 	The payment will be canceled should not have been previously executed. You can cancel payment transactions already created or approved. 
 	All transactions pending approval or pending execution are automatically canceled after an interval.
Sample Response
The following is the sample response:
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
"id":"0cf4e997-2c5d-4bf3-8238-1c4915c5cada",
"links":[
{
"href":"https://sandbox.api.sandbox.inpdv.com.br/payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8",
"rel":"Self",
"method":"Get"
}]}
 	The response of execute payment has only a link that you can get the specified transaction.

 EXECUTE PAYMENT
	
To execute a payment transaction you must make a PUT request in /payments/{transactionId}/execute resource, where {transactionId} is the identifier of a previously created and approved transaction.

Example PUT
The following is an example PUT request to execute a payment.
PUT /payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8/execute HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

Sample Response
The following is the sample response:
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
"id":"0cf4e997-2c5d-4bf3-8238-1c4915c5cada",
"links":[
{
"href":"https://api.sandbox.inpdv.com.br/payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8",
"rel":"Self",
"method":"Get"
}]}
 	The response of execute payment has only a link that you can get the specified transaction.















##1.3.	 RECURRING PAYMENTS

###1.3.1 GETTING A RECURRING TOKEN

In order to make a recurring payment you must first authenticate the relationship between your application and the client. This is a two steps process and your application must have recurring payments permissions:

 AUTHENTICATION

	First collect user identifier and pass it to InPDV.

The following is an example POST request to generate an authentication OTPassword for the user.
POST /recurring/+5531XXXXXXXXX HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

“1”

The expected response is HTTP/1.1 200 OK

 AUTHORIZATION

	After the authentication request, you need to collect the one-time password from the client in order to authorize and generate a recurring token

The following is a POST request example to authorize your application in order to get the recurring token.
POST /recurring/authorize/+5531XXXXXXXXX HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

 “845697”
	
The following is the sample response: 

HTTP/1.1 200 OK
Content-Length: 130
Content-Type: application/json; charset=utf-8
… 

"2348f9d3e20f29f7cf0a964dd2d3edb359c86f497f8b12f13b6e5c9a8c3be374c491afa7f516c13629a47c2e03ce93d3392beab3a2e5a7150b7776fb9f3722f0"

	
 	The recurringToken of the user must be passed on whenever you want to make a recurring payment




###1.3.2 PAYMENT USING A RECURRING TOKEN

Having the recurring Token of the user, making and executing a payment become simple, all you need to do is pass the purchase information and recurring token to the InPDV API.

 PAYMENT
	
The following POST request is an example of request to create and execute a new payment using the recurring method.
POST /recurring/payment/+5511XXXXXXXXX HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

{
    “brandId”: 1,
    “recurringToken”: “185ac379da056f769ab594b77f143c0083916388dcdd14746…”,
    “transaction”: {
          “amount”: 1.99,
          “currencyCode”: “BRL”,
          “description”: “Product X”
    }
}
 	The parameters “brandId” and “currencyCode” are optional.
 	The parameter “identifier” is a user phone number in E.164 format. 
e.g., +5511999999999

Sample Response
The following is the sample response:
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
"id":"0cf4e997-2c5d-4bf3-8238-1c4915c5cada",
"links":[
{
"href":"https://api.sandbox.inpdv.com.br/payments/5578a3ae-ee7f-4ed8-9e56-529da9f263d8",
"rel":"Self",
"method":"Get"
}]}
 	The response of recurring payment has only a link where you can get the specified transaction.





##1.4.	CHARGEBACKS

To execute a chargeback transaction you must make a GET request in /chargebacks/{transactionId} resource, where {transactionId} is the identifier of a previously executed transaction.

Example GET
The following is an example GET request to execute a payment.
GET /chargebacks/5578a3ae-ee7f-4ed8-9e56-529da9f263d8 HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…


#2.	API RESOURCE REFERENCE

For resources below use as base API URL https://api.sandbox.inpdv.com.br. 

##2.1.	AUTHENTICATION
Method	Resource	Parameters	Response	Notes
POST	/token	grant_type, client_id, client_secret	(200) 	Retrieves an access token to use the system.


##2.2.	PAYMENT
Only authenticated user can do this.
Method	Resource	Parameters	Response	Notes
POST	/payments	identifier
transaction (amount, description, currencyCode)	(201) 
	Creates a new payment in the system. 
PUT	/payments/{transactionId}/execute	transactionId	(200) 	Execute the specified transaction.
GET	/payments/{transactionId}/token/	 	(200) 
Status of resent token services.	Resend a new token for a specified transaction.
PUT	/payments/{transactionId}/token/{token}	transactionId
token	(200) 	Authorize the specified transaction using specified token.
GET	/payments/{transactionId}	transactionId	(200)	Retrieve payment transaction details.
PUT	/payments/{transactionId}/cancel	transactionId	(200)	Cancel not executed transaction. Just pending, authorized and inactive transactions can be cancelled.

##2.3.	RECURRING
Only authenticated user can do this.
Method	Resource	Parameters	Response	Notes
POST	/recurring/{}		(200) 	Generate an OTPassword for the client.
POST	/ recurring/authorize	Identifier,
recurringToken	(200)
recurringToken value.	Authorize your application to use OCTB with the user.
POST	/ recurring/payment	identifier,
recurringToken,
transaction (amount, description, currencyCode)	(201) 
	Creates and executes an approved payment in the system. 
##2.4.	CHARGEBACK
Only authenticated user can do this.

Method	Resource	Parameters	Response	Notes
GET	/chargebacks/{transactionId}	transactionId	(200) 
	Performs the transaction chargeback.
