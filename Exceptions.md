#InPDV Exceptions

##Exception Codes
|Code|Code Description|
|:---:|---   |
|0|[UnknownError](#0unknownerror)|
|1|[NotFound](#1notfound)|
|2|[InvalidIdentifier](#2invalididentifier)|
|3|[InvalidConfiguration](#3invalidconfiguration)|
|4|[InvalidTransaction](#4invalidtransaction)|
|5|[NotAuthorizedTransaction](#5notauthorizedtransaction)|
|6|[InsufficientBalance](#6insufficientbalance)|
|7|[ExpiredTransactionToken](#7expiredtransactiontoken)|
|8|[InvalidTransactionToken](#8invalidtransactiontoken)|
|9|[AlreadyExecutedTransaction](#9alreadyexecutedtransaction)|
|10|[NotAuthorizedApplication](#10notauthorizedapplication)|
|11|[InvalidDocumentIdentifier](#11invaliddocumentidentifier)|
|12|[InvalidTransactionAmount](#12invalidtransactionamount)|
|13|[LockedCustomer](#13lockedcustomer)|
|14|[Duplicated](#14duplicated)|
|15|[InvalidContractConfiguration](#15invalidcontractconfiguration)|
|16|[ValidationTokenMisMatch](#16validationtokenmismatch)|
|17|[AlreadyAuthorizedTransaction](#17alreadyauthorizedtransaction)|
|18|[TokenAlreadyUsed](#18tokenalreadyused)|

##Exception Information

###0.UnknownError

###1.NotFound

###2.InvalidIdentifier

###3.InvalidConfiguration
This exception has lots of different messages, but they are only for internal usage. If you ever get this error code please contact suporte@inpdv.com.br.

###4.InvalidTransaction

###5.NotAuthorizedTransaction

###6.InsufficientBalance
**Error message:** _This customer dont have suficient balance._

This message occurs when the API tries to create/authorize/execute a transaction, and the client don't have enough POPs. In all cases our API sends SMS to inform the user that he needs more credit.

**Error message:** _The integrator has exceed the credit limit._

This message occurs when a integrator tries to sell POPs after reaching his monthly quota.

###7.ExpiredTransactionToken
**Error message:** _The transaction token has expired by timeout._

This message occurs when the API tries to authorize a transaction that have an expired token (expiration time = 3 minutes). This exception also occurs when the API tries to resend an expired transaction token.

###8.InvalidTransactionToken

###9.AlreadyExecutedTransaction
**Error message:** _The transaction already has its final state._

This message occurs when the API tries to process a transaction that is already processed.
>Ex. trying to execute a transaction that is finished or cancelled will result on this exception.

###10.NotAuthorizedApplication

###11.InvalidDocumentIdentifier
**Error message:** _This is not a valid document identifier_

This message occurs when the API receives a document identifier that has an invalid pattern.

**Error message:** _identity document must be informed_

This message occurs when the API receives no document identifier, when it's a mandatory field.

**Error message:** _identity document is different than current_

This message occurs when the comparation between the received identity document and the one we have in our database doesn't match.

###12.InvalidTransactionAmount

###13.LockedCustomer

###14.Duplicated
**Error message:** _The user identified by '{identifier}' already exists._

This message occurs when the API tries to create a user that is already exists.

###15.InvalidContractConfiguration
**Error message:** _The contract is expired._

This message occurs when the contract between your application and our API is expired.
> If you are receiving a different error message in this code please contact suporte@indpv.com.br

###16.ValidationTokenMisMatch

###17.AlreadyAuthorizedTransaction
**Error message:** _The transaction already has been authorized._

This message occurs when the API tries to authorize a transaction that is already authorized.

###18.TokenAlreadyUsed
