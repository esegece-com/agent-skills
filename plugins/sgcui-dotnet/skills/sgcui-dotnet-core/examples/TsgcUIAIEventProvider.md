# TsgcUIAIEventProvider - Example

From the shipped demo `Editors\DataFormWinForms\TDemoData.cs`, trimmed to the parts that touch
`TsgcUIAIEventProvider`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel.DataAnnotations;
using System.Data;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using esegece.sgcUICore;

        public static TsgcUIAIEventProvider NewProvider(string aKey)
        {
            TsgcUIAIEventProvider oResult = new TsgcUIAIEventProvider();
            oResult.RequestAsync = (aRequest, aToken) => DoAsk(aKey, aRequest, aToken);
            oResult.OnRequest += (object aSender, TsgcUIAIRequest aRequest, ref string aAnswer) =>
            {
                aAnswer = Task.Run(() => DoAsk(aKey, aRequest, CancellationToken.None)).GetAwaiter().GetResult();
            };
            return oResult;
        }
```
