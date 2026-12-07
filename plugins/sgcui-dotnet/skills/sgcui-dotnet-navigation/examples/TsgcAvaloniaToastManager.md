# TsgcAvaloniaToastManager - Example

From the shipped demo `Suite\Realtime\Avalonia\TRealtimeWindow.axaml.cs`, trimmed to the parts that touch
`TsgcAvaloniaToastManager`. Open the demo for the whole program.

```csharp
using System;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input.Platform;
using Avalonia.Interactivity;
using Avalonia.Media.Imaging;
using Avalonia.Threading;
using esegece.sgcDashboard;
using esegece.sgcGrid;
using esegece.sgcNavigation;
using esegece.sgcToolbar;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaToastManager tstToasts = new TsgcAvaloniaToastManager();
```
