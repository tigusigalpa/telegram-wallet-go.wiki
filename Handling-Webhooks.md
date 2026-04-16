When a payment succeeds or fails, Wallet Pay will notify your server via a webhook. The `telegram-wallet-go` SDK provides robust tools to securely verify and parse these incoming events.

## Setting Up Webhooks

Before you can receive webhooks, you must configure your server and Wallet Pay store settings.

### Step 1: Configure Your URL

In your Wallet Pay store settings, set the webhook URL to your server's endpoint (e.g., `https://yourdomain.com/webhook/walletpay`).

**Important Considerations:**

*   **HTTPS is Mandatory:** Your endpoint must use HTTPS with a valid SSL certificate (e.g., Let's Encrypt). Self-signed certificates will not be accepted.
*   **Acknowledge Receipt:** Always return an HTTP `200 OK` status code to confirm receipt of the webhook.

### Step 2: Allowlist Wallet Pay IPs

If your server is behind a firewall, you must allow incoming traffic from the following Wallet Pay IP addresses:

*   `188.42.38.156`
*   `172.255.249.124`

## Verifying Webhook Signatures

Wallet Pay secures webhooks using HMAC-SHA256 signatures. The SDK handles this verification process for you.

### `VerifyWebhook`

The `VerifyWebhook` method verifies the signature of an incoming webhook.

```go
package main

import (
    "fmt"
    "io"
    "log"
    "net/http"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    http.HandleFunc("/webhook/walletpay", func(w http.ResponseWriter, r *http.Request) {
        timestamp := r.Header.Get("WalletPay-Timestamp")
        signature := r.Header.Get("WalletPay-Signature")

        body, err := io.ReadAll(r.Body)
        if err != nil {
            http.Error(w, "cannot read body", http.StatusBadRequest)
            return
        }

        err = client.VerifyWebhook(r.Method, r.URL.Path, timestamp, body, signature)
        if err != nil {
            http.Error(w, "invalid signature", http.StatusUnauthorized)
            return
        }

        // Signature is valid, proceed to parse the payload
        fmt.Println("Webhook signature verified successfully!")
        w.WriteHeader(http.StatusOK)
    })

    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

## Parsing Webhook Events

Once the signature is verified, you can parse the JSON payload into a slice of `WebhookEvent` objects.

### `VerifyAndParseWebhook`

The `VerifyAndParseWebhook` method combines signature verification and payload parsing into a single step.

```go
package main

import (
    "fmt"
    "io"
    "log"
    "net/http"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    http.HandleFunc("/webhook/walletpay", func(w http.ResponseWriter, r *http.Request) {
        timestamp := r.Header.Get("WalletPay-Timestamp")
        signature := r.Header.Get("WalletPay-Signature")

        body, err := io.ReadAll(r.Body)
        if err != nil {
            http.Error(w, "cannot read body", http.StatusBadRequest)
            return
        }

        events, err := client.VerifyAndParseWebhook(r.Method, r.URL.Path, timestamp, body, signature)
        if err != nil {
            http.Error(w, "invalid signature or payload", http.StatusUnauthorized)
            return
        }

        for _, event := range events {
            if event.Type == walletpay.WebhookEventOrderPaid {
                fmt.Printf("Order %d paid: %s\n", event.Payload.ID, event.Payload.ExternalID)
            }
        }

        w.WriteHeader(http.StatusOK)
    })

    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

## Handling Duplicate Webhooks

Wallet Pay may send the same webhook multiple times due to network issues. It is crucial to implement idempotency to avoid processing the same event twice.

### Using `EventID`

Each webhook event includes a unique `EventID`. You should store processed `EventID`s in a database or cache (e.g., Redis) and check if an event has already been processed before executing your business logic.

```go
var processedEvents sync.Map // Example using sync.Map for simplicity

func handleWebhook(events []walletpay.WebhookEvent) {
    for _, event := range events {
        eventKey := fmt.Sprintf("webhook:%d", event.EventID)
        
        if _, exists := processedEvents.LoadOrStore(eventKey, true); exists {
            continue // Already processed
        }
        
        // Process the event
        processPayment(event)
    }
}
```

## Next Steps

To simplify webhook handling, the SDK provides middleware for popular Go web frameworks. Proceed to the [Framework Integration](Framework-Integration) guide to learn how to use these middleware components.
