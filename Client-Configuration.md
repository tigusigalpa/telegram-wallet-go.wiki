The `telegram-wallet-go` SDK provides a flexible configuration system using functional options. This allows you to customize the behavior of the `walletpay.Client` to suit your specific needs.

## Default Configuration

By default, the client is configured with sensible defaults that work for most use cases:

*   **Base URL:** `https://pay.wallet.tg`
*   **Timeout:** 30 seconds
*   **HTTP Client:** The standard `http.Client`

## Customizing the Client

You can override these defaults by passing functional options to the `walletpay.NewClient` function.

### Example Configuration

Here is an example demonstrating how to configure a custom base URL, timeout, and HTTP client.

```go
package main

import (
    "net/http"
    "time"

    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    // Initialize the client with custom options
    client := walletpay.NewClient(
        "YOUR_STORE_API_KEY",
        walletpay.WithBaseURL("https://pay.wallet.tg"),
        walletpay.WithTimeout(60 * time.Second),
        walletpay.WithHTTPClient(&http.Client{
            Timeout: 90 * time.Second,
            Transport: &http.Transport{
                MaxIdleConns:        100,
                MaxIdleConnsPerHost: 10,
            },
        }),
    )
    
    // The client is now configured with your custom settings
}
```

## Available Options

The following functional options are available for configuring the client:

| Option | Description | Default Value |
| :--- | :--- | :--- |
| `WithBaseURL(url string)` | Sets a custom base URL for the API endpoints. | `https://pay.wallet.tg` |
| `WithTimeout(d time.Duration)` | Sets the timeout for the HTTP client. | `30s` |
| `WithHTTPClient(hc *http.Client)` | Replaces the default HTTP client with a custom instance. | Standard `http.Client` |

### When to Use Custom Options

*   **`WithBaseURL`**: Useful if Wallet Pay introduces a staging or testing environment with a different URL.
*   **`WithTimeout`**: Increase the timeout if your server experiences high latency or if you are making requests over a slow network.
*   **`WithHTTPClient`**: Essential for advanced use cases, such as configuring connection pooling, custom transports, or proxy settings.

## Next Steps

With your client configured, you can now proceed to [Managing Orders](Managing-Orders) to learn how to interact with the Wallet Pay API.
