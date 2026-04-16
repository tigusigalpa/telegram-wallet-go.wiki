The `telegram-wallet-go` SDK provides a comprehensive set of methods for interacting with the Wallet Pay API to manage payment orders.

## Creating an Order

To initiate a payment, you must create an order. This order defines the amount, currency, and other essential details for the transaction.

### `CreateOrder`

The `CreateOrder` method creates a new payment order and returns an `OrderPreview` object containing the `DirectPayLink`.

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    order, err := client.CreateOrder(context.Background(), walletpay.CreateOrderRequest{
        Amount: walletpay.MoneyAmount{
            CurrencyCode: "USD",
            Amount:       "9.99",
        },
        Description:            "Premium subscription for 1 month",
        ExternalID:             "ORDER-12345",
        TimeoutSeconds:         3600,
        CustomerTelegramUserID: 123456789,
        AutoConversionCurrency: "USDT",
        ReturnURL:              "https://t.me/YourBot/YourApp",
        CustomData:             `{"user_id":42}`,
    })
    
    if err != nil {
        log.Fatalf("Failed to create order: %v", err)
    }

    fmt.Println("Payment URL:", order.DirectPayLink)
}
```

### Order Request Fields

The `CreateOrderRequest` struct contains the following fields:

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `Amount` | `MoneyAmount` | Yes | The amount to charge (e.g., `{"USD", "9.99"}`). |
| `Description` | `string` | Yes | A short description shown to the user (5-100 characters). |
| `ExternalID` | `string` | Yes | Your internal order ID. This acts as an idempotency key. |
| `TimeoutSeconds` | `int64` | Yes | The duration the order remains valid (between 30 seconds and 10 days). |
| `CustomerTelegramUserID` | `int64` | Yes | The Telegram ID of the user who is allowed to pay. |
| `AutoConversionCurrency` | `string` | No | The cryptocurrency you wish to receive (TON, USDT, BTC, NOT). A 1% fee applies. |
| `ReturnURL` | `string` | No | The URL where the user is redirected after a successful payment. |
| `FailReturnURL` | `string` | No | The URL where the user is redirected if the payment fails. |
| `CustomData` | `string` | No | Any metadata you want returned in the webhook (e.g., JSON string). |

## Retrieving an Order

You can retrieve the current state of an order by its ID.

### `GetOrderPreview`

The `GetOrderPreview` method retrieves the details of an order.

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    // Replace "ORDER_ID" with the actual order ID
    order, err := client.GetOrderPreview(context.Background(), "ORDER_ID")
    
    if err != nil {
        log.Fatalf("Failed to retrieve order: %v", err)
    }

    fmt.Printf("Order Status: %s\n", order.Status)
}
```

## Listing Orders

You can retrieve a paginated list of orders sorted by creation time (ascending).

### `GetOrderList`

The `GetOrderList` method returns a slice of `OrderPreview` objects.

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    // Retrieve the first 10 orders
    orders, err := client.GetOrderList(context.Background(), 0, 10)
    
    if err != nil {
        log.Fatalf("Failed to retrieve order list: %v", err)
    }

    for _, order := range orders {
        fmt.Printf("Order ID: %d, Status: %s\n", order.ID, order.Status)
    }
}
```

## Getting the Total Order Amount

You can retrieve the total count of all orders in your store.

### `GetOrderAmount`

The `GetOrderAmount` method returns the total number of orders.

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    count, err := client.GetOrderAmount(context.Background())
    
    if err != nil {
        log.Fatalf("Failed to retrieve order amount: %v", err)
    }

    fmt.Printf("Total Orders: %d\n", count)
}
```

## Order Lifecycle

Orders transition through the following states:

| Status | Description |
| :--- | :--- |
| `ACTIVE` | The order is waiting for payment. |
| `PAID` | The payment has been received successfully. |
| `EXPIRED` | The time limit for the order has run out. |
| `CANCELLED` | The user or the system cancelled the order. |

## Next Steps

Once an order is created, you must handle the webhook notifications sent by Wallet Pay. Proceed to the [Handling Webhooks](Handling-Webhooks) guide to learn how to securely process these events.
