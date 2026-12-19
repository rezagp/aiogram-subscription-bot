# How the demo works

Telegram sends private messages and button presses to a Python service using long polling. The same bot serves three roles.

| Role | Scope |
| --- | --- |
| Member | Own checkout, subscription, transaction history and support thread |
| Trial administrator | Sample customers, configuration and simulated events within one workspace |
| Owner | Time-limited invitations, revocation, usage summaries and channel mode |

## Isolation

The first account to redeem a trial link claims it. Subsequent requests recheck that account's role. Each workspace has separate data in PostgreSQL. Database row policies add a second check to application scoping. Resetting sample records invalidates old menu buttons. Fake users have no Telegram destinations.

## Billing and reminders

A checkout captures the plan, duration and price. Only a successful payment can extend the expiration date. Manual receipts require a review. The reminder scheduler uses the remaining time and records the last reminder stage. Admins can simulate future dates while the invitation continues to use real time.

## Channel access

The hosted demo uses a dedicated private test channel. After a simulated purchase, a member can request access using a ten-minute invitation. The bot checks the Telegram account, the invitation and the subscription before approving the request. Memberships granted by the bot end when the subscription expires. The owner can switch to an in-chat simulation.

## Scope of the demo

The academy, receipts and sales are fictional. Broadcasts are limited to previews. The bot uses the Telegram account ID to keep the visitor's workspace separate. Trial administrators see their own sample records and any individual demo requests the owner explicitly assigns to them. Public visitor tickets and sample transfer receipts go to the owner. A reply or decision updates the original request and triggers a Telegram notification. Please use sample text in tickets.
