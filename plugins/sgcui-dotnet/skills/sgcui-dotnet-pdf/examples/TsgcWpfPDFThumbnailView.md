# TsgcWpfPDFThumbnailView - Example

From the shipped demo `PDF\PDFViewerWpf\MainWindow.cs`, trimmed to the parts that touch
`TsgcWpfPDFThumbnailView`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Threading;
using esegece.sgcPDF;

        private readonly TsgcWpfPDFThumbnailView FThumbs = new TsgcWpfPDFThumbnailView();
```
