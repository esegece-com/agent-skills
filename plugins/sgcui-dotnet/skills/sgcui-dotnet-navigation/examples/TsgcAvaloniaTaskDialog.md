# TsgcAvaloniaTaskDialog - Example

From the shipped demo `Navigation\DialogsAvalonia\MainWindow.axaml.cs`, trimmed to the parts that touch
`TsgcAvaloniaTaskDialog`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Styling;
using Avalonia.Threading;
using Avalonia.VisualTree;
using esegece.sgcNavigation;
using esegece.sgcUICore;

        private TsgcAvaloniaTaskDialog FLastTask;
        private TsgcAvaloniaTaskDialog FLastLogin;
        private TsgcAvaloniaTaskDialog FLastProgress;
        private TsgcAvaloniaTaskDialog TaskDialog { get { return (TsgcAvaloniaTaskDialog)Resources["tdlMain"]; } }


        private TsgcAvaloniaTaskDialog ProgressDialog { get { return (TsgcAvaloniaTaskDialog)Resources["tdlProgress"]; } }


        private TsgcAvaloniaTaskDialog LoginDialog { get { return (TsgcAvaloniaTaskDialog)Resources["tdlLogin"]; } }


        private static TsgcAvaloniaTaskDialog DoNewDialog(TsgcAvaloniaTaskDialog aPrototype, ref TsgcAvaloniaTaskDialog aLast)
        {
            if (aLast != null)
                aLast.Dispose();
            aLast = new TsgcAvaloniaTaskDialog();
            aLast.Model.Assign(aPrototype.Model);
            aLast.Theme = aPrototype.Theme;
            return aLast;
        }

        private async Task<int> DoTaskDialog()
        {
            TsgcAvaloniaTaskDialog oDialog = DoNewDialog(TaskDialog, ref FLastTask);
            int vResult = await oDialog.ShowAsync(this);
            DoLog("Task dialog: result " + vResult + ", radio " + oDialog.RadioIndex + ", remember " +
                oDialog.Verified + ", close " + oDialog.Controller.CloseReason);
            return vResult;
        }

        private async Task<int> DoLogin()
        {
            TsgcAvaloniaTaskDialog oDialog = DoNewDialog(LoginDialog, ref FLastLogin);
            int vResult = await oDialog.ShowAsync(this);
            if (vResult == sgcNavigation_Dialog.CS_NAVIGATION_MR_OK)
                DoLog("Sign in: " + oDialog.InputValue(0) + ", " + oDialog.InputValue(1) + ", password of " +
                    oDialog.InputValue(2).Length + " characters");
            else
                DoLog("Sign in: cancelled");
            return vResult;
        }

        private async Task DoProgress()
        {
            TsgcAvaloniaTaskDialog oDialog = DoNewDialog(ProgressDialog, ref FLastProgress);
            oDialog.ProgressPosition = 0;
            FProgressTimer.Start();
            int vResult = await oDialog.ShowAsync(this);
            FProgressTimer.Stop();
            DoLog("Progress task dialog: " + (vResult == sgcNavigation_Dialog.CS_NAVIGATION_MR_OK ? "done" : "cancelled") +
                " at " + oDialog.ProgressPosition + " percent");
        }
```
