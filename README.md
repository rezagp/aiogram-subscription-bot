<img src="images/nova.png" width="82" alt="Nova Academy open book and star">

# Nova Academy · Telegram subscription bot

A Persian-language demo for communities that sell time-limited access. Members can compare plans, try checkout and renew inside Telegram. Prospective clients can review the same journey from an isolated administrator account.

**[Open the live Telegram demo](https://t.me/RezaGp_NovaAcademy_Bot)**

![English preview of the plan picker, discounted checkout and admin dashboard](images/menus.png)

*English rendering of the demo menus and sample sales data. The live Telegram interface and sales chart are in Persian.*

## Try a purchase

1. Open the bot and press Start. Tap the first button on the reply keyboard to browse plans. The interface uses Persian, Jalali dates and prices in tomans.
   The keyboard stays available across sections. Nested menus include a single Back button that returns to the previous screen, preserving list pages and filters.
2. Select a plan. Apply `NOVA10` for 10% off or try `VIP` for 25% off on an unpaid invoice.
3. Choose simulated success. Review the receipt and remaining days in the membership panel.
4. Renew before expiration to see unused time carry over. Try a failed payment to verify the expiration date stays unchanged.

No real payment is collected. Do not send a bank receipt or personal information. Joining the private test channel is optional and creates a real Telegram membership. Use the invitation from your subscription panel with the same Telegram account.

## Explore the admin trial

The portfolio owner can provide a single-use invitation. After the welcome message, a short guide includes a shortcut to the admin panel. You can reopen it from the reply keyboard. Each reviewer receives a separate sandbox. The owner can also assign their own sample requests to one active reviewer for a two-account demonstration. The demo starts with 150 fictional customers, four plans, 250 orders and 15 support tickets.

| Scenario | What to try |
| --- | --- |
| Manual payment | Submit a sample receipt as a member, switch to admin, then approve or reject it. |
| Membership | Search for a member, grant extra days, change a plan or cancel access. |
| Customer support | Open a ticket, reply as the administrator and close the conversation. |
| Campaigns | Create a coupon with a usage cap using a field-by-field editor. Preview a message for active or expired members. |
| Renewals | Advance the demo clock without extending the real invitation lifetime. |
| Reports | Review weekly sales and reset the sandbox to its starting state. |

[View the sample sales chart](images/sales.png) · [Read the architecture notes](architecture.md)

## Technology

Python, aiogram, PostgreSQL, SQLAlchemy, Redis, APScheduler and Docker Compose. This public showcase contains documentation and demo artwork. The implementation is maintained in a private repository.
