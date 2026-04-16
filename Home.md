# Welcome to the telegram-wallet-go Wiki

**telegram-wallet-go** is a lightweight, zero-dependency Go SDK designed to seamlessly integrate Telegram Wallet Pay into your Telegram bots. This SDK allows you to accept cryptocurrency payments (TON, USDT, BTC, NOT) directly within Telegram with minimal setup and maximum security.

## Why Choose telegram-wallet-go?

Building a Telegram bot that accepts crypto payments shouldn't be complicated. This SDK handles the heavy lifting, allowing you to focus on your core product features.

*   **Rapid Integration:** A simple, clean API that feels natural to Go developers, enabling you to get started in minutes.
*   **Robust Security:** Built-in webhook signature verification using HMAC-SHA256 ensures that all payment notifications are authentic and secure.
*   **Framework Agnostic:** Native middleware support for standard `net/http`, as well as popular frameworks like Gin and Echo.
*   **Zero Dependencies:** The core client relies solely on the Go standard library, keeping your project bloat-free.
*   **Production Ready:** Comprehensive test coverage and strongly typed error handling provide reliability for enterprise applications.

## Key Features

*   Create and manage payment orders.
*   Retrieve order previews and paginated order lists.
*   Calculate total order amounts.
*   Securely verify and parse incoming webhooks.
*   Support for multiple fiat pricing currencies (USD, EUR) and crypto receiving currencies (TON, USDT, BTC, NOT).

## Getting Started

To begin using the SDK, check out the [Installation & Setup](Installation-&-Setup) guide. For a quick overview of how to create your first order, visit the [Quick Start](Quick-Start) page.

## Documentation Index

Navigate through the wiki to find detailed information on specific topics:

1.  **[Installation & Setup](Installation-&-Setup):** Learn how to install the SDK and configure it for your project.
2.  **[Quick Start](Quick-Start):** A rapid guide to creating your first payment order.
3.  **[Client Configuration](Client-Configuration):** Discover how to customize the HTTP client, timeouts, and base URLs.
4.  **[Managing Orders](Managing-Orders):** Detailed instructions on creating, retrieving, and listing orders.
5.  **[Handling Webhooks](Handling-Webhooks):** Learn how to securely receive and process payment notifications.
6.  **[Framework Integration](Framework-Integration):** Guides for using the SDK with `net/http`, Gin, and Echo.
7.  **[Error Handling](Error-Handling):** Understand the typed errors provided by the SDK for robust application logic.
8.  **[API Reference](API-Reference):** A comprehensive list of all available methods and types.

## Support and Contributions

If you encounter any issues or have suggestions for improvements, please open an issue on the [GitHub repository](https://github.com/tigusigalpa/telegram-wallet-go/issues). Contributions via pull requests are always welcome!
