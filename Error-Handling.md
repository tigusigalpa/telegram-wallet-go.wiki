The `telegram-wallet-go` SDK provides strongly typed errors to help you handle different failure scenarios gracefully. By checking the type of error returned by the API methods, you can implement robust retry logic or provide informative feedback to your users.

## Error Types

The SDK defines several custom error types that correspond to common HTTP status codes returned by the Wallet Pay API.

### `RequestError` (400 Bad Request)

This error indicates that the request was malformed or contained invalid parameters.

```go
type RequestError struct {
    Code       int
    Message    string
    StatusCode int
}
```

### `AuthError` (401 Unauthorized)

This error occurs when the provided API key is invalid or missing.

```go
type AuthError struct {
    Message    string
    StatusCode int
}
```

### `NotFoundError` (404 Not Found)

This error is returned when the requested resource (e.g., an order ID) could not be found.

```go
type NotFoundError struct {
    Message    string
    StatusCode int
}
```

### `RateLimitError` (429 Too Many Requests)

This error indicates that you have exceeded the API rate limits. You should implement exponential backoff and retry the request later.

```go
type RateLimitError struct {
    Message    string
    StatusCode int
}
```

### `ServerError` (500 Internal Server Error)

This error signifies an unexpected issue on the Wallet Pay server side.

```go
type ServerError struct {
    Message    string
    StatusCode int
}
```

### `APIError` (Generic API Error)

This error acts as a fallback for any other API errors that do not match the specific types above.

```go
type APIError struct {
    Message    string
    StatusCode int
}
```

## Handling Errors

You can use Go's `errors.As` function to check the specific type of error returned by an API method.

### Example: Handling Rate Limits

Here is an example demonstrating how to handle a `RateLimitError` when creating an order.

```go
package main

import (
    "context"
    "errors"
    "fmt"
    "log"
    "time"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    // Attempt to create an order
    order, err := client.CreateOrder(context.Background(), walletpay.CreateOrderRequest{
        // ... order details ...
    })

    if err != nil {
        var rateLimitErr *walletpay.RateLimitError
        if errors.As(err, &rateLimitErr) {
            // Handle rate limit error
            fmt.Printf("Rate limit exceeded: %s. Retrying in 5 seconds...\n", rateLimitErr.Message)
            time.Sleep(5 * time.Second)
            // Retry logic here...
        } else {
            // Handle other errors
            log.Fatalf("Failed to create order: %v", err)
        }
    }

    fmt.Println("Payment URL:", order.DirectPayLink)
}
```

## Webhook Signature Errors

When verifying webhooks, the SDK may return a specific error if the signature is invalid.

### `ErrInvalidSignature`

This error is returned by `VerifyWebhook` and `VerifyAndParseWebhook` when the HMAC-SHA256 signature verification fails.

```go
var ErrInvalidSignature = errors.New("walletpay: invalid webhook signature")
```

You can check for this error using `errors.Is`:

```go
if errors.Is(err, walletpay.ErrInvalidSignature) {
    // Handle invalid signature
    http.Error(w, "invalid signature", http.StatusUnauthorized)
    return
}
```

## Next Steps

With a solid understanding of error handling, you can now explore the complete [API Reference](API-Reference) to discover all available methods and types.
