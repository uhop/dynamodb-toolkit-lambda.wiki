# Body reading

The adapter reads JSON bodies from Lambda events with a single-pass size guard plus base64 decoding. No streams — Lambda delivers the body as an already-buffered string.

## The flow

```
event.body == null | '' ?
├─ Yes → return null
└─ No ─┐
       ▼
event.isBase64Encoded ?
├─ Yes → base64-decode → byte length > maxBodyBytes ? → 413
│                        ↓
│                        UTF-8 decode → text
├─ No  → utf-8 byte length > maxBodyBytes ? → 413
│                        ↓
│                        text = body
▼
text empty? → return null
text non-empty?
├─ JSON.parse OK → return value
└─ JSON.parse throws → 400 BadJsonBody
```

Source: [`src/read-lambda-body.js`](https://github.com/uhop/dynamodb-toolkit-lambda/blob/master/src/read-lambda-body.js).

## Why no streaming?

The fetch adapter uses a `Content-Length` fast-path plus a mid-stream byte counter. Lambda doesn't need either — bodies are already fully materialized strings by the time the handler runs, so a single length check before `JSON.parse` is enough. The reader is much simpler and does less memory shuffling.

Lambda's own platform caps (6 MB for API Gateway HTTP / Function URL; 10 MB for API Gateway REST in sync mode; 1 MB default for ALB) backstop the adapter's `maxBodyBytes` — over-cap requests never reach the handler at all, they get rejected at the trigger with an AWS-specific error.

## Default cap

```js
const handler = createLambdaAdapter(planets);  // 1 MiB by default
```

`maxBodyBytes` defaults to `1048576` — matches the bundled `node:http` handler plus the koa / express / fetch adapters. Override per adapter:

```js
// Low-power device endpoint — cap at 64 KiB
createLambdaAdapter(planets, {maxBodyBytes: 64 * 1024});

// Dedicated bulk-load — allow up to the trigger's cap
createLambdaAdapter(bulk, {maxBodyBytes: 5 * 1024 * 1024});
```

`maxBodyBytes` is a **tenant-level** cap on top of the platform cap. Keep it ≤ the trigger's cap so the adapter's structured 413 response fires before AWS's raw platform error. See the [trigger cap table in Options](Options).

## Base64 bodies

Lambda base64-encodes bodies in several situations:

- **API Gateway REST v1** with "Use Lambda Proxy Integration" + binary media types matching the request's Content-Type.
- **API Gateway HTTP v2** always delivers bodies as strings; binary-typed payloads are base64-wrapped with `event.isBase64Encoded: true`.
- **Function URL** same as HTTP v2.
- **ALB** depends on the target group's "binary media types" config; default is always base64 for non-text.

The reader handles this transparently — decode once, then check bytes vs. the cap. Cap is enforced on **decoded** bytes, so a 5 MB JSON body sent as 6.7 MB of base64 correctly fires a 413 set at 5 MB.

For the local-debug bridges, the same rule applies: `createNodeListener` / `createFetchBridge` decide whether to base64-wrap based on the request's `Content-Type` (text-ish → string, binary → base64). See [Local debug bridges](Local-debug-bridges).

## Error responses

| Condition                              | Status | `code`            |
| -------------------------------------- | ------ | ----------------- |
| Decoded body exceeds `maxBodyBytes`    | `413`  | `PayloadTooLarge` |
| Body is not valid JSON                 | `400`  | `BadJsonBody`     |
| `PUT /-load` body is not an array      | `400`  | `BadLoadBody`     |

Body is `null` for requests with no payload (empty body on POST, or GET-shaped requests).

## Using the helper directly

`src/read-lambda-body.js` is exported as a sub-export if you need cap-enforced JSON reading in other handlers:

```js
import {readJsonBody} from 'dynamodb-toolkit-lambda/read-lambda-body.js';

const body = readJsonBody(event.body, event.isBase64Encoded, 1024 * 1024);
// body: parsed JSON, or null for empty body
// throws: {status:413,code:'PayloadTooLarge'} or {status:400,code:'BadJsonBody'}
```

It's synchronous — Lambda bodies don't need an `await`. Normally you won't need this; the adapter handles it internally.

## Per-adapter body caps

When one Lambda mounts multiple adapters and you want different caps per route prefix, pass `maxBodyBytes` per instance. Each adapter holds its own cap; they don't share state:

```js
const planets = createLambdaAdapter(planetsAdapter, {mountPath: '/planets', maxBodyBytes: 256 * 1024});
const bulk    = createLambdaAdapter(bulkAdapter,    {mountPath: '/bulk',    maxBodyBytes: 5 * 1024 * 1024});

// Dispatch yourself based on event path:
export const handler = async (event, context) => {
  const path = event.rawPath ?? event.path ?? '';
  if (path.startsWith('/planets')) return planets(event, context);
  if (path.startsWith('/bulk'))    return bulk(event, context);
  return {statusCode: 404, body: ''};
};
```

## Bodies on non-body routes

`GET /` and `DELETE /` don't read the body. `DELETE /-by-names` reads the body only when `?names=` is absent. All other body-capable routes always read. The adapter's dispatch logic decides whether to call `readJsonBody` based on the route; unused body bytes stay in the event object until the invocation ends.

This matters for cold-start billing more than for memory: a 5 MB event delivered to a `GET /` route still counts against the Lambda's event size limit, even though the handler never reads the body.

## Interaction with host body parsers

None. Unlike the express adapter, Lambda has no body-parser middleware to defer to — the event is the full payload. The adapter always reads from `event.body` directly.

If you wrap the handler (e.g. a custom middleware layer) and that wrapper consumes the event before delegating, pass the original `event` through — the body field is a plain string, so no "stream consumed" hazards exist the way they do with Fetch's `Request.body`.
