# TsgcWpfSpinEdit - Example

From the shipped demo `Suite\ThemeGallery\Wpf\TGallerySample.cs`, trimmed to the parts that touch
`TsgcWpfSpinEdit`. Open the demo for the whole program.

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

        private void DoBuildEditors(double aX, double aY)
        {
            DoLabel("Customer", aX, aY + 6, 90);
            TsgcWpfButtonEdit oButton = new TsgcWpfButtonEdit();
            DoPlace(oButton, aX + 96, aY, 280, 30);
            oButton.Text = TGalleryData.Customers[0];
            oButton.Buttons.Add().Kind = TsgcEditorButtonKind.ebkEllipsis;

            DoLabel("Phone", aX, aY + 52, 90);
            TsgcWpfMaskEdit oMask = new TsgcWpfMaskEdit();
            DoPlace(oMask, aX + 96, aY + 46, 280, 30);
            oMask.EditMask = "(999) 000-0000";
            oMask.Text = "(555) 123-4567";

            DoLabel("Quantity", aX, aY + 98, 90);
            TsgcWpfSpinEdit oSpin = new TsgcWpfSpinEdit();
            DoPlace(oSpin, aX + 96, aY + 92, 140, 30);
            oSpin.MaxValue = 100;
            oSpin.Value = 12;

            DoLabel("Discount", aX, aY + 144, 90);
            TsgcWpfRangeSlider oSlider = new TsgcWpfRangeSlider();
            DoPlace(oSlider, aX + 96, aY + 138, 280, 30);
            oSlider.Min = 0;
            oSlider.Max = 100;
            oSlider.Value = 35;

            TsgcWpfCheckGroup oChecks = new TsgcWpfCheckGroup();
            DoPlace(oChecks, aX, aY + 186, 376, 120);
            oChecks.Caption = "Channels";
            oChecks.Columns = 2;
            foreach (string vChannel in TGalleryData.Channels)
                oChecks.Items.Add(vChannel);
            oChecks.SetChecked(0, true);
            oChecks.SetChecked(2, true);
        }
```
