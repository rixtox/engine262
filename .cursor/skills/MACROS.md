---
name: macros
description: Special macros available in TypeScript source code that gets compiled with Babel AST transformation plugins.
---

## `Q(completion)`

The ECMA-262 spec doesn't use `try...catch...finally` syntax to structure the logics.
Instead, it uses a special syntax `Let result be ? record`[^1] as a short hand for:

```
1. Assert: record is a Completion Record.
2. If record is an abrupt completion, return record.
3. Let result be record.[[Value]].
```

In engine262, the equivalent to the `?` syntax is the `Q()` macro, so the following:

```ts
value = Q(completion);
```

will be compiled into something equivalent to:

```ts
if (completion instanceof ThrowCompletion) return completion;
value = completion.Value;
```

It's essentially a way to disrupt control flow without `throw`, but still allow a caller to catch and process the
exception without wrapping the statement in a `try...catch...finally` scope. So something like:

```ts
function* Call(): ValueEvaluator {
  throw surroundingAgent.Throw('TypeError', 'NotAnObject', innerResult);
}
try {
  value = yield* Call();
} catch(exception) {
  HandleException(exception);
  throw exception;
} finally {
  Finally();
}
```

Should be written as:

```ts
function* Call(): ValueEvaluator {
  Q(surroundingAgent.Throw('TypeError', 'NotAnObject', innerResult));
}
completion = yield* Call();
if (completion instanceof ThrowCompletion) {
  HandleException(completion.Value);
  return completion;
}
Finally();
```

[^1]: https://tc39.es/ecma262/#sec-returnifabrupt
