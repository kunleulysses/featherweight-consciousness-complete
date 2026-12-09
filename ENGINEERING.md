# Engineering walkthrough

The root client and server coexist with a second application under `FlappyJournal/`. This walkthrough targets the root server so that the implementation and test refer to the same copy.

## Read an incoming reply

[EmailContentExtractor](./server/email-content-extractor.ts) turns multipart form fields into a sender, subject, reply body, and optional thread reference. The first example supplies a display name and email address. A second example omits the sender field and supplies the sender in the envelope. The tests assert the returned values and check that message fields stay out of parser diagnostics.

With Node.js 24 or later, run this from the repository root:

```sh
node --test test/email-content-extractor.test.mjs
```

The [two examples](./test/email-content-extractor.test.mjs) use synthetic messages and run offline with Node’s built-in test runner. They exercise the extraction boundary. A full delivery test would also need to observe an inbound provider event, persisted message and downstream reply.
