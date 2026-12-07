# TsgcGridAlarmLink - Example

From the shipped demo `Suite\HMI\Avalonia\THMIWindow.axaml.cs`, trimmed to the parts that touch
`TsgcGridAlarmLink`. Open the demo for the whole program.

```csharp
using System;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Media.Imaging;
using Avalonia.Threading;
using esegece.sgcDiagram;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;

        private readonly TsgcGridAlarmLink almLink = new TsgcGridAlarmLink();
```
