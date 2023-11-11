This is the technical writing portfolio of Julia Gorobets

# Sample Stripe API Documentation
## Introduction
 -> What is Stripe; What's this API all about; Use this API for ... finance management of online stores...
## How to connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register an account on stripe.com, to be able to get full access...

## How to Authenticate to the Stripe API
go there...do that...obtain the API key...
Stripe API supports the following types of authentication:
- bearer token...
give an example of how it may look like: 
"Authorization: Bearer sk_test_51OBLnNB1CQjId2JCEU3bV1ain4HyreYdzgtrMYaMnG37w7zGYjmhBUpDv4FQOLEWR3bWxrUdhcrP3OIe14YVPCec00TgKqgEHu"

## Requests and Responses of the Stripe API
what are the requests you can use...
what can you expect as a response...
200 OK...
400 Bad Request

## Functionality 
What can one do using the Stripe API?

As a developer using the Stripe API you can:
- Check balance on a credit card
- Do refunds and so on...(core resources)

### Balance 
You can use the balance request to find out what's the amount available on a credit card...

`GET` operation is possible only for this request!  
End-point for this operation:

`{{baseUrl}}/v1/balance`

#### Responses
A response will return standard codes.

Code `200: OK`  
`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "pln",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "pln",
            "source_types": {
                "card": 0
            }
        }
    ]
}`


#### Parameters:

parameter1 - this is when you should use it; type(integer or smth else); optional/mandatory; do we have prefised values; enter an example...