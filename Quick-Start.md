This guide provides a rapid introduction to creating your first payment order using the `telegram-wallet-go` SDK.

## Creating a Payment Order

To accept a payment, you must first create an order. This order defines the amount, currency, and other essential details for the transaction.

### The Code

Here is a complete example demonstrating how to initialize the client and generate a payment link.

```go
package main

import (
    "context"
    "fmt"
    "log"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    // 1. Initialize the client with your API key from Wallet Pay
    client := walletpay.NewClient("YOUR_STORE_API_KEY")

    // 2. Create a payment order
    order, err := client.CreateOrder(context.Background(), walletpay.CreateOrderRequest{
        Amount: walletpay.MoneyAmount{
            CurrencyCode: "USD",
            Amount:       "9.99",
        },
        Description:            "Premium subscription for 1 month",
        ExternalID:             "ORDER-12345",  // Your unique order ID
        TimeoutSeconds:         3600,            // 1 hour to pay
        CustomerTelegramUserID: 123456789,       // Who can pay this order
        AutoConversionCurrency: "USDT",          // Receive payment in USDT
        ReturnURL:              "https://t.me/YourBot/YourApp",
        CustomData:             `{"user_id":42}`,
    })
    
    if err != nil {
        log.Fatalf("Failed to create order: %v", err)
    }

    // 3. Send this link to your user — they'll pay right in Telegram!
    fmt.Println("Payment URL:", order.DirectPayLink)
}
```

### Understanding the Request

Let's break down the `CreateOrderRequest` fields used in the example:

*   **`Amount`**: Specifies the price in fiat currency (e.g., USD, EUR). The user will pay the equivalent in crypto.
*   **`Description`**: A short description of the purchase shown to the user (5-100 characters).
*   **`ExternalID`**: Your internal order ID. This is crucial for matching payments to your database records and acts as an idempotency key.
*   **`TimeoutSeconds`**: The duration the order remains valid (between 30 seconds and 10 days).
*   **`CustomerTelegramUserID`**: The Telegram ID of the user who is allowed to pay. This prevents link sharing.
*   **`AutoConversionCurrency`**: (Optional) The cryptocurrency you wish to receive (TON, USDT, BTC, NOT). Note that a 1% fee applies.
*   **`ReturnURL`**: (Optional) The URL where the user is redirected after a successful payment.
*   **`CustomData`**: (Optional) Any metadata you want returned in the webhook (e.g., JSON string).

## Next Steps

Once the user clicks the `DirectPayLink` and completes the payment, Wallet Pay will notify your server via a webhook. Proceed to the [Handling Webhooks](Handling-Webhooks) guide to learn how to securely process these notifications.
