# TsgcWpfNumPadPopup - Example

From the shipped demo `Suite\HMI\Wpf\THMIWindow.xaml.cs`, trimmed to the parts that touch
`TsgcWpfNumPadPopup`. Open the demo for the whole program.

```csharp
using System;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using System.Windows.Threading;
using esegece.sgcDiagram;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;

        private readonly TsgcWpfNumPadPopup npSetpoint = new TsgcWpfNumPadPopup();
```
