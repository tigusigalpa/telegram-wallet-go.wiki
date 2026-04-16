This page provides a comprehensive reference for all available methods and types in the `telegram-wallet-go` SDK.

## Client Methods

The `walletpay.Client` provides the following methods for interacting with the Wallet Pay API.

### `CreateOrder`

Creates a new payment order.

```go
func (c *Client) CreateOrder(ctx context.Context, req CreateOrderRequest) (*OrderPreview, error)
```

### `GetOrderPreview`

Retrieves the current state of an order by its ID.

```go
func (c *Client) GetOrderPreview(ctx context.Context, orderID string) (*OrderPreview, error)
```

### `GetOrderList`

Returns a paginated list of orders sorted by creation time (ascending).

```go
func (c *Client) GetOrderList(ctx context.Context, offset int64, count int32) ([]OrderPreview, error)
```

### `GetOrderAmount`

Returns the total count of all orders in the store.

```go
func (c *Client) GetOrderAmount(ctx context.Context) (int64, error)
```

### `VerifyWebhook`

Verifies the HMAC-SHA256 signature of an incoming webhook.

```go
func (c *Client) VerifyWebhook(httpMethod, uriPath, timestamp string, body []byte, signature string) error
```

### `VerifyAndParseWebhook`

Verifies the webhook signature and parses the events into a slice of `WebhookEvent`.

```go
func (c *Client) VerifyAndParseWebhook(httpMethod, uriPath, timestamp string, body []byte, signature string) ([]WebhookEvent, error)
```

## Types

The SDK defines several types to represent data structures used by the Wallet Pay API.

### `MoneyAmount`

Represents a monetary amount with a currency code.

```go
type MoneyAmount struct {
    CurrencyCode string `json:"currencyCode"`
    Amount       string `json:"amount"`
}
```

### `CreateOrderRequest`

The payload for creating a new order.

```go
type CreateOrderRequest struct {
    Amount                 MoneyAmount `json:"amount"`
    Description            string      `json:"description"`
    ExternalID             string      `json:"externalId"`
    TimeoutSeconds         int64       `json:"timeoutSeconds"`
    CustomerTelegramUserID int64       `json:"customerTelegramUserId"`
    AutoConversionCurrency string      `json:"autoConversionCurrency,omitempty"`
    ReturnURL              string      `json:"returnUrl,omitempty"`
    FailReturnURL          string      `json:"failReturnUrl,omitempty"`
    CustomData             string      `json:"customData,omitempty"`
}
```

### `OrderStatus`

Represents the status of an order.

```go
type OrderStatus string

const (
    OrderStatusActive    OrderStatus = "ACTIVE"
    OrderStatusExpired   OrderStatus = "EXPIRED"
    OrderStatusPaid      OrderStatus = "PAID"
    OrderStatusCancelled OrderStatus = "CANCELLED"
)
```

### `OrderPreview`

Contains the details of an order.

```go
type OrderPreview struct {
    ID                     int64       `json:"id"`
    Status                 OrderStatus `json:"status"`
    Number                 string      `json:"number"`
    Amount                 MoneyAmount `json:"amount"`
    AutoConversionCurrency string      `json:"autoConversionCurrency,omitempty"`
    CreatedDateTime        time.Time   `json:"createdDateTime"`
    ExpirationDateTime     time.Time   `json:"expirationDateTime"`
    CompletedDateTime      *time.Time  `json:"completedDateTime,omitempty"`
    DirectPayLink          string      `json:"directPayLink"`
    PayLink                string      `json:"payLink,omitempty"` // Deprecated: Use DirectPayLink instead
}
```

### `WebhookEventType`

Represents the type of a webhook event.

```go
type WebhookEventType string

const (
    WebhookEventOrderPaid   WebhookEventType = "ORDER_PAID"
    WebhookEventOrderFailed WebhookEventType = "ORDER_FAILED"
)
```

### `WebhookEvent`

A single event delivered by Wallet Pay.

```go
type WebhookEvent struct {
    EventDateTime time.Time        `json:"eventDateTime"`
    EventID       int64            `json:"eventId"`
    Type          WebhookEventType `json:"type"`
    Payload       WebhookPayload   `json:"payload"`
}
```

### `WebhookPayload`

Contains the order data from a webhook event.

```go
type WebhookPayload struct {
    ID                     int64           `json:"id"`
    Number                 string          `json:"number"`
    CustomData             string          `json:"customData,omitempty"`
    ExternalID             string          `json:"externalId"`
    OrderAmount            MoneyAmount     `json:"orderAmount"`
    SelectedPaymentOption  *PaymentOption  `json:"selectedPaymentOption,omitempty"`
    OrderCompletedDateTime *time.Time      `json:"orderCompletedDateTime,omitempty"`
    Status                 *OrderStatus    `json:"status,omitempty"`
}
```

### `PaymentOption`

Describes how the payer chose to pay.

```go
type PaymentOption struct {
    Amount       MoneyAmount `json:"amount"`
    AmountFee    MoneyAmount `json:"amountFee"`
    AmountNet    MoneyAmount `json:"amountNet"`
    ExchangeRate string      `json:"exchangeRate"`
}
```

## Middleware

The `middleware` package provides functions for integrating webhook handling with popular web frameworks.

### `WalletPayWebhookHandler`

Wraps an `http.HandlerFunc` with Wallet Pay webhook signature verification.

```go
func WalletPayWebhookHandler(client *walletpay.Client, handler func(w http.ResponseWriter, r *http.Request, events []walletpay.WebhookEvent)) http.HandlerFunc
```

### `GinWebhookMiddleware`

Creates a Gin middleware for Wallet Pay webhook verification.

```go
func GinWebhookMiddleware(client *walletpay.Client) gin.HandlerFunc
```

### `EchoWebhookMiddleware`

Creates an Echo middleware for Wallet Pay webhook verification.

```go
func EchoWebhookMiddleware(client *walletpay.Client) echo.MiddlewareFunc
```
