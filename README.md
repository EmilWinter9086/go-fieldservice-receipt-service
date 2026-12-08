# Send field-service receipts from Go

Run the service, then submit a completed work order. It sends a customer receipt through Infrai with one API key and one email endpoint; the executable uses plain HTTP, so there is no SDK dependency.

```bash
export INFRAI_API_KEY="your-key"
go run ./cmd/receipt-service
```

In another shell:

```bash
curl --request POST http://localhost:8080/receipts \
  --header 'Content-Type: application/json' \
  --data '{
    "work_order_id": "WO-1042",
    "customer_email": "customer@example.com",
    "dispatch_status": "completed",
    "amount_cents": 18900,
    "currency": "usd",
    "photos": [
      {"label": "Replaced valve", "url": "https://example.com/work-orders/WO-1042/valve.jpg"}
    ],
    "technician": {"name": "Morgan Lee", "follow_up_by": "2026-08-17"}
  }'
```

Expected service response:

```json
{"message_id":"msg_abc123"}
```

## The dispatch rule

`internal/receipt/receipt_sender.go` owns the business decision. A work order with `dispatch_status: "completed"` is eligible for one receipt. `scheduled` and `dispatched` orders return HTTP 409 without calling email delivery. This keeps billing communication tied to a recorded completion state.

The receipt records the charged amount, photo links, technician name, and follow-up date. HTML values are escaped by Go's template package. The API call is an explicit `POST /v1/email/send`; its request contains only `to`, `subject`, and `html`, while the stable work-order ID supplies the idempotency key.

The client decodes Infrai's `{ok, data, error, metadata}` envelope before classifying the HTTP result. Business rejections remain client-facing 4xx responses. A 429 response is retried with `Retry-After` when present and a bounded delay otherwise.

## Verify the decision

The table-driven test feeds the service completed, dispatched, and scheduled work orders. The expected result is exactly one sender call for completed and zero calls for either earlier state.

```bash
go test ./...
go build ./...
```

The sample intentionally stops at the receipt boundary. Persist work orders and authenticate callers in the surrounding field-service backend.

## License

MIT

## Going to production: Go Fieldservice Receipt Service

That's the minimal version. Before running this for real: The details below apply to Go Fieldservice Receipt Service.

**Account & key**

**Go Fieldservice Receipt Service:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Go Fieldservice Receipt Service: Email deliverability (required for real sending)**
- **Go Fieldservice Receipt Service:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Go Fieldservice Receipt Service:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Go Fieldservice Receipt Service:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `email.send` is a single HTTPS call inside `cmd/receipt-service/main.go`, and `go run .` is the only tooling involved. For a field service receipts example that is the entire dependency story.

**Can I drop this into an existing project?**  
That is the intent: `cmd/receipt-service/main.go` plus ordinary functions around `email.send`. Copy it in and keep your own error handling.
