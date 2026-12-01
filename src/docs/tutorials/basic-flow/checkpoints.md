---
title: 19. Inspect and resume a checkpoint
eyebrow: BasicFlow tutorial
lede: Save execution history, inspect a turn, and fork an earlier point into an isolated session.
source: pico-demo/src/myflow/basic-flow/basic-flow.ts, pico-demo/src/controllers/ai-controller.ts, pico-demo/test/regression/basic-flow-parallel.spec.ts
---

The session document holds the current Step, business state, and conversation memory. With checkpointing enabled, PicoFlow also saves execution snapshots at boundaries such as turn start, Step transitions, and turn end. Each checkpoint has an ID, a parent reference, and metadata that identifies the boundary. Use the session for the next ordinary chat turn and checkpoint history to inspect or revisit an earlier point.

## Enable checkpointing in BasicFlow

Open `src/myflow/basic-flow/basic-flow.ts` in the demo and set `enabled: true` in its existing `configCheckpointing()` override.

```ts
protected override configCheckpointing() {
  return {
    enabled: true,
    durability: "sync" as const,
    saveSessionOnRootJoin: true,
  };
}
```

`sync` waits for the checkpoint write at the boundary. For a restart exercise, run the demo with a persistent store. This example puts the session and checkpoint tables in the same SQLite file.

```sh
SESSION_STORE=SQLITE SQLITE_PATH=./ignore/basic-flow-checkpoints.sqlite npm run start:dev
```

## Inspect a saved turn

Make a BasicFlow request following [Your first request](/docs/get-started/first-request/). Copy the session ID from the response and list its checkpoints.

```sh
curl -fsS 'http://localhost:8000/ai/checkpoints?limit=10' \
  -H 'CHAT_SESSION_ID: <session-id>'
```

Read `metadata.source` and `metadata.stepId` to find the boundary you need. Inspect a specific ID with `GET /ai/checkpoints/<checkpoint-id>` and the same session header. The response includes the saved session and any pending writes associated with that checkpoint.

## Fork an earlier point

Fork into a new session so you can compare the two runs independently.

```sh
curl -fsS -X POST 'http://localhost:8000/ai/checkpoints/<checkpoint-id>/fork' \
  -H 'CHAT_SESSION_ID: <session-id>' \
  -H 'Content-Type: application/json' \
  -d '{"newSession":true}'
```

Use the returned session ID in a subsequent `POST /ai/run` request. Try replay with fixture data and test integrations. Executing from an earlier checkpoint can call models or external tools again, and restoring PicoFlow state leaves any external actions already taken in place.

Next: [External supervisor approval](/docs/tutorials/support-flow/external-approval/) and [Approval inside parallel Steps](/docs/tutorials/runtime/parallel-approvals/).
