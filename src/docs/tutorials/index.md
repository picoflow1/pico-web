---
title: Choose a track
eyebrow: Tutorials
lede: Seven source-backed flow tracks and overviews, each grounded in a flow that actually ships in the demo application. Start with BasicFlow.
source: pico-demo/src/myflow
---

The flow tracks follow the NestJS demo in `pico-demo/src/myflow`. The parallel approval lesson uses a separate fixture from the core runtime tests.

There are seven flows represented here. They overlap deliberately — each
one is a complete workflow, not a fragment — but each was written to make a different
set of framework features unavoidable.

## Checkpoints and approvals

- [Inspect and resume a checkpoint](/docs/tutorials/basic-flow/checkpoints/) with BasicFlow and SQLite.
- [Wait for a supervisor decision](/docs/tutorials/support-flow/external-approval/) with the SupportFlow refund demo and an HTTP callback.
- [Resume a worker inside parallel Steps](/docs/tutorials/runtime/parallel-approvals/) and join its result with completed siblings.

## The seven flows

<div class="cards cards--tracks">
	<a class="card" href="/docs/tutorials/basic-flow/">
		<span class="card__title"><span class="card__title-main">BasicFlow</span><span class="card__title-sub">the complete tour</span></span>
		<span class="card__body">Fourteen registered steps covering tools, MCP, logic steps, structured output, nested execution, memory namespaces, and batch mode. Nineteen lessons.</span>
	</a>
	<a class="card" href="/docs/tutorials/hotel-flow/">
		<span class="card__title"><span class="card__title-main">HotelFlow</span><span class="card__title-sub">multi-turn assistant</span></span>
		<span class="card__body">A search, compare, and book workflow. Large prompt files, your own backend behind a tool, memory compaction, and answering without an LLM call.</span>
	</a>
	<a class="card" href="/docs/tutorials/decision-hotel-flow/">
		<span class="card__title"><span class="card__title-main">DecisionHotelFlow</span><span class="card__title-sub">typed Gemini decisions</span></span>
		<span class="card__body">A routed hotel journey with three DecisionSteps for typed intent, readiness, and grounding decisions; deterministic validation, search, fallbacks, and booking remain in code.</span>
	</a>
	<a class="card" href="/docs/tutorials/invoice-flow/">
		<span class="card__title"><span class="card__title-main">InvoiceFlow</span><span class="card__title-sub">one-shot extraction</span></span>
		<span class="card__body">No conversation to speak of. Attach a PDF or PNG, extract typed JSON, return it with a content type, and fan the same job out over a list of files.</span>
	</a>
	<a class="card" href="/docs/tutorials/support-flow/">
		<span class="card__title"><span class="card__title-main">SupportFlow</span><span class="card__title-sub">guided support case</span></span>
		<span class="card__body">Verify an order, route returns or billing, apply policy in deterministic steps, obtain customer confirmation or opt in to external supervisor review, and close the case with a durable recap.</span>
	</a>
	<a class="card" href="/docs/tutorials/home-insurance-flow/">
		<span class="card__title"><span class="card__title-main">HomeInsuranceQuoteFlow</span><span class="card__title-sub">regulated quote journey</span></span>
		<span class="card__body">A twenty-turn intake, correction, deterministic rating, exact comparison, re-rating, option selection, and consent workflow.</span>
	</a>
	<a class="card" href="/docs/tutorials/employee-benefits-flow/">
		<span class="card__title"><span class="card__title-main">EmployeeBenefitsFlow</span><span class="card__title-sub">guided benefits enrollment</span></span>
		<span class="card__body">A twenty-two-turn eligibility, household, plan comparison, account-limit, ancillary-benefit, beneficiary, review, and enrollment workflow, with seven implementation lessons.</span>
	</a>
</div>

## What each track demonstrates

| Feature | BasicFlow | HotelFlow | Decision hotel | InvoiceFlow | SupportFlow | Home insurance | Employee benefits |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Zod tool definitions and `@Tool` handlers | yes | yes | yes | yes | yes | yes | yes |
| `DecisionStep` with typed Gemini questions | no | no | yes | no | no | no | no |
| Multi-tool batching with `@Tools([...])` | yes | no | no | no | no | no | no |
| MCP-backed application operation | yes | yes | yes | no | no | no | no |
| `LogicStep` (no model call) | yes | no | yes | no | yes | yes | yes |
| Structured output via `structOutputSchema()` | yes | no | no | no | no | no | no |
| Nested execution: `runStep()` / `runSteps()` | yes | no | no | no | no | no | no |
| Memory compaction and summarisation | no | yes | no | no | yes | yes | yes |
| Exact responses with no second model call | no | yes | yes | yes | no | yes | yes |
| Multimodal file uploads | no | no | no | yes | no | no | no |
| Batch mode via `spawnSteps()` + `concurrentSteps()` | yes | no | no | yes | no | no | no |
| Per-step model or decision overrides | yes | yes | no | yes | yes | no | no |
| Named memory namespaces | yes | yes | yes | yes | yes | yes | yes |
| Custom session restoration | no | no | no | no | yes | yes | yes |

## Which one first

Read **BasicFlow** first, even if your production workflow looks more like HotelFlow.
BasicFlow is the only track that exercises the whole `Step` contract, and the later
tracks assume you already know what `go()`, `stay()`, `saveState()`, and a memory
namespace are. The BasicFlow track spends its first six lessons on exactly those
fundamentals and only then moves into composition.

BasicFlow is also a slightly artificial flow. It asks for the weather in two cities,
then your favourite colour, then your name, then your date of birth, then your
address. No product would be shaped that way. It is shaped that way so that every
lesson has a step that isolates one framework idea, and so the end-to-end test can
walk a single deterministic eight-turn path through all of it.

<div class="callout callout--note"><span class="callout__title">Note</span><p>The demo application registers all seven tutorial flows in one NestJS module and serves them from one endpoint, <code>POST /ai/run</code>. The <code>flowName</code> field in the request body selects which flow a session belongs to. A session is bound to exactly one flow for its lifetime.</p></div>

## One application-owned database setup

All seven flows use the `FlowEngine` configured in
[pico-demo's `app.module.ts`](https://github.com/picoflowio/pico-demo/blob/main/src/app.module.ts).
The application supplies `configManager: config` and inline `sessionClients`
factories alongside flow, model, and decision-provider registration. It reads
`MONGODB_URL` or Cosmos endpoint/credentials and constructs the corresponding
SDK client. Only the factory selected by `SESSION_STORE` runs.

The flow classes own their business state and restore policies. Keep database
authentication, TLS options, and client lifecycle in the application bootstrap.
Start with [the BasicFlow bootstrap lesson](/docs/tutorials/basic-flow/bootstrapping/#registering-the-engine),
then use [the persistence guide](/docs/guides/persistence/#application-owned-database-initialization)
for Cosmos keys, service principals, default Azure credentials, and cleanup.

## Running the code alongside the lessons

Every lesson names the demo file it quotes, in the `source` line under the page
title. Open that file while you read. Two commands cover most of what you need:

```bash
npm run start:dev
npm run test:basic-flow
```

The first starts the NestJS application on port 8000. The second replays the
scenario in `test/basic-flow/basic-flow.scenario.json` through the real HTTP
controller and asserts both the assistant's wording and the persisted step cursor
after every turn.

## Next

Start with the [BasicFlow track overview](/docs/tutorials/basic-flow/), which maps all
fourteen steps before the first lesson. For a regulated money boundary, continue to
the [HomeInsuranceQuoteFlow overview](/docs/tutorials/home-insurance-flow/).
For a wider enrollment journey with several deterministic policy boundaries, continue to
the [EmployeeBenefitsFlow overview](/docs/tutorials/employee-benefits-flow/).
