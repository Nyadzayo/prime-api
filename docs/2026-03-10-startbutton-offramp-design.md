# StartButton Offramp Service Design

## Overview

Standalone `startbutton/` Django app providing offramp (withdrawal) functionality via the StartButton payment API. Users can withdraw funds from their app wallets to bank accounts (ZAR) or mobile money (GHS, KES, UGX, RWF, TZS, XOF, ZMW) across 8 African corridors.

## Context

**Current onramps:** Peach Payments (ZAR), VALR/Remittance (stablecoins), Choice Bank (multi-currency).

**Gap:** No unified offramp service for cross-border withdrawals. StartButton fills this with ZAR bank transfer and 7-currency mobile money support.

**Provider:** StartButton API (`startbutton@2026-03-10`, 71% coverage via Payrail knowledge pack).

## Architecture

### App: `startbutton/`

New standalone Django app following existing project conventions (one app per feature). Does not extend or modify existing onramp apps.

### Dependencies

| App | Usage |
|-----|-------|
| `hello/` | User wallets, balance debit/refund via `select_for_update()` |
| `fx/` | Currency conversion rates |
| `apis/` | Auth, permissions, token validation |

### External Integration

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/transaction/transfer` | POST | Initiate payout |
| `/transaction/status/{reference}` | GET | Poll transfer status |
| `/wallet` | GET | Check merchant wallet balances |

### Webhooks (inbound from StartButton)

| Event | Action |
|-------|--------|
| `transfer.successful` | Mark COMPLETED |
| `transfer.failed` | Mark FAILED, refund wallet |
| `transfer.reversed` | Mark REVERSED, refund wallet |

## Wallet Resolution

The platform has three distinct wallet systems. The `source_wallet_type` field on Withdrawal maps to a specific model and debit/refund strategy:

| `source_wallet_type` | Model | App | Currencies | Resolution |
|----------------------|-------|-----|------------|------------|
| `choice_bank` | `UserWallet` | `hello/` | KES, USD, EUR, GBP, CNY, ZAR | `UserWallet.objects.select_for_update().get(user=user)` |
| `peach_zar` | `ZarUserWallet` | `peachpayments/` | ZAR | `ZarUserWallet.objects.select_for_update().get(user=user)` |
| `valr_usdt` | `SubaccountWallet` | `remittance/` | USDT | `SubaccountWallet.objects.select_for_update().get(user=user, currency='USDT')` |
| `valr_usdc` | `SubaccountWallet` | `remittance/` | USDC | `SubaccountWallet.objects.select_for_update().get(user=user, currency='USDC')` |

A `WalletService` in `startbutton/services.py` abstracts debit/refund across these models:

```python
class WalletService:
    def debit(self, user, wallet_type: str, amount: Decimal, currency: str) -> None:
        """Debit the resolved wallet atomically. Raises InsufficientBalance."""

    def refund(self, user, wallet_type: str, amount: Decimal, currency: str) -> None:
        """Refund the resolved wallet atomically. Used on failure/rejection/reversal."""
```

Both methods operate within the caller's `transaction.atomic()` block. The wallet row is locked via `select_for_update()` and balance updated via `F()` expressions.

### Eligible source wallets per corridor

Not all wallet types are valid sources for all corridors. If the source and target currencies differ, conversion happens via `fx/` before the payout.

| Corridor currency | Eligible source wallets |
|-------------------|------------------------|
| ZAR | `peach_zar`, `choice_bank` (ZAR), `valr_usdt`, `valr_usdc` |
| KES | `choice_bank` (KES), `valr_usdt`, `valr_usdc` |
| GHS, UGX, RWF, TZS, XOF, ZMW | `valr_usdt`, `valr_usdc`, `choice_bank` (USD) |

## User Eligibility

Users must have `registration_level >= LEVEL_5` (fully approved) to use offramp services. This is validated on every withdrawal request. Per-corridor or per-amount compliance requirements may be added later as Corridor model fields.

## Data Models

### Corridor

Defines an available withdrawal route.

| Field | Type | Purpose |
|-------|------|---------|
| `currency` | CharField | Target currency (ZAR, KES, GHS, UGX, RWF, TZS, XOF, ZMW) |
| `delivery_method` | CharField | `bank_transfer` or `mobile_money` |
| `country_code` | CharField(2) | ISO country code |
| `is_active` | BooleanField | Admin toggle |
| `min_amount` | DecimalField | Minimum withdrawal in target currency |
| `max_amount` | DecimalField | Maximum withdrawal in target currency |
| `auto_approval_limit` | DecimalField | Below = auto-process, above = admin review |
| `supported_mnos` | JSONField | For mobile money: list of MNOs |
| `supported_banks` | JSONField | For bank transfer: list of bank codes |

### CorridorFee

Configurable fees per corridor. One-to-one with Corridor (each corridor has exactly one active fee configuration).

| Field | Type | Purpose |
|-------|------|---------|
| `corridor` | ForeignKey(Corridor) | Which corridor |
| `flat_fee` | DecimalField | Fixed fee in corridor currency |
| `percentage_fee` | DecimalField | Percentage of amount |
| `min_fee` | DecimalField | Minimum total fee |
| `max_fee` | DecimalField | Maximum total fee (cap) |

### Recipient

Saved withdrawal destinations with nicknames for reuse.

| Field | Type | Purpose |
|-------|------|---------|
| `user` | ForeignKey(User) | Owner |
| `nickname` | CharField | User-friendly label |
| `corridor` | ForeignKey(Corridor) | Which corridor |
| `account_name` | CharField | Recipient name |
| `bank_code` | CharField (nullable) | For bank transfers |
| `account_number` | CharField (nullable) | For bank transfers |
| `mno` | CharField (nullable) | Mobile network operator |
| `msisdn` | CharField (nullable) | Phone number (E.164 format, validated per corridor country) |
| `country_code` | CharField(2) | ISO country code of recipient (required for XOF multi-country corridors) |
| `is_active` | BooleanField | Soft delete |

### Withdrawal

Tracks each withdrawal request through its lifecycle.

| Field | Type | Purpose |
|-------|------|---------|
| `user` | ForeignKey(User) | Requester |
| `recipient` | ForeignKey(Recipient) | Destination |
| `source_wallet_type` | CharField | Wallet debited. Values: `choice_bank`, `peach_zar`, `valr_usdt`, `valr_usdc` (see Wallet Resolution) |
| `source_amount` | DecimalField | Amount debited |
| `source_currency` | CharField | Currency debited |
| `target_amount` | DecimalField | Amount to deliver |
| `target_currency` | CharField | Corridor currency |
| `fee_amount` | DecimalField | Fee charged |
| `exchange_rate` | DecimalField | FX rate used (1.0 if same currency) |
| `status` | CharField | pending, approved, processing, completed, failed, reversed, rejected |
| `requires_approval` | BooleanField | Whether admin approval needed |
| `approved_by` | ForeignKey(User, nullable) | Admin who approved |
| `startbutton_reference` | CharField(unique) | Reference sent to StartButton. Generated as `f"PCF{uuid4().hex}"` (35 chars, alphanumeric) |
| `startbutton_status` | CharField(nullable) | Raw status from API |
| `failure_reason` | TextField(nullable) | Error details |
| `api_attempt_count` | IntegerField(default=0) | Number of times API call was attempted |
| `last_api_error` | TextField(nullable) | Last API error message (for retry logic) |
| `idempotency_key` | UUIDField(unique) | Prevent duplicate submissions |
| `created_at` | DateTimeField | Auto |
| `updated_at` | DateTimeField | Auto |

### MerchantWalletBalance

Tracks StartButton merchant wallet balances per currency.

| Field | Type | Purpose |
|-------|------|---------|
| `currency` | CharField(unique) | Currency code |
| `balance` | DecimalField | Last known balance |
| `alert_threshold` | DecimalField | Admin-configurable low balance alert threshold |
| `last_synced_at` | DateTimeField | Last sync time |

## Withdrawal Flow

### State Machine

```
PENDING → CANCELLED (user cancels, refund)
PENDING → REJECTED (admin rejects, refund)
PENDING → [auto/manual check] → APPROVED
APPROVED → SUBMITTING (API call in progress)
SUBMITTING → PROCESSING (API accepted, awaiting webhook)
SUBMITTING → APPROVED (API call failed, increment api_attempt_count, retry later)
PROCESSING → COMPLETED (transfer.successful webhook)
PROCESSING → FAILED (transfer.failed webhook, refund)
PROCESSING → REVERSED (transfer.reversed webhook, refund)
APPROVED → FAILED (max retries exceeded, refund)
```

### Step-by-Step

1. User selects source wallet + saved recipient + enters amount
2. System fetches corridor config, calculates fee + exchange rate (via fx/), returns preview
3. User confirms; system validates: balance sufficient, corridor active, within limits, user is LEVEL_5
4. **ATOMIC:** `transaction.atomic()` + `select_for_update()` → debit source wallet (amount + fee) via `WalletService.debit()` → create Withdrawal(status=pending)
5. Check `auto_approval_limit`: below = auto-approve, above = queue for admin
6. On approval: status → APPROVED, enqueue `process_approved_withdrawal` via Redis (django_rq)
7. Background task: status → SUBMITTING, generate reference (`f"PCF{uuid4().hex}"`), `POST /transaction/transfer`
8. API success: status → PROCESSING, await webhook
9. API failure: status → APPROVED, increment `api_attempt_count`, store `last_api_error`. If `api_attempt_count >= 3`: status → FAILED, refund via `WalletService.refund()`
10. Webhook resolves outcome (within `transaction.atomic()` + `select_for_update()` on Withdrawal):
    - `transfer.successful` → COMPLETED (only if current status is PROCESSING)
    - `transfer.failed` → FAILED + refund wallet atomically (only if PROCESSING)
    - `transfer.reversed` → REVERSED + refund wallet atomically (only if COMPLETED or PROCESSING)
11. Background task polls stuck PROCESSING withdrawals (>30 min) via `GET /transaction/status/{ref}`

## API Endpoints

### User-facing

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/startbutton/corridors/` | List active corridors with fees, limits, MNOs/banks |
| POST | `/api/startbutton/withdraw/preview/` | Fee + exchange rate preview |
| POST | `/api/startbutton/withdraw/` | Submit withdrawal |
| GET | `/api/startbutton/withdrawals/` | Withdrawal history |
| GET | `/api/startbutton/withdrawals/{id}/` | Single withdrawal detail |
| GET | `/api/startbutton/recipients/` | List saved recipients |
| POST | `/api/startbutton/recipients/` | Create recipient |
| PATCH | `/api/startbutton/recipients/{id}/` | Update recipient |
| DELETE | `/api/startbutton/recipients/{id}/` | Soft-delete recipient |
| POST | `/api/startbutton/withdrawals/{id}/cancel/` | Cancel PENDING withdrawal + refund |

All list endpoints use `PageNumberPagination` with `page_size=20`. Withdrawals are filterable by `status`, `corridor`, and `date_range`. Recipients are filterable by `corridor`.

### Admin

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/startbutton/admin/pending/` | Withdrawals awaiting approval |
| POST | `/api/startbutton/admin/approve/{id}/` | Approve withdrawal |
| POST | `/api/startbutton/admin/reject/{id}/` | Reject + refund |
| GET | `/api/startbutton/admin/merchant-wallets/` | View merchant wallet balances |

### Webhook

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/startbutton/webhook/` | Receive StartButton callbacks |

## Webhook Security

Webhook authenticity is verified before processing:

1. StartButton signs webhooks with HMAC-SHA256 using the `STARTBUTTON_WEBHOOK_SECRET`
2. Signature is sent in the `X-Startbutton-Signature` header (VERIFY against actual StartButton docs)
3. Verification: compute `HMAC-SHA256(webhook_secret, raw_request_body)` and compare to header value
4. Reject with HTTP 401 if signature is invalid
5. Log raw webhook payload to an audit table before processing
6. All webhook processing happens within `transaction.atomic()` + `select_for_update()` on the Withdrawal record to prevent race conditions between concurrent webhooks or polling tasks

## Error Handling and Financial Safety

### Pre-debit model
Debit wallet before calling StartButton via `WalletService.debit()`. Refund atomically via `WalletService.refund()` on any failure. Matches existing Peach Payments pattern.

### Atomic operations
- `transaction.atomic()` + `select_for_update()` on all wallet operations
- `F()` expressions for balance updates
- Lock wallets in consistent ID order
- Webhook handlers lock the Withdrawal row via `select_for_update()` and check current status before transitioning, preventing double-refund from concurrent `transfer.failed` + `transfer.reversed` webhooks

### Idempotency
- `idempotency_key` (UUID) prevents duplicate frontend submissions
- `startbutton_reference` prevents duplicate transfers at StartButton (HTTP 409)
- DB record created before external API call
- Webhooks are idempotent: only transition if current status allows it (e.g., only refund if status is PROCESSING)

### Validation
- Amount within corridor min/max
- Sufficient balance for amount + fee (checked via `WalletService`)
- Corridor is active
- Recipient belongs to user and matches corridor
- User `registration_level >= LEVEL_5`
- MSISDN validated as E.164 format matching corridor country
- Rate limit: 10/min per user on financial endpoints

### Failure recovery
- **API call fails (network/timeout):** Status returns to APPROVED, `api_attempt_count` incremented, `last_api_error` stored. `retry_failed_api_calls` task retries up to 3 times. After 3 failures: status → FAILED, wallet refunded.
- **Webhook missed:** `poll_stuck_withdrawals` catches PROCESSING withdrawals older than 30 min via `GET /transaction/status/{ref}`
- **INSUFFICIENT_FUNDS (merchant):** Refund user wallet, alert admin to top up merchant wallet
- **DAILY_LIMIT_EXCEEDED:** Refund user wallet, alert admin
- **Double-spend:** `select_for_update()` on wallet row prevents concurrent debits

### Merchant wallet monitoring
- Sync balances every 15 min via `GET /wallet`
- Alert admin when balance drops below `MerchantWalletBalance.alert_threshold`
- Block corridor if merchant wallet balance is insufficient for the requested amount

## Background Tasks

All tasks are enqueued via Redis (django_rq) and processed by `python manage.py worker`. If the worker is down, the `poll_stuck_withdrawals` task (scheduled via cron or management command) picks up orphaned APPROVED records on next run.

| Task | Trigger | Purpose |
|------|---------|---------|
| `process_approved_withdrawal` | Enqueued on approval (auto or admin) | Set SUBMITTING, call StartButton API, transition to PROCESSING or back to APPROVED |
| `poll_stuck_withdrawals` | Cron every 30 min | Poll `GET /transaction/status/{ref}` for PROCESSING > 30 min |
| `sync_merchant_wallets` | Cron every 15 min | Fetch `GET /wallet`, update MerchantWalletBalance, alert if below threshold |
| `retry_failed_api_calls` | Cron every 10 min | Retry APPROVED withdrawals where `api_attempt_count > 0 AND < 3` |

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `STARTBUTTON_SECRET_KEY` | API authentication (SECRET_KEY from Dashboard Settings) |
| `STARTBUTTON_BASE_URL` | Base URL (sandbox vs production) |
| `STARTBUTTON_WEBHOOK_SECRET` | Webhook HMAC-SHA256 signature verification |

Note: Low balance thresholds are stored on `MerchantWalletBalance.alert_threshold` (admin-editable via Django admin, no redeployment needed).

## Supported Corridors

| Currency | Country | Delivery Method |
|----------|---------|-----------------|
| ZAR | South Africa | Bank transfer |
| GHS | Ghana | Mobile money |
| KES | Kenya | Mobile money |
| UGX | Uganda | Mobile money |
| RWF | Rwanda | Mobile money |
| TZS | Tanzania | Mobile money |
| XOF | Senegal (SN) | Mobile money |
| XOF | Ivory Coast (CI) | Mobile money |
| XOF | Mali (ML) | Mobile money |
| XOF | Burkina Faso (BF) | Mobile money |
| XOF | Togo (TG) | Mobile money |
| XOF | Benin (BJ) | Mobile money |
| XOF | Niger (NE) | Mobile money |
| XOF | Guinea-Bissau (GW) | Mobile money |
| ZMW | Zambia | Mobile money |

## Decisions Log

| Decision | Choice | Rationale |
|----------|--------|-----------|
| App name | `startbutton/` | Clear provider identification |
| Architecture | Standalone app | Follows project convention, avoids polluting onramp apps |
| Source wallet | User chooses | Flexibility across wallet types |
| Merchant wallet | Pre-funded per currency | Separation of internal debit and external payout |
| Conversion | Internal via fx/ app | Convert before payout from matching currency merchant wallet |
| Approval | Auto below threshold, manual above | Balance of speed and risk management |
| Fees | Configurable per corridor | Full flexibility for different markets |
| Recipients | Save and reuse with nicknames | User convenience |
| Scope | Full service (bank + mobile money) | Build complete from day one |
