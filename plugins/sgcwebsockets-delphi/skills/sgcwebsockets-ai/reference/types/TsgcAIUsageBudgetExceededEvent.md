# TsgcAIUsageBudgetExceededEvent

kind: event handler type
unit: sgcAI_UsageMeter

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aBudget: TsgcAIUsageBudget; const aKey: string; aCost: Double; aTokens: Int64) of object
```

