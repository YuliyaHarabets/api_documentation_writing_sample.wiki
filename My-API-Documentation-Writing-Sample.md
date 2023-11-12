This is the technical writing portfolio of Julia Gorobets

# Sample Stripe API Documentation
## Introduction

The Stripe API is a set of tools and rules that allows developers to integrate Stripe's payment processing services into their applications or websites. It enables businesses to securely accept and manage online payments, set up subscription billing, handle e-commerce transactions, and create custom payment flows. The API simplifies the process of incorporating robust payment functionality without the need to build an entire payment infrastructure from scratch.

## How to connect to the Stripe API

To connect to the Stripe API, you need to use the https://api.stripe.com base URL. You also need to register an account on stripe.com, to access their services and obtain API keys:

* Go to [Stripe's website](https://stripe.com/) and sign up for an account.
* Complete the registration process to gain full access to Stripe's services.
* Obtain your API keys from the **Dashboard > Developers** section.
* Paste your API key into your application or website code to enable communication with Stripe's services. 

## How to Authenticate to the Stripe API

The Stripe API uses API keys to authenticate requests. Obtain Your API Keys in the [Stripe Dashboard](https://dashboard.stripe.com/test/dashboard). 

Test mode secret keys have the prefix `sk_test_` and live mode secret keys have the prefix `sk_live_`. Provide your API key as the basic auth username value. 

Stripe API supports the following type of authentication:
 * For cross-origin requests, you can use **Bearer Authentication**:

`"Authorization: Bearer sk_test_51OBLnNB1CQjId2JCEU3bV1ain4HyreYdzgtrMYaMnG37w7zGYjmhBUpDv4FQOLEWR3bWxrUdhcrP3OIe14YVPCec00TgKqgEHu"`

## Requests and Responses of the Stripe API

The Stripe API supports a variety of requests that allow you to interact with its services. Here are some common types of requests you can make:

**Create:**
* Purpose: Initiates the creation of a new resource, such as a payment intent, customer, or subscription.
* HTTP Method: `POST`
* Endpoint Example: `/v1/payment_intents`

**Retrieve:**
* Purpose: Retrieves information about a specific resource, such as a customer, payment intent, or subscription.
* HTTP Method: `GET`
* Endpoint Example: `/v1/customers/:customer_id`

**Update:**
* Purpose: Modifies the properties of an existing resource, such as updating a customer's information or changing a subscription.
* HTTP Method: `POST` or `PATCH`
* Endpoint Example: `/v1/customers/:customer_id`

**Delete:**
* Purpose: Deletes a resource, such as a customer or a subscription.
* HTTP Method: `DELETE`
* Endpoint Example: `/v1/customers/:customer_id`

**List:**
* Purpose: Retrieves a list of resources, such as a list of customers, payments, or subscriptions.
* HTTP Method: `GET`
* Endpoint Example: `/v1/customers`

**Webhook Endpoints:**
* Purpose: Configures and manages webhook endpoints for receiving events.
* HTTP Method: `POST`, `GET`, `DELETE`
* Endpoint Example: `/v1/webhook_endpoints`

**Authentication:**
* Purpose: Handles authentication, ensuring secure communication with the Stripe API using API keys.
* HTTP Method: `POST`, `GET`
* Endpoint Example: `/v1/identity/verify`

When interacting with the Stripe API, **responses** can be categorized as follows:

**Successful Response:**
* Status Code: 200 OK, 201 Created, etc.
* Purpose: Provides information about the created, retrieved, or updated resource.

**Error Response:**
* Status Code: 400 Bad Request, 401 Unauthorized, 404 Not Found, etc.
* Purpose: Indicates that there was an issue with the request. The response includes details about the error, such as an error message and the parameter causing the issue.

**List Response:**
* Status Code: 200 OK
* Purpose: Returns a list of resources when listing endpoints are queried.

**Empty Response:**
* Status Code: 204 No Content
* Purpose: Indicates a successful request that doesn't return any content (e.g., successful deletion).

**Webhook Event Notification:**
* Status Code: N/A (Asynchronous)
* Purpose: Sent asynchronously to your webhook endpoint when an event occurs.

## Functionality 
What can one do using the Stripe API?

As a developer using the Stripe API, you can:

**Process Payments:**
* Charge cards and handle various payment methods.
* Implement one-time or recurring payments.

**Manage Customers:**
* Create, update, and retrieve customer profiles.
* Store secure payment information.

**Handle Subscriptions**
* Set up and modify subscription plans.

**Refunds and Disputes:**
* Issue refunds.
* Manage disputes and chargebacks.

**Reports and Balances:**
* Generate financial reports.
* Check account and payment method balances.

**Custom Checkout:**
* Integrate customizable checkout forms.

**Webhooks and Notifications:**
* Receive real-time notifications through webhooks.

**Connect Platforms:**
* Facilitate payments on connected platforms.

**Fraud Prevention:**
* Implement tools for fraud prevention.

**Multi-Currency Support:**
* Support transactions in multiple currencies.

**Payouts and Connect Accounts:**
* Facilitate transfers and payouts.
* Manage accounts for connected platforms.

### Balance 
You can use the balance request to inquire about the available amount on a credit card. Only a `GET` operation is allowed for this request.

End-point:

`{{baseUrl}}/v1/balance`

#### Responses
A response will return standard codes.

Code **200: OK**

Indicates a successful request. The response body contains the requested data.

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

* `object`: Indicates the type of object, which is "balance" in this case.
* `available`: Provides information about the available balance, including amount, currency, and source types.
* `livemode`: Indicates whether the account is in live mode (true for live mode, false for test mode).
* `pending`: Contains details about the pending balance, similar to the available balance structure.

Code **400: Bad Request**

Indicates that the request was malformed or invalid.

`{
    "error": {
        "message": "Invalid request parameters",
        "param": "amount",
        "type": "invalid_request_error"
    }
}`

#### Parameters:

No parameters.