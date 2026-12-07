# TsgcWSAPIClient_MCP - Example

Extracted from `fAIAgent.pas` in the **15.AI/02.Applications/11.AIAgent** demo: the interface `uses` clause, the `TsgcWSAPIClient_MCP` instance declarations and the routines that use them.

API reference: [TsgcWSAPIClient_MCP](../reference/api/TsgcWSAPIClient_MCP.md)
Source demo: `15.AI/02.Applications/11.AIAgent` (file `fAIAgent.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, StdCtrls, ExtCtrls, ComCtrls,
{$IF CompilerVersion >= 23}UITypes, {$IFEND}
  // sgc
  sgcAI, sgcAI_Chat, sgcAI_Agent, sgcAI_UsageMeter, sgcAI_Guardrails,
  sgcAI_MCP_Types, sgcBase_Helpers, sgcJSON;

    MCP: TsgcWSAPIClient_MCP;

{ ... truncated, see the full demo at 15.AI/02.Applications/11.AIAgent/fAIAgent.pas }
```

