# Payment failure checklist

[Tiếng Việt](./payment-failures.md)

Copy this sheet per run. Record the version, environment, date and reviewer. Check an item after saving the evidence.

- [ ] Use a sandbox with synthetic orders. Record order ID, attempt ID, idempotency key and provider reference.
- [ ] Send identical concurrent requests with one key. Verify one financial effect for that operation.
- [ ] Reuse a key with a different amount. Verify a conflict and no change to the original transaction.
- [ ] Drop the reply after provider acceptance. Keep an unknown state and reconcile by reference before attempting another charge.
- [ ] Replay duplicate and out-of-order webhooks. Compare order state, ledger, refunds and provider statement.
- [ ] Retry after key expiry. Document escalation for unresolved discrepancies.

## Result

- Evidence ___
- Remaining risk ___
- Next action ___ · Owner ___ · Due ___
