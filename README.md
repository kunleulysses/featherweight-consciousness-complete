# Featherweight · application and research snapshot

This repository contains two related Featherweight trees. The root application includes a journal client and an inbound email handler. Under `FlappyJournal/`, a separate [conversation service](FlappyJournal/server/consciousness-conversations.js) calls the [unified consciousness system](FlappyJournal/server/unified-consciousness-system.js). Choose the tree you want to study before following imports.

## Trace an incoming journal email

A delivery can arrive as decoded form fields, a raw multipart message, or JSON. The root [webhook handler](server/webhook-sendgrid.ts) resolves the sender and saves a recognized user's message before asking the conversation service for a reply. If response generation fails, the inbox retains the email. The handler leaves the decision to save it as a journal entry to the user. An unknown sender creates no email record.

With Node.js 24 or later, run the following from the repository root.

```sh
node --test test/email-content-extractor.test.mjs test/sendgrid-webhook.test.mjs
```

The [handler tests](test/sendgrid-webhook.test.mjs) execute the parser and handler with an in-memory store and conversation service. They also check that handler diagnostics omit the sender, subject, and message. The [engineering walkthrough](ENGINEERING.md) explains how the Express route hands decoded form data to this handler.

The [original Featherweight overview](https://github.com/kunleulysses/featherweight-consciousness-complete/blob/4d1216c9928b840f723dee07aac6e452a3012607/README.md) records the product vision and describes earlier work on web, email, and SMS. It identifies the open-source logic as MIT and the Flappy character and plush designs as proprietary to August9teen.
