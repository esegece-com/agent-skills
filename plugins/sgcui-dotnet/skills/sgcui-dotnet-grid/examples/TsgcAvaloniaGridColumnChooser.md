# TsgcAvaloniaGridColumnChooser - Example

From the shipped demo `Grid\FilterAndFindAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaGridColumnChooser`. Open the demo for the whole program.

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

            TsgcAvaloniaGridColumnChooser oChooser = DoFindPopup<TsgcAvaloniaGridColumnChooser>();
            TsgcAvaloniaGridColumnChooser oChooser = DoFindPopup<TsgcAvaloniaGridColumnChooser>();
        void IFilterAndFindHost.CloseChooser()
        {
            TsgcAvaloniaGridColumnChooser oChooser = DoFindPopup<TsgcAvaloniaGridColumnChooser>();
            if ((oChooser != null) && oChooser.IsOpen && ((oChooser.Child == null) || !DoKey(oChooser.Child, Key.Escape)))
                oChooser.IsOpen = false;
        }
```
