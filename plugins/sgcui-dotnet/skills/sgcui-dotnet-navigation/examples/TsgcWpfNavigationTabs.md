# TsgcWpfNavigationTabs - Example

From the shipped demo `Suite\ThemeGallery\Wpf\TGallerySample.cs`, trimmed to the parts that touch
`TsgcWpfNavigationTabs`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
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

        private readonly TsgcWpfNavigationTabs FTabs;
        public TGallerySample()
        {
            Width = TGalleryData.CS_SAMPLE_W;
            Height = TGalleryData.CS_SAMPLE_H;
            ClipToBounds = true;
            FTabs = new TsgcWpfNavigationTabs();
            DoPlace(FTabs, this, 0, 0, TGalleryData.CS_SAMPLE_W, TGalleryContent.CS_PAGE_TOP);
            foreach (string vTab in TGalleryContent.Pages)
                FTabs.Tabs.AddTab(vTab);
            FTabs.ActiveIndex = 0;
            FTabs.OnTabChange = s => ShowPage(FTabs.ActiveIndex);
            for (int i = 0; i < FPages.Length; i++)
            {
                FPages[i] = new Canvas { ClipToBounds = true };
                FPages[i].Visibility = i == 0 ? Visibility.Visible : Visibility.Collapsed;
                DoPlace(FPages[i], this, 0, TGalleryContent.CS_PAGE_TOP, TGalleryData.CS_SAMPLE_W,
                    TGalleryContent.CS_PAGE_H);
            }
            FPage = FPages[0];
            DoBuildGrid(16, 16, 620, 330);
            DoBuildEditors(16, 364);
            DoBuildGauge(420, 364, 216, 380);
            DoBuildDashboard(652, 16, 612, 330);
            DoBuildKanban(652, 364, 612, 380);
            FPage = FPages[TGalleryContent.CS_PAGE_DOCUMENT];
            DoBuildPDF();
            FPage = FPages[TGalleryContent.CS_PAGE_MAP];
            DoBuildMap();
            FPage = FPages[TGalleryContent.CS_PAGE_CONTROLS];
            DoBuildControls();
            ApplyColors();
        }
```
