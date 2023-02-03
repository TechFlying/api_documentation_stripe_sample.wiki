The API documentation sample is part of my API docs portfolio.

# The first sample is for Stripe.

## Introduction to the Stripe API
- Describe what the Stripe API is and how developers can benefit from using this API (financial services for online stores).

## Connection
- Describe how to connect to the Stripe API (provide the Stripe API URL). 

## Authentication
- Describe how to obtain the Stripe API key and what other keys the API supports (list them and provide an example).

## Requests and responses
- Explain what requests the developers can use and what they can expect as a response.

## Functionalities
- Describe what the developers can use the API for (work with customers, deal with disputes, create files, check balances, etc.). Give examples that are listed on the Stripe website.

### Balance
- Use the Balance request to obtain information about the remaining money on a specific bank card.
- Use the GET request.
- Use this endpoint:
`{{baseUrl}}/v1/balance`

#### Responses
- Responses will return status codes:
200 for success with the following response
`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "czk",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "czk",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

#### Parameters
- Explain when to use the parameters, what they are (strings, integers, JSON). State whether they are optional or mandatory and whether there are any prefixed values. Add examples.