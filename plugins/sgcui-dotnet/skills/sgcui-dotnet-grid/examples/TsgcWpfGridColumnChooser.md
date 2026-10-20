# TsgcWpfGridColumnChooser - Example

From the shipped demo `Grid\FilterAndFindWpf\Program.cs`, trimmed to the parts that touch
`TsgcWpfGridColumnChooser`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcGrid;
using esegece.sgcUICore;
using FilterAndFindDemo;

            TsgcWpfGridColumnChooser oChooser = DoFindWindow<TsgcWpfGridColumnChooser>();
            TsgcWpfGridColumnChooser oChooser = DoFindWindow<TsgcWpfGridColumnChooser>();
        void IFilterAndFindHost.CloseChooser()
        {
            TsgcWpfGridColumnChooser oChooser = DoFindWindow<TsgcWpfGridColumnChooser>();
            if ((oChooser != null) && oChooser.IsVisible && !DoKey(oChooser, Key.Escape))
                oChooser.Hide();
        }
```
