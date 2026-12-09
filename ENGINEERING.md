# Engineering walkthrough

The root client and server coexist with a second application under `FlappyJournal/`. This walkthrough targets the root server so that the implementation and test refer to the same copy.

## Verify an incoming delivery

The Express route at `/api/webhook/sendgrid` uses multipart middleware to pass decoded form fields to [the webhook](./server/webhook-sendgrid.ts). The webhook also accepts JSON and raw multipart buffers. A valid message is saved before response generation. An unavailable response service leaves the saved message available, while an unknown sender produces no write.

With Node.js 24 or later, run both suites from the repository root:

```sh
node --test test/email-content-extractor.test.mjs test/sendgrid-webhook.test.mjs
```

The [handler tests](./test/sendgrid-webhook.test.mjs) use the real parsing and routing function with an in-memory store and conversation service. They exercise normal forms, a browser-encoded binary form, JSON, invalid and legacy inputs, failed response generation, and privacy of handler diagnostics. These checks do not require provider credentials or a database.
