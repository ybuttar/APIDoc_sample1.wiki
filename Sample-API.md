# Sample Stripe API Documentation

## Introduction
-> What is Stripe; What is this API all about; What is this API used for ......
## How to Connect to this API
... To connect to the stripe API you need to use the https://api.stripe.com base URL


## How to Authenticate to the Stripe API 
sample example 
If you need to authenticate with bearer auth, for example, for a cross-origin request, use -H "Authorization: Bearer sk_test_51NzrLOKK0dKHmDULaTT2T7j6JeKsxHeuUNyLXX5F5pkIWHAnuiSh1NSxzKQtYmVzol542e2hXZdv8wxFQpDZlhY700De3ZlNj3" instead of -u sk_test_51NzrLOKK0dKHmDULaTT2T7j6JeKsxHeuUNyLXX5F5pkIWHAnuiSh1NSxzKQtYmVzol542e2hXZdv8wxFQpDZlhY700De3ZlNj3.



### Balance 
you can use the Balance request to find the balance 

Responce will return standard codes.

Responce Code '200: OK'
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}