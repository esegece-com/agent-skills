# TsgcAvaloniaMap - Example

From the shipped demo `Suite\ThemeGallery\Avalonia\TGallerySample.cs`, trimmed to the parts that touch
`TsgcAvaloniaMap`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Media;
using Avalonia.Media.Immutable;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcMaps;
using esegece.sgcNavigation;
using esegece.sgcPDF;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private void DoBuildMap()
        {
            TsgcAvaloniaMap oMap = new TsgcAvaloniaMap();
            DoPlace(oMap, 16, 16, TGalleryData.CS_SAMPLE_W - 32, TGalleryContent.CS_PAGE_H - 32);
            oMap.Theme = TsgcUITheme.utDefault;
            TGalleryContent.FillMap(oMap.Map);
        }
```
