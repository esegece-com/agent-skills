# TsgcUIWpfControl - Example

From the shipped demo `Editors\DataFormWpf\TFRMDataForm.xaml.cs`, trimmed to the parts that touch
`TsgcUIWpfControl`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.IO;
using System.Threading;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;
using DataFormDemo;

        private void DoDraw(TsgcUICanvas_Raster aCanvas, FrameworkElement aElement)
        {
            if ((aElement == null) || !IsShown(aElement) || (aElement.ActualWidth <= 0) || (aElement.ActualHeight <= 0))
                return;
            Rect vRect = DoRectOf(aElement);
            TsgcWpfLayoutControl oLayout = aElement as TsgcWpfLayoutControl;
            if (oLayout != null)
            {
                using (TsgcUICanvas_Raster oSub = new TsgcUICanvas_Raster((int)Math.Round(vRect.Width),
                    (int)Math.Round(vRect.Height)))
                {
                    oLayout.RenderTo(oSub, 1);
                    aCanvas.DrawImage(oSub.GetBuffer(), (int)Math.Round(vRect.X), (int)Math.Round(vRect.Y));
                }
                // the children of a scrolled layout stay inside its bounds
                aCanvas.PushClip((int)Math.Round(vRect.Left), (int)Math.Round(vRect.Top), (int)Math.Round(vRect.Right),
                    (int)Math.Round(vRect.Bottom));
                int vChildren = VisualTreeHelper.GetChildrenCount(aElement);
                for (int i = 0; i < vChildren; i++)
                    DoDraw(aCanvas, VisualTreeHelper.GetChild(aElement, i) as FrameworkElement);
                aCanvas.PopClip();
                return;
            }
            else
            {
                TsgcUIWpfControl oControl = aElement as TsgcUIWpfControl;
                if (oControl != null)
                {
                    using (TsgcUICanvas_Raster oSub = new TsgcUICanvas_Raster((int)Math.Round(vRect.Width),
                        (int)Math.Round(vRect.Height)))
                    {
                        oSub.Clear(0);
                        oControl.RenderPrint(oSub, (int)Math.Round(vRect.Width), (int)Math.Round(vRect.Height), 1);
                        aCanvas.DrawImage(oSub.GetBuffer(), (int)Math.Round(vRect.X), (int)Math.Round(vRect.Y));
                    }
                    return;
                }
                if (aElement is System.Windows.Controls.Primitives.ScrollBar)
                {
                    // the track and its thumb
                    DoDrawFrame(aCanvas, aElement, "", false);
                    System.Windows.Controls.Primitives.Track oTrack =
                        ((System.Windows.Controls.Primitives.ScrollBar)aElement).Track;
                    if ((oTrack != null) && (oTrack.Thumb != null) && (oTrack.Thumb.ActualHeight > 0))
                    {
                        Rect vThumb = DoRectOf(oTrack.Thumb);
                        aCanvas.BeginPath();
                        aCanvas.RoundRect(vThumb.Left + 3, vThumb.Top + 1, vThumb.Right - 3, vThumb.Bottom - 1, 3, 3);
                        aCanvas.FillPath(0xFF8A8A8Au);
                    }
                    return;
                }
                if (aElement is TextBlock)
                {
                    DoDrawText(aCanvas, vRect, ((TextBlock)aElement).Text, false);
                    return;
                }
                if (aElement is Button)
                {
                    DoDrawFrame(aCanvas, aElement, Convert.ToString(((Button)aElement).Content), false);
                    return;
                }
                if (aElement is CheckBox)
                {
                    DoDrawText(aCanvas, vRect, (((CheckBox)aElement).IsChecked == true ? "[x] " : "[ ] ") +
                        Convert.ToString(((CheckBox)aElement).Content), false);
                    return;
                }
                if (aElement is TextBox)
                {
                    DoDrawFrame(aCanvas, aElement, ((TextBox)aElement).Text, false);
                    return;
                }
                if (aElement is PasswordBox)
                {
                    DoDrawFrame(aCanvas, aElement, "", false);
                    return;
                }
                if (aElement is ComboBox)
                {
                    DoDrawFrame(aCanvas, aElement, Convert.ToString(((ComboBox)aElement).SelectedItem) + "  v", false);
                    return;
                }
                if (aElement is ListBox)
                {
                    List<string> oLines = new List<string>();
                    foreach (object oItem in ((ListBox)aElement).Items)
                        oLines.Add(Convert.ToString(oItem));
                    DoDrawFrame(aCanvas, aElement, string.Join(", ", oLines), false);
                    return;
                }
            }
            int vCount = VisualTreeHelper.GetChildrenCount(aElement);
            for (int i = 0; i < vCount; i++)
                DoDraw(aCanvas, VisualTreeHelper.GetChild(aElement, i) as FrameworkElement);
        }
```
