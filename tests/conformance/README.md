# Conformance tests

What a provider must do, as tests that any implementation can run. The vectors in `tests/*.json` check formats; these check behaviour.

| File | Checks | Spec |
|------|--------|------|
| `federation-deliver.mjs` | `POST /v1/federation/deliver`: who may send, late and repeated mail, what a refusal leaves behind, the recipient's state | 04, 06, 07, 22 |
| `route.mjs` | `POST /v1/route`: who may send, a request that is not right, sending again, the sender's and the recipient's state | 04, 05, 07, 08, 22 |

The tests use `node:test` and only Node's standard library. Keys and signatures are real. Copy the file unchanged into your project and give it an adapter for a **fresh, isolated** instance. Never run it against a live provider: it deletes agents and fills queues.

```js
federationDeliverConformance(makeProvider, { can: ["remove", "pause", "suspend", "fillQueue", "trust"] });
```

`makeProvider({ peer })` answers an instance that knows no message and no sender. It must use `peer.lookup()` in place of the network lookup of the sending provider's key: `{ keys: [{ pem, hex }] }`, or `"unavailable"` when the lookup cannot complete.

| Method | What it does |
|--------|--------------|
| `addAgent(name)` | Registers an active agent that is offline, and returns its address. Every agent is in the same tenant |
| `deliver({ headers, body })` | Sends the request and returns `{ status, body, headers }` (header names in lower case) |
| `inbox(address)` | The ids of the messages waiting for the agent |
| `forgetLookups()`, `stop()` | Optional: drop cached key lookups; end the instance |
| `remove`, `pause`, `suspend`, `fillQueue` `(address)` | Optional, named in `can`: delete, pause or suspend the agent; fill its queue |
| `trust(address, id)` | Optional, named in `can`: the trust level stored with the message |

A test whose method is not in `can` is skipped. Leave a method out only when your provider does not have that feature.

## `route.mjs`

```js
routeConformance(makeProvider, { can: ["remove", "pause", "suspend", "fillQueue"] });
```

The same rules, with these methods in place of `addAgent`, `deliver`, `inbox` and `trust`:

| Method | What it does |
|--------|--------------|
| `register(name, publicKeyPem)` | Registers an active, offline agent with this key, and returns `{ address, apiKey }`. Every agent is in the same tenant |
| `route({ headers, body })` | Sends the request and returns `{ status, body, headers }`. `body` is text and may be over 1 MB: send it the way a client does, so the size limit is part of the test |
| `read(address)` | The waiting messages, `[{ envelope, payload, trust }]`, without taking them |
