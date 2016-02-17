# Sandbox
The sandbox environment is a version of our API that work exactly like the real one, but used only for tests. In this environment you can make all the API calls and transactions you want, but they use a different database and are not computed as real ones.

## Sandbox Links
### Sandbox API
https://api.sandbox.inpdv.com.br

This is the URL of the sandbox API. If you want to do any test we have an example store created that you can use:
```
client_id = 3
client_secret = 3333
```
This store have OneClickPayment Scope and can do both One Time Payments and Recurring/OneClick Payments.
>For more information on how to use the API click [here](https://github.com/POPRecarga/PartnerAPI/wiki#how-to-use)


### Sandbox POS Simulator
https://pos.sandbox.inpdv.com.br

If you need to credit a number in order to make a purchase test you can use this POS Simulator.

1 Choose the POP as recharge option

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step1.PNG)

2 Select the amount you want to add to your number

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step2.PNG)

3 Type and confirm your number with the area code

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step3n4.PNG)

4 Execute the operation

![Fluxogram](https://raw.githubusercontent.com/POPRecarga/PartnerAPI/master/POS_Step5.PNG)

If it is the first time you add credit to your number you will receive a SMS asking for your CPF in order to confirm your account creation. If you can't confirm your account via SMS try acessing the [Sandbox User Portal](https://portal.sandbox.inpdv.com.br/account).

### Sandbox User Portal
https://portal.sandbox.inpdv.com.br/account

This portal is used to create/access your account, and see your personal information transaction history, contact information, etc.


### Working Simulator Store
https://store.sandbox.inpdv.com.br

This site is a sample of E-commerce that use pop as a payment method. You can try it using your Sandbox user account to understand the purchase flux.