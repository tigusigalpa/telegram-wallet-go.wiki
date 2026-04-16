This guide will walk you through the process of installing the `telegram-wallet-go` SDK and setting up your development environment.

## Prerequisites

Before you begin, ensure that you have the following installed:

*   **Go:** Version 1.21 or higher is required to use this SDK.

## Installing the SDK

To add the SDK to your Go project, run the following command in your terminal:

```bash
go get github.com/tigusigalpa/telegram-wallet-go
```

This command will download the core client and its dependencies.

## Initializing the Client

Once installed, you can import the package and initialize the client. You will need your **Store API Key** from the Wallet Pay merchant dashboard.

```go
package main

import (
    "github.com/tigusigalpa/telegram-wallet-go"
)

func main() {
    // Replace "YOUR_STORE_API_KEY" with your actual API key
    client := walletpay.NewClient("YOUR_STORE_API_KEY")
    
    // The client is now ready to use!
}
```

## Framework-Specific Installation

If you are using a web framework like Gin or Echo, you may want to utilize the provided middleware.

### Gin Framework

To use the Gin middleware, you must build your application with the `gin` build tag.

```bash
# Install Gin
go get -u github.com/gin-gonic/gin

# Build your application with the gin tag
go build -tags gin ./...
```

### Echo Framework

To use the Echo middleware, you must build your application with the `echo` build tag.

```bash
# Install Echo
go get -u github.com/labstack/echo/v4

# Build your application with the echo tag
go build -tags echo ./...
```

## Next Steps

Now that you have the SDK installed and the client initialized, you are ready to start creating payment orders. Proceed to the [Quick Start](Quick-Start) guide to learn how to generate your first payment link.
