# TsgcAvaloniaPDFSignaturePad - Example

From the shipped demo `PDF\SignaturePadAvalonia\MainWindow.cs`, trimmed to the parts that touch
`TsgcAvaloniaPDFSignaturePad`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Platform.Storage;
using Avalonia.Threading;
using esegece.sgcPDF;

        private readonly TsgcAvaloniaPDFSignaturePad FPad = new TsgcAvaloniaPDFSignaturePad();
```
