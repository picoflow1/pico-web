---
title: Flow
eyebrow: Reference
lede: "The abstract Flow class: subclass hooks, the model declaration, the step registry, the restore hook, and the flow-owned data helpers that steps read through."
source: pf/src/picoflow/flow/flow.ts
---

`Flow` is the durable workflow boundary. One `Flow` subclass corresponds to one registered
name, one default model selection, one step registry, one tool registry, and exactly one
flow envelope inside a session document.

```ts
export abstract class Flow {
  static get id(): string;          // defaults to the class name
  public constructor();
  protected abstract configModel(): ModelSelection;
  protected configLlmCallPolicy(): LlmCallPolicy;
}
```

A flow instance is constructed fresh for every request and thrown away when the turn ends.
Nothing on the instance survives except what is written into the session document.

## Subclass hooks

| Hook | Default | Override when |
| --- | --- | --- |
| `configModel()` | Abstract — you must implement it | Always |
| `configLlmCallPolicy()` | `{}` — no deadline | Model invocation attempts need a Flow-wide wall-clock budget |
| `configCheckpointing()` | `{}` — inherits the engine policy | This Flow needs a checkpoint policy or durable parallel approval |
| `configDecision()` | `{}` — use DecisionStep defaults | Registered DecisionSteps need Flow-wide provider, model, timeout, or retry policy |
| `onDecisionError()` | `null` — propagate | A DecisionStep delegates terminal decision recovery to application-wide policy |
| `onLlmBlocked()` | `null` — propagate | A Step delegates a provider refusal or safety block |
| `shouldRetryLlmError()` | `undefined` — framework default | A Step delegates ordinary invocation-error retry policy |
| `onLlmError()` | `null` — propagate | A Step delegates terminal chat-model recovery |
| `init()` | No operation | Deterministic per-instance setup is needed before steps are collected |
| `defineSteps()` | `[new TerminateSessionStep(this).useMemory('temp')]` | The flow declares its own stages |
| `initialStep()` | `null` — the first step from `defineSteps()` starts the session | The initial cursor depends on runtime context |
| `defineTool()` | `[]` | Several steps share one tool definition |
| `onRestoreSessionDoc()` | Accepts only the current document version | The stored document needs migration, an idle-time reset, or another stricter policy |
| `onRestoreApprovalSessionDoc()` | Accepts only the current document version | Saved approval state needs migration before a decision can be applied |
| `spawnSteps()` | Returns `''` | `config._concurrent` should coordinate worker sessions |
| `run()` | Dispatches to `spawnSteps()` or the current step, then builds the response envelope | The whole dispatch contract intentionally differs |
| `isBatch()` | `false` | An extra pre-run session save is required |

### configModel()

```ts
protected abstract configModel(): ModelSelection;
```

Declares the flow's default provider, model, parameters, and runner retry policy, independently from step
composition. It is resolved lazily on first use, validated through `PicoModelCatalog`, and
then validated again against the registered provider adapter during bootstrap.

```ts
protected configModel() {
  return {
    provider: "openai",
    name: "gpt-4o",
    params: { temperature: 0.2 },
    retryAttempts: 3,
  } as const;
}
```

Each agent without its own `useModel(...)` override inherits this selection, including
`retryAttempts`. See
[Model catalog](/docs/reference/model-catalog/) for the typing rules.

### configCheckpointing()

```ts
protected configCheckpointing(): FlowCheckpointingOptions;
```

Set `enabled: true` to enable execution history for this Flow or `enabled: false` to opt out. `durability` accepts `sync`, `async`, or `exit`. `maxCheckpointsPerSession` limits ordinary history, and `saveSessionOnRootJoin` controls the live session save after a root parallel state publication. An explicit engine-level disable takes precedence.

Top-level approval persists through the `SessionStore`. Approval in a durable root `runSteps()` batch uses checkpointing as well. Pick persistent stores to retain both across restarts. See [BasicFlow checkpoints](/docs/tutorials/basic-flow/checkpoints/).

### configLlmCallPolicy()

```ts
protected configLlmCallPolicy(): LlmCallPolicy;
```

Declares code-owned policy for each model invocation attempt independently from provider
parameters. `{ timeoutMs: 60_000 }` applies to every Step by default. A Step may override
the same hook with another positive integer, or return `{ timeoutMs: null }` to remove the
inherited deadline. The policy is not persisted in the session document.

### Decision and chat-model failure policy

```ts
protected configDecision(): DecisionStepOptions;
public async onDecisionError(context: DecisionErrorContext): Promise<DecisionResponse | null>;
public async onLlmBlocked(context: LlmBlockedContext): Promise<LlmBlockedResponse | null>;
public shouldRetryLlmError(context: LlmAttemptErrorContext): boolean | undefined;
public async onLlmError(context: LlmErrorContext): Promise<LlmErrorResponse | null>;
```

`configDecision()` sets Flow-wide defaults for registered
[`DecisionStep`s](/docs/reference/decision-step/). `onDecisionError()` runs only after the
executing DecisionStep returns `null` from its own hook.

The three chat-model hooks follow the same Step-first pattern:

- `onLlmBlocked()` handles a provider refusal or safety block;
- `shouldRetryLlmError()` decides whether a thrown invocation error may use the next
  configured attempt; and
- `onLlmError()` supplies final recovery after an early stop or exhausted attempts.

Returning `null` from a recovery hook, or `undefined` from retry policy, delegates from the
Step to these Flow hooks. See the [Step reference's model-failure section](/docs/reference/step/#model-refusal-retry-and-recovery-hooks)
for contexts, precedence, cancellation, and alternate-model recovery.

### init()

```ts
public async init(): Promise<void>;
```

Called by `FlowCreator.create()` after the request `config` has been added as context, but
**before** `collectSteps()` and before `bootstrap()` binds the `FlowEngine`. `getFlowEngine()`
therefore throws inside `init()`. Use it only for setup that needs neither the engine nor a
loaded session.

### defineSteps()

```ts
protected defineSteps(): Step[];
```

Constructs the step registry. Steps are keyed by `Step.id`, which defaults to the class name,
so the returned array is a registry rather than a graph — transitions live in the handlers.

```ts
protected defineSteps(): Step[] {
  return [
    new CollectCustomerStep(this).useMemory("customer"),
    new TerminateSessionStep(this).useMemory("end"),
  ];
}
```

Any step reachable by `go(...)`, `runStep(...)`, `runSteps(...)`, or a logic response must
appear here. Registering a *different set* of steps between turns can strand a restored
session whose `flow.currentStep` no longer resolves.

### initialStep()

```ts
protected initialStep(): StepClassType | null;
```

Returns the class whose `id` becomes `flow.currentStep` for a new session. Returning `null`
selects the first entry of `defineSteps()`. A returned class that is not registered fails
during document creation with `Initial step '<name>' is not defined in flow '<id>'.`

```ts
protected initialStep() {
  return this.getContext<boolean>("config.isPresident")
    ? PresidentStep
    : WeatherStep;
}
```

### defineTool()

```ts
public defineTool(): ToolType[];
```

Flow-level tool definitions. They are merged with each registered agent's `defineTool()` into one
flow-wide registry during `bootstrap()`. Duplicate names throw
`Duplicate tool '<name>' registered in flow '<id>'.` See [Defining and handling tools](/docs/guides/tools/).

### onRestoreSessionDoc()

```ts
protected async onRestoreSessionDoc(
  sessionDoc: SessionType,
): Promise<SessionType | null>;
```

The compatibility boundary for a stored session. Return the (optionally mutated) document to
continue restoring it; return `null` to abandon it and create a fresh session document.

The default implementation is:

```ts
if (!this.isSessionCurrent(sessionDoc)) return null;
return sessionDoc;
```

`isSessionCurrent(doc)` compares `doc.version` against `K.sessionDocVersion`.
`sessionIdleMs(doc)` returns the time since `saveOn`, allowing an override to
enforce its own idle policy. Both are `protected` and overridable.

When the hook returns a document, `bootstrap()` saves it immediately through the normal
compare-and-swap path before reading step state. The hook runs only for a document that
already exists, is not `completed` or `aborted`, belongs to this flow, and satisfies the
one-flow invariant. See [Session document migration](/docs/guides/migration/).

### onRestoreApprovalSessionDoc()

```ts
protected onRestoreApprovalSessionDoc(doc: SessionType): Promise<SessionType | null>;
```

The approval restore path calls this hook for compatibility or migration. Return the migrated document or `null` to reject an incompatible restore. Ticket deadlines govern this path independently of the ordinary chat idle policy in `onRestoreSessionDoc()`.

### spawnSteps()

```ts
protected async spawnSteps(): Promise<string>;
```

Called by `run()` instead of the current step when `getContext<boolean>('config._concurrent')`
is truthy. Pair it with `concurrentSteps(...)`:

```ts
public async concurrentSteps<T>(options: {
  items: T[];
  batchSize: number;
  onConfig: (item: T) => object;
  onBotResponse: (item: T, response: any) => void;
}): Promise<void>;
```

`concurrentSteps()` slices `items` into sequential batches, runs each batch with
`Promise.all`, and issues one `SelfClient` POST per item to `SELF_URL` carrying
`{ flowName, config }`. Each item therefore gets its own session document. Returning a string
from `spawnSteps()` does not complete the coordinator session; call `markCompleted()` or
`Flow.markCompleted()` explicitly. See [Concurrent batch mode](/docs/guides/concurrent-steps/).

### run()

```ts
public async run(message: string): Promise<RunResponseType>;
```

```ts
type RunResponseType = {
  success: boolean;
  completed: boolean;
  message: string;
  session: string;
  contentType: HttpContentType;
};
```

`completed` is `requireCurrentStep().isEnd()` and `contentType` is that same step's
`contentType`. Overriding `run()` takes over cursor selection, completion reporting, and
content conversion; prefer step hooks.

### isBatch()

```ts
public isBatch(): boolean;
```

When `true`, `FlowEngine` saves the session once before calling `run()`. It does **not** select
the `spawnSteps()` path — that is decided by `config._concurrent`.

## Flow-owned data and helpers

### Cursor movement

| Method | Signature | Notes |
| --- | --- | --- |
| `goto` | `goto(stepClass: StepClassType): Promise<Step>` | Moves the one durable cursor. Calls `onExit()` on the old step and `onEnter()` on the new one, and appends a sequence entry |
| `gotoByName` | `gotoByName(stepName: string): Promise<Step>` | The string form used by `go("StepName")` |

Both throw if called from inside a nested execution frame:
`Cannot goto '<name>' from a child execution frame.` A child returns a result to its owner
instead. Moving to the step that is already current is a no-op.

### Context

| Method | Signature |
| --- | --- |
| `getContext` | `getContext<T = JsonObject>(key?: string): T` |
| `addContext` | `addContext(json: object): void` |
| `setContext` | `setContext(context: object): void` |

Context is seeded from the first request's `config`, stored as `{ config: ... }`, and
persisted in `flow.context`. `getContext` is a lodash path read, so `getContext<string>('config.tenantId')`
works. A restored session keeps its stored context; a new `config` on a later turn does not
replace it.

### Step state

| Method | Signature |
| --- | --- |
| `getStepState` | `getStepState<T = JsonObject>(stepClass: StepClassType, key?: string): T` |
| `saveStepState` | `saveStepState(stepClass: StepClassType, json: JsonObject, stateType?: SaveStateType): void` |
| `saveTransientStepState` | `saveTransientStepState(stepClass: StepClassType, json: JsonObject): void` |

`SaveStateType` is an enum with `transient` and `persistent`; `persistent` is the default.
Transient state is stored under the `_transient` key and stripped on write. All three throw
if the class is not registered.

### Memory

```ts
public getMemory(): Memory;
public getMemory(nameSpace: string): MessageTypes[];
```

The no-argument form returns the flow's `Memory` container, which is where summary policy is
configured:

```ts
this.getMemory()
  .setSummaryModel({ provider: "openai", name: "gpt-4o" })
  .setSummaryConfig({ minMessages: 16, recentMessages: 8 })
  .enableSummary("conversation");
```

The string form returns the raw message array for one namespace. Namespaces must match
`/^[A-Za-z][A-Za-z0-9_-]{0,127}$/`. Compaction runs inside `saveSession()`; a failure is
recorded as a session warning rather than failing the turn.

### Session access and completion

| Method | Signature | Purpose |
| --- | --- | --- |
| `getSessionDoc` | `getSessionDoc(): SessionType` | The whole document. Throws before bootstrap |
| `getSessionId` | `getSessionId(): string` | The session ID |
| `markCompleted` | `markCompleted(): void` | Sets `runStatus` to `completed` |
| `getFlowEngine` | `getFlowEngine(): FlowEngine` | Throws until `bootstrap()` has bound the engine |
| `id` | `static get id(): string` / `protected get id(): string` | The registered name; defaults to the class name |

Overriding `static get id()` decouples the public flow name from a TypeScript class rename.
The registered name must equal `FlowClass.id` — see [FlowEngine](/docs/reference/flow-engine/).

### Step and tool lookup

| Method | Signature | Throws when missing |
| --- | --- | --- |
| `getCurrentStep` | `getCurrentStep(): Step \| null` | No |
| `requireCurrentStep` | `requireCurrentStep(): Step` | Yes |
| `getExecutingStep` | `getExecutingStep(): Step \| null` | No |
| `requireExecutingStep` | `requireExecutingStep(): Step` | Yes |
| `getStep` | `getStep(stepName: string): Step \| undefined` | No |
| `requireStep` | `requireStep(stepName: string): Step` | Yes |
| `getTool` | `getTool(name: string): DynamicStructuredTool \| undefined` | No |
| `requireTool` | `requireTool(name: string): DynamicStructuredTool` | Yes |

`getCurrentStep()` reads the durable cursor. `getExecutingStep()` returns the innermost step
of the current nested execution frame, falling back to the durable cursor when no frame is
open — that is the accessor the runner uses.

<div class="callout callout--note"><span class="callout__title">Current-step accessors</span><p>Use <code>getCurrentStep()</code> or <code>requireCurrentStep()</code> for the durable cursor. Inside nested execution, use <code>getExecutingStep()</code> or <code>requireExecutingStep()</code> when you need the step owning the current async frame.</p></div>

## Runtime plumbing

These are public because the runtime uses the same class. Application flows should not call
or override them: `bootstrap`, `collectSteps`, `saveSession`, `tallyToken`, `setMemory`,
`withNestedSequence`, and `enterChild`.

## The rest of the reference

<div class="cards">
	<a class="card" href="/docs/reference/step/">
		<span class="card__title">Step and AgentStep</span>
		<span class="card__body">Shared state, memory and lifecycle APIs, plus agent tools, model selection, and response hooks.</span>
	</a>
	<a class="card" href="/docs/reference/decision-step/">
		<span class="card__title">DecisionStep</span>
		<span class="card__body">Typed Choice, Score, and Noul decisions; facts, conversation input, provider configuration, recovery, and usage.</span>
	</a>
	<a class="card" href="/docs/reference/response-builders/">
		<span class="card__title">go() / stay() / direct()</span>
		<span class="card__body">Transition construction and the ToolResponseBuilder methods.</span>
	</a>
	<a class="card" href="/docs/reference/decorators/">
		<span class="card__title">@Tool and @Tools</span>
		<span class="card__body">Exposure, dispatch, precedence, and the no-fallback rule.</span>
	</a>
	<a class="card" href="/docs/reference/flow-engine/">
		<span class="card__title">FlowEngine</span>
		<span class="card__body">Creation, registration, run, session locking, and deletion.</span>
	</a>
	<a class="card" href="/docs/reference/model-catalog/">
		<span class="card__title">Model catalog</span>
		<span class="card__body">The checked-in model IDs and their exact parameter types.</span>
	</a>
	<a class="card" href="/docs/reference/session-document/">
		<span class="card__title">Session document schema</span>
		<span class="card__body">The envelope, the single flow object, and the sequence format.</span>
	</a>
	<a class="card" href="/docs/reference/http-api/">
		<span class="card__title">HTTP API</span>
		<span class="card__body">The demo controller's run, flows, and end endpoints.</span>
	</a>
	<a class="card" href="/docs/reference/environment-variables/">
		<span class="card__title">Environment variables</span>
		<span class="card__body">Every variable the code actually reads, and the ones only the sample file mentions.</span>
	</a>
</div>
