
[comment]: <>  #Payment
[//]: # Only authenticated user can do this.

[//]: # |Method|Resource|Notes|
[//]: # |---	|---	|---	|
[//]: # |POST|/payments|Creates a new payment in the system.|
[//]: # |PUT|/payments/{transactionId}/execute| Execute the specified transaction.|
[//]: # |GET|/payments/{transactionId}/token/|Resend a new token for a specified transaction.|
[//]: # |PUT|/payments/{transactionId}/token/{token}| Authorize the specified transaction using specified token.|
[//]: # |GET|/payments/{transactionId}|Retrieve payment transaction details.|
[//]: # |PUT|/payments/{transactionId}/cancel|Cancel not executed transaction. Just pending, authorized and inactive [//]: # transactions can be cancelled.|


