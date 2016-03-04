#QuickRegister API

|Method|Resource|Notes|
|---|---|---|
|POST|/register/|Create/Validate/Update an user account with the supplied information| 
For more quick register samples [click here](https://github.com/POPRecarga/PartnerAPI/wiki/APISamples_QuickRegister)
<br />

## Requests

**POST Request at /register passing us the user information:**
```
POST /register HTTP/1.1
Host: api.sandbox.inpdv.com.br
Content-Type: application/json;charset=utf-8
Authorization: Bearer mseoLPM5AQvCd64VC7vX2GvOct4JlA4iH…

{
    // Mandatory Fields
    "Identifier": "+5531XXXXXXXX",
    "IdentityDocument": "71945683309",
    
    // Optional Fields
    "Email": "contato@poprecarga.com.br",
    "Gender": "Masculino",
    "CEP": "05451070",
    "State": "RS", 
    "City": "Santa Catarina",
    "Neighborhood": "Paraisopolis",
    "Patio": "Rua Fedora Leão",
    "PatioNumber": "98",
    "Complement": "Bloco 112"
}
```
> OBS: We use Correios address patterns

> OBS2: In order to get acess to this method you will need a special permission. Ask suport@inpdv.com.br if you want more information.

## Responses

**Coming soon**