# TsgcDiagramStatusBinding - Example

From the shipped demo `Suite\HMI\Shared\THMIModel.cs`, trimmed to the parts that touch
`TsgcDiagramStatusBinding`. Open the demo for the whole program.

```csharp
using System;
using System.Globalization;
using esegece.sgcDiagram;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcUICore;

        private TsgcDiagramStatusBinding FStatus;
        public TsgcDiagramStatusBinding BindStatus(object aView)
        {
            FStatus = new TsgcDiagramStatusBinding();
            FStatus.KeySource = TsgcDiagramStatusKeySource.dskData;
            DoRule("state", "running").State = TsgcDiagramProcessState.dsqOn;
            DoRule("state", "stopped").State = TsgcDiagramProcessState.dsqOff;
            TsgcDiagramStatusRule oRule = DoRule("state", "tripped");
            oRule.Priority = 10;
            oRule.BadgeText = "TRIP";
            oRule.BadgeColor = 0xFFD32F2F;
            oRule.Blink = true;
            oRule.State = TsgcDiagramProcessState.dsqFault;
            DoRule("state", "open").State = TsgcDiagramProcessState.dsqOpen;
            DoRule("state", "closed").State = TsgcDiagramProcessState.dsqClosed;
            DoRule("flow", "on").Flow = TsgcDiagramProcessFlow.dswForward;
            DoRule("flow", "off").Flow = TsgcDiagramProcessFlow.dswStopped;
            // a tank amber at H or L, red and blinking at HH or LL
            DoLimitRule("HH", 10, 0xFFFFCDD2, 0xFFD32F2F, true);
            DoLimitRule("H", 5, 0xFFFFE7B3, 0xFFE69500, false);
            DoLimitRule("L", 5, 0xFFFFE7B3, 0xFFE69500, false);
            DoLimitRule("LL", 10, 0xFFFFCDD2, 0xFFD32F2F, true);
            FStatus.OnStatusChanged += DoStatusChanged;
            FStatus.View = aView;
            return FStatus;
        }
```
