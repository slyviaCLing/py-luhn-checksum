# Luhn checksum validate/generate

```
luhn.py
```
When a shopper mistypes a card number at checkout, you want to catch it locally before hitting the payment gateway. This utility handles both generating and verifying check digits for cards and internal order IDs. The real gotcha is that developers often write separate logic for creation and validation. That leads to mismatched math when a digit shifts. Keep it unified.

We rely entirely on the standard Python library. You do not need to install external packages or connect to a third-party service. Just run the test suite next to the implementation to see the exact math.