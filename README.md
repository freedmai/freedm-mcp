# Freedm Bill Payment — MCP Server for Claude

Pay any Indian utility bill directly inside Claude conversations.

## Overview

Freedm Bill Payment is a remote MCP connector that lets Claude users pay utility bills via BBPS (Bharat Bill Payment System). Users authenticate with OTP, browse bill categories, select a biller, fetch their outstanding bill, and complete payment — all without leaving the chat.

## Server URL

```
https://api.freedm.ai/mcp/claude
```

**Transport:** Streamable HTTP (MCP 2025-03-26)

## Supported Categories

- ⚡ Electricity
- 🔥 Gas
- 🚗 FASTag
- 🛡️ Insurance
- 🏦 Loan Repayment
- 💳 Credit Card
- 🎓 Education Fees

Hundreds of billers available across India.

## Payment Methods

- **UPI Apps** — Google Pay, PhonePe, Paytm, BHIM
- **UPI QR Code** — Scan with any UPI app
- **Cards** — Debit/Credit card with 3D Secure (via Cashfree)

## Tools

| Tool | Description |
|------|-------------|
| `send_otp` | Send OTP to user's mobile number for authentication |
| `verify_otp` | Verify OTP and get access token |
| `get_biller_categories` | List all supported bill categories |
| `get_billers` | List billers for a selected category |
| `get_biller_info` | Get required input fields for a biller |
| `get_category_saved_bills` | Get previously paid bills for quick repay |
| `fetch_bill` | Fetch outstanding bill amount and due date |
| `initiate_payment` | Create payment session with UPI links |
| `payment_status` | Check if payment succeeded, failed, or pending |
| `get_invoice` | Download BBPS payment receipt |

## Flow

1. **Login** — User provides mobile number → OTP sent → verified
2. **Browse** — Show bill categories → select biller → enter account details
3. **Fetch Bill** — Get outstanding amount, due date, customer name
4. **Pay** — UPI (GPay, PhonePe, Paytm, BHIM) or Card payment
5. **Confirm** — Check payment status → download BBPS invoice

## Authentication

No OAuth required. Users authenticate within the conversation via one-time OTP sent to their Indian mobile number.

## Requirements

- Active Indian mobile number to receive OTP
- Available to users in India

## Documentation

[API Documentation](https://api.freedm.ai/mcp/claude/docs)

## Security

- All endpoints served over HTTPS
- OTP-based authentication (no passwords)
- Payment processing by Cashfree (PCI-DSS compliant)
- Card details never touch the AI model
- BBPS-compliant transaction receipts

## Support

- **Email:** support@freedm.ai
- **Privacy Policy:** https://freedm.ai/privacy-policy
- **Terms of Service:** https://freedm.ai/terms-of-use

## License

Proprietary — © 2026 Freedm AI
