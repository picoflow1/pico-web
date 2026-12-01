---
title: 9. External supervisor approval
eyebrow: SupportFlow tutorial
lede: Park a refund for human review and continue the same session when the review system calls back.
source: pico-demo/src/myflow/support-flow/external-refund-review-step.ts, pico-demo/src/controllers/ai-controller.ts, pico-demo/scripts/mock-refund-review.mjs, pico-demo/test/unit/external-refund-review.spec.ts
---

The [customer confirmation lesson](/docs/tutorials/support-flow/approval-holds/) covers a customer accepting a quote in chat. This lesson hands a review-required refund to a separate supervisor. Set `PICO_DEMO_APPROVAL_REVIEW_URL` to opt in to the external review path.

## Follow the ticket

1. `AdjudicateStep` computes the refund. `ExternalRefundReviewStep` returns `requestApproval()` with the exact quote and an absolute deadline.
2. PicoFlow saves the ticket, Step state, and unique `approvalId` in the live session before calling `onApprovalRequested()`. The demo hook posts the ticket to a mock review worker. A production application supplies its own reviewer or queue integration.
3. Chat requests using the same session ID return `approval_pending` while the reviewer decides.
4. The reviewer submits the decision to `POST /ai/approval`. PicoFlow matches the flow, session, and ticket, then delivers the saved quote and decision to `onApprovalResolved()`.

For this top-level approval, a persistent `SessionStore` keeps the ticket available across restarts. Checkpoint history is optional. The demo sets a three-day approval deadline independently of the ordinary chat idle timeout.

## Try it with the mock review worker

From the demo checkout, start the worker in one terminal.

```sh
node scripts/mock-refund-review.mjs
```

In a second terminal, start the configured demo.

```sh
PICO_DEMO_APPROVAL_REVIEW_URL=http://127.0.0.1:8011/requests \
SESSION_STORE=SQLITE SQLITE_PATH=./ignore/support-approval.sqlite npm run start:dev
```

In `SupportFlow`, verify fixture order `NW-100412` and ask to return line `L1` because it is too large. The mock worker writes the ticket under `ignore/refund-reviews`. Send another chat message with the same `CHAT_SESSION_ID` to see the waiting response. Copy the two IDs from the ticket and submit a decision.

```sh
curl -fsS http://localhost:8000/ai/approval \
  -H 'Content-Type: application/json' \
  -d '{
    "flowName": "SupportFlow",
    "sessionId": "<sessionId from the ticket>",
    "approval": {
      "approvalId": "<approvalId from the ticket>",
      "decision": { "outcome": "approved" }
    }
  }'
```

The demo records a simulated refund. You can also submit `rejected` or `cancelled`. Submitting the same decision again returns the saved result. A conflicting decision returns HTTP 409. The next chat request or matching callback checks the deadline on that session. Once the ticket expires, chat can report `expired` and a late callback returns HTTP 409. The local demo endpoint accepts requests without credentials. Authenticate and authorize reviewers in your production application. Use the approval ID as the idempotency key for a real external refund.

Next: [Approval inside parallel Steps](/docs/tutorials/runtime/parallel-approvals/).
