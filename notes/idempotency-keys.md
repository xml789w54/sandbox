# Idempotency Keys

Quick notes for API design.

- Client generates a UUID per request.
- Send it in the `Idempotency-Key` header.
- Server stores the key with the original response.
- Reusing the same key returns the stored response.
- A different key means a new operation.
- Keep keys for at least 24 hours.
- Never reuse keys across users.

Useful for payment endpoints and other non-idempotent operations.
