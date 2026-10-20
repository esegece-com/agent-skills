# TsgcWpfStatusBar - Example

From the shipped demo `Toolbar\LiveStatusWpf\MainWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfStatusBar`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Threading;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Threading;
using esegece.sgcUICore;
using esegece.sgcToolbar;

        private readonly TsgcWpfStatusBar FStatusBar;
        public TDownloadWorker(TsgcWpfStatusBar aStatusBar, int aSteps, int aDelay, int aSlowStep)
        {
            FStatusBar = aStatusBar;
            FSteps = aSteps;
            FDelay = aDelay;
            FSlowStep = aSlowStep;
            FContext = SynchronizationContext.Current;
            FThread = new Thread(Execute);
            FThread.IsBackground = true;
            FThread.Start();
        }
```
