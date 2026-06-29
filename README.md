# WestraPay Card S2S Paynectra Integration Guide

This guide explains how a merchant can integrate with the WestraPay card server-to-server API for card collections routed through Paynectra.

## Base URL

```text
https://connect.westrapay.com/api/v1
```

## API Credentials

WestraPay will issue each merchant an API username and API password.

| Field | Example |
| --- | --- |
| API username | `your_api_username` |
| API password | `your_api_password` |
| Merchant ID | `your_merchant_id` |

Keep the API password private. Do not expose it in frontend or mobile applications. Generate tokens from your backend server.

For card S2S processing, your merchant account must be configured by WestraPay to route card transactions through the `PAYNECTRA` gateway.

## Generate Token

Use HTTP Basic Authentication to generate a bearer token.

```bash
curl --location 'https://connect.westrapay.com/api/v1/' \
  --user 'your_api_username:your_api_password'
```

Successful response:

```json
{
  "expires_at": "2026-06-30T12:17:08Z",
  "token": "YOUR_TOKEN_HERE"
}
```

Use the returned token in card payment requests:

```http
Authorization: Bearer YOUR_TOKEN_HERE
```

## Initiate Card S2S Payment

Endpoint:

```http
POST /card/s2s/initiate
```

Full URL:

```text
https://connect.westrapay.com/api/v1/card/s2s/initiate
```

Important security note: this endpoint receives raw card details. Merchants should only collect, transmit, or store card data if they meet the required PCI/security obligations. Always use HTTPS and never log full card numbers or CVV values.

## Request Fields

| Field | Required | Description |
| --- | --- | --- |
| `impalaMerchantId` | Yes | Merchant ID issued by WestraPay. |
| `currency` | Yes | Transaction currency, for example `USD`, `KES`, or `RWF`. |
| `amount` | Yes | Amount to charge. |
| `externalId` | Yes | Merchant unique transaction reference. Must be unique for every request. |
| `callbackUrl` | Yes | Merchant webhook URL for final transaction status. |
| `redirectUrl` | No | Merchant page where the customer should return after 3DS/browser completion. |
| `ip_address` | Yes | Customer IP address. |
| `customer_first_name` | Yes | Customer first name. |
| `customer_last_name` | Yes | Customer last name. |
| `customer_phone_code` | No | Phone country code, for example `254` or `250`. |
| `customer_phone` | Yes | Customer phone number. |
| `customer_email` | Yes | Customer email address. |
| `billing_first_name` | Yes | Billing first name. |
| `billing_last_name` | Yes | Billing last name. |
| `billing_street` | Yes | Billing street address. |
| `billing_city` | Yes | Billing city. |
| `billing_country` | Yes | Billing country code, for example `KE` or `RW`. |
| `billing_post_code` | Yes | Billing postal code. |
| `billing_state` | Yes | Billing state or region. |
| `card_holder` | Yes | Name printed on the card. |
| `card_number` | Yes | Card number. |
| `card_exp_month` | Yes | Expiry month in `MM` format. |
| `card_exp_year` | Yes | Expiry year in `YYYY` format. |
| `card_security_code` | Yes | Card CVV/CVC. |
| `description` | No | Merchant payment description. |
| `channel` | No | Optional merchant channel label. |

## Example Request

Replace the card details with processor-approved test card details or the customer's real card details in production.

```bash
curl --location 'https://connect.westrapay.com/api/v1/card/s2s/initiate' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer YOUR_TOKEN_HERE' \
  --data-raw '{
    "impalaMerchantId": "your_merchant_id",
    "currency": "USD",
    "amount": 10,
    "externalId": "merchant-card-order-10001",
    "callbackUrl": "https://your-domain.com/westrapay/card/callback",
    "redirectUrl": "https://your-domain.com/payment/return",
    "ip_address": "102.68.1.10",
    "customer_first_name": "Jane",
    "customer_last_name": "Doe",
    "customer_phone_code": "250",
    "customer_phone": "790030353",
    "customer_email": "jane@example.com",
    "billing_first_name": "Jane",
    "billing_last_name": "Doe",
    "billing_street": "KG 1 Ave",
    "billing_city": "Kigali",
    "billing_country": "RW",
    "billing_post_code": "00000",
    "billing_state": "Kigali",
    "card_holder": "JANE DOE",
    "card_number": "4111111111111111",
    "card_exp_month": "08",
    "card_exp_year": "2028",
    "card_security_code": "123",
    "description": "Payment for merchant-card-order-10001"
  }'
```

## Successful Initiation Response

This means WestraPay accepted the request for processing. If `payment_url` is returned, redirect the customer to that URL to complete any required 3DS/browser authentication.

```json
{
  "status": "success",
  "message": "Payment initiated successfully",
  "payment_url": "https://connect.westrapay.com/payment/9af0b6c6d5a24f62a2f1cdb78c3a1001",
  "secure_id": "9af0b6c6d5a24f62a2f1cdb78c3a1001",
  "external_id": "merchant-card-order-10001",
  "order_id": "merchant-card-order-10001-1710000000",
  "amount": 10,
  "currency": "USD",
  "payment_status": "PENDING",
  "status_description": "PENDING",
  "description": "Payment for merchant-card-order-10001"
}
```

The payment is not final until a callback is received. Store `secure_id`, `external_id`, `order_id`, amount, currency, and a pending status.

## Failed Initiation Response

```json
{
  "status": "error",
  "error": "Payment initiation failed",
  "code": "INIT_FAIL",
  "message": "Payment initiation failed",
  "secure_id": "9af0b6c6d5a24f62a2f1cdb78c3a1001",
  "external_id": "merchant-card-order-10001",
  "gateway": "PAYNECTRA"
}
```

Do not treat failed initiation as a successful charge. You may show a simple payment failure message to the customer and allow them to retry with a new `externalId`.

## Customer Redirect Flow

1. Initiate the payment using `/card/s2s/initiate`.
2. Store the returned `secure_id` and mark the order as pending.
3. If `payment_url` is present, redirect the customer to `payment_url`.
4. WestraPay redirects the customer to the processor page when required.
5. After completion, the customer may be returned to your `redirectUrl`.
6. Use the server-to-server callback as the source of truth for the final payment status.

## Callback Webhook

WestraPay sends a POST request to the `callbackUrl` supplied in the initiation request.

Your webhook should:

- Accept `POST` requests.
- Accept `Content-Type: application/json`.
- Return HTTP 200 after processing the callback.
- Use `externalId` and `secureId` for reconciliation.
- Treat duplicate callbacks as idempotent.

### Successful Card Callback

```json
{
  "transactionStatus": "COMPLETE",
  "transactionReport": "COMPLETE",
  "currency": "USD",
  "amount": {
    "value": 10,
    "currency": "USD"
  },
  "grossAmount": {
    "value": 10,
    "currency": "USD"
  },
  "fee": {
    "value": 0,
    "currency": "USD"
  },
  "netAmount": {
    "value": 10,
    "currency": "USD"
  },
  "secureId": "9af0b6c6d5a24f62a2f1cdb78c3a1001",
  "externalId": "merchant-card-order-10001"
}
```

### Failed Card Callback

```json
{
  "transactionStatus": "FAILED",
  "transactionReport": "Payment failed",
  "currency": "USD",
  "amount": {
    "value": 10,
    "currency": "USD"
  },
  "grossAmount": {
    "value": 10,
    "currency": "USD"
  },
  "fee": {
    "value": 0,
    "currency": "USD"
  },
  "netAmount": {
    "value": 10,
    "currency": "USD"
  },
  "secureId": "9af0b6c6d5a24f62a2f1cdb78c3a1001",
  "externalId": "merchant-card-order-10001"
}
```

## Status Values

| Status | Meaning |
| --- | --- |
| `PENDING` | Payment is still being processed or waiting for customer authentication. |
| `COMPLETE` | Payment completed successfully. |
| `FAILED` | Payment failed, was declined, blocked, or could not be completed. |
| `EXPIRED` | Payment expired before completion. |

## Reconciliation Rules

- Treat initiation success as pending.
- Mark orders paid only after receiving `transactionStatus: COMPLETE`.
- Mark orders failed when receiving `transactionStatus: FAILED` or `EXPIRED`.
- Store both `externalId` and `secureId`.
- Use a new `externalId` for every request.
- Do not expose processor-specific errors or raw decline details to customers.
- Use the callback as the final source of truth, not the browser redirect alone.

## Recommended Integration Flow

1. Generate a token using Basic Auth.
2. Initiate card payment using `/card/s2s/initiate`.
3. Store the returned `secure_id`, `external_id`, `order_id`, amount, currency, and pending status.
4. Redirect the customer to `payment_url` when provided.
5. Wait for the callback on your `callbackUrl`.
6. Update the final transaction status from the callback.
7. Reconcile using `externalId`, `secureId`, `currency`, and `amount`.
