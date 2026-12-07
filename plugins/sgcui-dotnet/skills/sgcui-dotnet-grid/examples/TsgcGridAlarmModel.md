# TsgcGridAlarmModel - Example

From the shipped demo `Suite\HMI\Shared\THMIModel.cs`, trimmed to the parts that touch
`TsgcGridAlarmModel`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcDiagram;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private readonly TsgcGridAlarmModel FAlarms;
        public THMIModel()
        {
            FAlarms = new TsgcGridAlarmModel();
            FAlarms.User = CS_HMI_USER;
            FSim = new THMISim(THMISim.CS_HMI_SEED);
            FSim.Alarms = FAlarms;
        }
```
