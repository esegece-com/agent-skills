# TsgcUIAvaloniaControl - Example

From the shipped demo `Suite\Accessibility\Avalonia\AccWindow.cs`, trimmed to the parts that touch
`TsgcUIAvaloniaControl`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Globalization;
using Avalonia;
using Avalonia.Automation;
using Avalonia.Automation.Peers;
using Avalonia.Controls;
using Avalonia.Headless;
using Avalonia.Input;
using Avalonia.Layout;
using Avalonia.LogicalTree;
using Avalonia.Media;
using Avalonia.Threading;
using Avalonia.VisualTree;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcDiagram;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcNavigation;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private void DoTestHost(Control aControl)
        {
            string vHost = DoCaption(aControl);
            DoShowHost(aControl);
            DoPump(120);
            TsgcUIAccElement oRoot = FTester.TestTree(vHost, (IsgcUIAccessible)aControl, AutomationProperties.GetName(aControl));
            if (oRoot == null)
                return;
            // the Avalonia automation peer (what the UI Automation bridge reads) serves the same root
            AutomationPeer oPeer = ControlAutomationPeer.CreatePeerForElement(aControl);
            FTester.Check(vHost + ": automation peer", oPeer != null);
            if (oPeer != null)
            {
                FTester.Check(vHost + ": peer name is the root name", oPeer.GetName() == oRoot.Name);
                IReadOnlyList<AutomationPeer> vChildren = oPeer.GetChildren();
                int vCount = vChildren == null ? 0 : vChildren.Count;
                FTester.Check(vHost + ": peer children (" + vCount + ") cover the root children (" + oRoot.ChildCount + ")",
                    vCount >= oRoot.ChildCount);
            }
            // keyboard: a tab stop takes the focus, the root reports it and the listener
            // receives the focus event (skipped when the session gives no keyboard focus)
            if (!KeyboardNavigation.GetIsTabStop(aControl) || !aControl.Focusable || !aControl.IsEffectivelyVisible || !(aControl is TsgcUIAvaloniaControl))
                return;
            int vFocus = FFocusEvents;
            FTabs.Focus();
            DoPump(40);
            aControl.Focus();
            DoPump(80);
            bool vInner = !aControl.IsFocused && aControl.IsKeyboardFocusWithin;
            if (!aControl.IsFocused && !vInner)
            {
                FTester.Skip(vHost + ": keyboard focus", "this session gives the window no keyboard focus");
                return;
            }
            oRoot = ((IsgcUIAccessible)aControl).GetAccRoot();
            if (vInner)
                FTester.Check(vHost + ": the inner edit has the focus, the root is not focusable",
                    oRoot != null && (oRoot.States & TsgcUIAccStates.uasFocusable) == 0);
            else
            {
                FTester.Check(vHost + ": takes the keyboard focus", true);
                FTester.Check(vHost + ": root reports the focus", oRoot != null && (oRoot.States & TsgcUIAccStates.uasFocused) != 0);
                FTester.Check(vHost + ": focus event raised", FFocusEvents > vFocus);
            }
        }
```
