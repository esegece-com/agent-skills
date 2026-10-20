# TsgcAvaloniaPDFOutlineView - Example

From the shipped demo `PDF\PDFViewerAvalonia\MainWindow.cs`, trimmed to the parts that touch
`TsgcAvaloniaPDFOutlineView`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Input;
using Avalonia.Layout;
using Avalonia.Platform.Storage;
using Avalonia.Threading;
using esegece.sgcPDF;

        private readonly TsgcAvaloniaPDFOutlineView FOutline = new TsgcAvaloniaPDFOutlineView();
```
