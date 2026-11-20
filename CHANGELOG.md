# Changelog

## 1.12.0

This release includes the following:
 - Adds `failureDetail` to `Payout` (payouts and account payouts), with a `code` and a `description` explaining why the payout failed or was returned
 - Deprecates `failureReason` on `Payout`. Use `failureDetail` instead
 - Adds `fee` to `Payout`, the fee charged for the payout. Absent when the payout has no fee
 - Adds `reversalDetail` to `Payout`, with `payoutReversed` (whether the payout's funds were returned to the balance) and `feeReversed` (whether the fee was refunded; absent when the payout has no fee)

## 1.11.0

This release includes the following:
 - Adds `default` to `PayoutMethod`, `CreatePayoutMethodRequest` and `UpdatePayoutMethodRequest`, for nominating the payout method that funds are automatically converted into. Only `True` is accepted; nominating a different payout method replaces the existing default
 - Adds `triggerType` (`Manual` or `Automatic`) to `Conversion`, to distinguish conversions created automatically by Ryft from those requested manually. `reason` and `createdBy` are absent for automatic conversions

## 1.10.0

This release includes the following:
 - Adds `AuthenticationParametersRequest`, for sending the result of 3DS performed with your own 3DS server (MPI), or the cryptogram of a wallet network token. `eci` is required with card details or a stored card and optional with `walletNetworkToken`
 - Adds `authenticationParameters` to `AttemptPaymentSessionRequest` (secret API key only), for sending your own 3DS result
 - Adds `authenticationParameters` to `CreatePaymentSessionRequest`, for sending the cryptogram of `attemptPayment.walletNetworkToken`
 - Adds `WalletNetworkTokenRequest` and `walletNetworkToken` to `AttemptPaymentSessionRequest` and `CreatePaymentSessionAttemptPaymentRequest`, for sending an Apple Pay or Google Pay network token you have decrypted yourself, with the cryptogram in `authenticationParameters`
 - `CreatePaymentSessionAttemptPaymentRequest.paymentMethod` is now optional, as `attemptPayment` takes one of `paymentMethod` or `walletNetworkToken`

## 1.9.0

This release includes the following:
 - Adds `verification` to `PayoutMethod`, exposing the payee verification status, `nameOnAccount`, and `rejectionReason`
 - Adds missing `status` and `invalidReason` fields to `PayoutMethod`

## 1.8.0

This release includes the following:
 - Adds `policy` to `ThreeDsSettingsRequest` and `ThreeDsSettings`, for the payment session `paymentSettings.threeDs.policy` field

## 1.7.0

This release includes the following:
 - Adds `startsAfter` to `platform_fees.list`, for paging platform fees
 - Adds `ascending`, `limit` and `startsAfter` to `platform_fees.get_refunds`
 - Adds `paginationToken` to the `PlatformFees` and `PlatformFeeRefunds` models

## 1.6.0

This release includes the following:
 - Adds support for the Conversions API via `ryft.conversions` - create, get, list, and get_rate

## 1.5.0

This release includes the following:
 - Adds support for payment session 3DS configuration via `paymentSettings.threeDs`
 - Adds missing phone number field to ShippingDetails

## 1.4.0

This release includes the following:
 - The PaymentSession response now includes Card BIN data where applicable

## 1.3.1

This release includes the following:
 - Fixes an issue whereby the API key detection was selecting the wrong environment

## 1.3.0

This release includes the following:
 - Backwards compatibility with Python 3.7 and 3.8

## 1.2.0

This release includes the following:
 - the SDK now supports the new /in-person API resources
 - fixes an incorrect field name within the CreatePaymentSessionRequest type

## 1.1.0

This release includes the following:
- cvc can now be optional for MOTO payments

## 1.0.0

Initial Release!
