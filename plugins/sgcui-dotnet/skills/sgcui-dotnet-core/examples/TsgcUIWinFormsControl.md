# TsgcUIWinFormsControl - Example

From the shipped demo `Suite\Accessibility\WinForms\AccForm.cs`, trimmed to the parts that touch
`TsgcUIWinFormsControl`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Globalization;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcDiagram;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcMaps;
using esegece.sgcMaps.WinForms;
using esegece.sgcNavigation;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using esegece.sgcWizard;
using Label = System.Windows.Forms.Label;
using Rectangle = System.Drawing.Rectangle;

        private void DoTestHost(Control aControl)
        {
            string vHost = DoCaption(aControl);
            DoShowHost(aControl);
            DoPump(120);
            TsgcUIAccElement oRoot = FTester.TestTree(vHost, (IsgcUIAccessible)aControl, aControl.AccessibleName);
            if (oRoot == null)
                return;
            // the WinForms accessible object (MSAA bridge) reads the same root
            if (aControl is TsgcUIWinFormsControl)
                FTester.Check(vHost + ": AccessibilityObject.Name is the root name",
                    aControl.AccessibilityObject.Name == oRoot.Name);
            // keyboard: a tab stop takes the focus, the root reports it and the listener
            // receives the focus event (skipped when the session gives no keyboard focus)
            if (!aControl.TabStop || !aControl.CanFocus || !(aControl is TsgcUIWinFormsControl))
                return;
            int vFocus = FFocusEvents;
            FTabs.Focus();
            DoPump(40);
            aControl.Focus();
            DoPump(80);
            bool vInner = !aControl.Focused && aControl.ContainsFocus;
            if (!aControl.Focused && !vInner)
            {
                FTester.Skip(vHost + ": keyboard focus", "this session gives the window no keyboard focus");
                return;
            }
            FTester.Check(vHost + ": takes the keyboard focus", aControl.Focused || vInner);
            oRoot = ((IsgcUIAccessible)aControl).GetAccRoot();
            if (vInner)
                FTester.Check(vHost + ": the inner edit has the focus, the root is not focusable",
                    oRoot != null && (oRoot.States & TsgcUIAccStates.uasFocusable) == 0);
            else if (aControl.Focused)
            {
                FTester.Check(vHost + ": root reports the focus", oRoot != null && (oRoot.States & TsgcUIAccStates.uasFocused) != 0);
                FTester.Check(vHost + ": focus event raised", FFocusEvents > vFocus);
            }
        }
```
