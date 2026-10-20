# TsgcAvaloniaGridFilterPopup - Example

From the shipped demo `Grid\FilterAndFindAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaGridFilterPopup`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.LogicalTree;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using Avalonia.VisualTree;
using esegece.sgcGrid;
using esegece.sgcUICore;
using FilterAndFindDemo;

            TsgcAvaloniaGridFilterPopup oPopup = DoFindPopup<TsgcAvaloniaGridFilterPopup>();
        void IFilterAndFindHost.CloseFilterPopup()
        {
            // Escape closes the popup without applying it
            TsgcAvaloniaGridFilterPopup oPopup = DoFindPopup<TsgcAvaloniaGridFilterPopup>();
            if ((oPopup != null) && oPopup.IsOpen && ((oPopup.Child == null) || !DoKey(oPopup.Child, Key.Escape)))
                oPopup.IsOpen = false;
        }
```
