The `telegram-wallet-go` SDK provides middleware components to simplify webhook handling for popular Go web frameworks. These middleware functions automatically verify the HMAC-SHA256 signature and parse the incoming JSON payload into a slice of `WebhookEvent` objects.

## Standard Library (`net/http`)

The `middleware` package includes a handler function for the standard `net/http` library.

### `WalletPayWebhookHandler`

The `WalletPayWebhookHandler` wraps an `http.HandlerFunc` with Wallet Pay webhook signature verification. On success, it parses the events and passes them to the provided handler function.

```go
package main

import (
    "log"
    "net/http"

    "github.com/tigusigalpa/telegram-wallet-go"
    "github.com/tigusigalpa/telegram-wallet-go/middleware"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    http.HandleFunc("/webhook/walletpay", middleware.WalletPayWebhookHandler(
        client,
        func(w http.ResponseWriter, r *http.Request, events []walletpay.WebhookEvent) {
            for _, event := range events {
                if event.Type == walletpay.WebhookEventOrderPaid {
                    log.Printf("Order %d paid: %s", event.Payload.ID, event.Payload.ExternalID)
                }
            }
            w.WriteHeader(http.StatusOK)
            w.Write([]byte("OK"))
        },
    ))

    log.Println("Webhook server running on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

## Gin Framework

To use the Gin middleware, you must build your application with the `gin` build tag.

### `GinWebhookMiddleware`

The `GinWebhookMiddleware` creates a Gin middleware for Wallet Pay webhook verification. It stores the parsed events in the Gin context under the key `walletpay_events`.

```go
//go:build gin
// +build gin

package main

import (
    "log"

    "github.com/gin-gonic/gin"
    "github.com/tigusigalpa/telegram-wallet-go"
    "github.com/tigusigalpa/telegram-wallet-go/middleware"
)

func main() {
    router := gin.Default()
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    router.POST("/webhook/walletpay", middleware.GinWebhookMiddleware(client), func(c *gin.Context) {
        events, _ := c.Get("walletpay_events")
        webhookEvents := events.([]walletpay.WebhookEvent)

        for _, event := range webhookEvents {
            if event.Type == walletpay.WebhookEventOrderPaid {
                log.Printf("Order %d paid: %s", event.Payload.ID, event.Payload.ExternalID)
            }
        }

        c.String(200, "OK")
    })

    log.Println("Webhook server running on :8080")
    log.Fatal(router.Run(":8080"))
}
```

## Echo Framework

To use the Echo middleware, you must build your application with the `echo` build tag.

### `EchoWebhookMiddleware`

The `EchoWebhookMiddleware` creates an Echo middleware for Wallet Pay webhook verification. It stores the parsed events in the Echo context under the key `walletpay_events`.

```go
//go:build echo
// +build echo

package main

import (
    "log"

    "github.com/labstack/echo/v4"
    "github.com/tigusigalpa/telegram-wallet-go"
    "github.com/tigusigalpa/telegram-wallet-go/middleware"
)

func main() {
    e := echo.New()
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    e.POST("/webhook/walletpay", handleWebhook, middleware.EchoWebhookMiddleware(client))

    log.Println("Webhook server running on :8080")
    log.Fatal(e.Start(":8080"))
}

func handleWebhook(c echo.Context) error {
    events := c.Get("walletpay_events").([]walletpay.WebhookEvent)

    for _, event := range events {
        if event.Type == walletpay.WebhookEventOrderPaid {
            log.Printf("Order %d paid: %s", event.Payload.ID, event.Payload.ExternalID)
        }
    }

    return c.String(200, "OK")
}
```

## Next Steps

With your webhook handling integrated into your framework, you can now proceed to [Error Handling](Error-Handling) to learn how to manage API errors effectively.
