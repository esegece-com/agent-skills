# TsgcAvaloniaWizard - Example

From the shipped demo `Wizard\OnboardingAvalonia\Program.cs`, trimmed to the parts that touch
`TsgcAvaloniaWizard`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Layout;
using Avalonia.Media;
using Avalonia.Themes.Fluent;
using Avalonia.Threading;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private readonly TsgcAvaloniaWizard Wizard;
        private readonly TsgcAvaloniaWizardPage pgWelcome;
        private readonly TsgcAvaloniaWizardPage pgAccount;
        private readonly TsgcAvaloniaWizardPage pgOptions;
        private readonly TsgcAvaloniaWizardPage pgSummary;
        public TFRMOnboarding(string aTestFile)
        {
            FTestFile = aTestFile;
            Title = "sgcWizard Avalonia - Onboarding: a four page account wizard";
            Width = 980;
            Height = 600;

            // the wizard and its four pages; every page holds one child and the
            // stepper band shows the Caption and the Description of every page
            Wizard = new TsgcAvaloniaWizard();
            pgWelcome = Wizard.AddPage("Welcome");
            pgWelcome.Description = "Get started";
            pgAccount = Wizard.AddPage("Account");
            pgAccount.Description = "Name and email";
            pgOptions = Wizard.AddPage("Options");
            pgOptions.Description = "Plan and alerts";
            pgSummary = Wizard.AddPage("Summary");
            pgSummary.Description = "Check and finish";

            // Welcome
            StackPanel oWelcome = new StackPanel { Margin = new Thickness(24) };
            oWelcome.Children.Add(new TextBlock { Text = "Welcome to your new account", FontSize = 18, FontWeight = FontWeight.Bold });
            oWelcome.Children.Add(new TextBlock
            {
                Margin = new Thickness(0, 12, 0, 0),
                TextWrapping = TextWrapping.Wrap,
                Text = "This wizard creates your account in three short steps. Click Next to enter your name and " +
                    "email, choose your options and check the summary before you finish."
            });
            pgWelcome.Child = oWelcome;

            // Account
            StackPanel oAccount = new StackPanel { Margin = new Thickness(24), Spacing = 8, Width = 420, HorizontalAlignment = HorizontalAlignment.Left };
            oAccount.Children.Add(new TextBlock { Text = "Name:" });
            edtName = new TextBox();
            oAccount.Children.Add(edtName);
            oAccount.Children.Add(new TextBlock { Text = "Email:" });
            edtEmail = new TextBox();
            oAccount.Children.Add(edtEmail);
            chkDefaults = new CheckBox { Content = "Use the default options (skip the Options page)" };
            chkDefaults.IsCheckedChanged += (s, e) => DoDefaultsChanged();
            oAccount.Children.Add(chkDefaults);
            lblAccountError = new TextBlock { Foreground = Brushes.Red, TextWrapping = TextWrapping.Wrap };
            oAccount.Children.Add(lblAccountError);
            pgAccount.Child = oAccount;

            // Options
            StackPanel oOptions = new StackPanel { Margin = new Thickness(24), Spacing = 8 };
            oOptions.Children.Add(new TextBlock { Text = "Plan:" });
            cbPlan = NewCombo(new string[] { "Free", "Standard", "Professional" });
            cbPlan.Width = 200;
            oOptions.Children.Add(cbPlan);
            chkNewsletter = new CheckBox { Content = "Send me the monthly newsletter" };
            oOptions.Children.Add(chkNewsletter);
            chkNotifications = new CheckBox { Content = "Notify me about security events", IsChecked = true };
            oOptions.Children.Add(chkNotifications);
            pgOptions.Child = oOptions;

            // Summary
            memoSummary = new TextBox { IsReadOnly = true, TextWrapping = TextWrapping.Wrap, AcceptsReturn = true, Margin = new Thickness(24) };
            pgSummary.Child = memoSummary;

            Wizard.OnBeforePageChange = WizardBeforePageChange;
            Wizard.OnPageChanged = WizardPageChanged;
            Wizard.OnFinish = WizardFinish;
            Wizard.OnCancel = WizardCancel;

            // toolbar: theme and stepper position
            pnlTop = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(8), Spacing = 6 };
            pnlTop.Children.Add(new TextBlock { Text = "Theme:", VerticalAlignment = VerticalAlignment.Center });
            cbTheme = NewCombo(new string[] { "Light", "Dark" });
            cbTheme.Width = 110;
            cbTheme.SelectionChanged += (s, e) => DoThemeChanged();
            pnlTop.Children.Add(cbTheme);
            pnlTop.Children.Add(new TextBlock { Text = "Stepper:", VerticalAlignment = VerticalAlignment.Center });
            cbStepper = NewCombo(new string[] { "Top", "Left", "None" });
            cbStepper.Width = 110;
            cbStepper.SelectionChanged += (s, e) => DoStepperChanged();
            pnlTop.Children.Add(cbStepper);

            // event log
            memoLog = new TextBox { IsReadOnly = true, AcceptsReturn = true, TextWrapping = TextWrapping.Wrap, Width = 300 };

            DockPanel oRoot = new DockPanel();
            DockPanel.SetDock(pnlTop, Dock.Top);
            DockPanel.SetDock(memoLog, Dock.Right);
            oRoot.Children.Add(pnlTop);
            oRoot.Children.Add(memoLog);
            oRoot.Children.Add(Wizard);
            Content = oRoot;

            if (FTestFile != null)
            {
                // the self-check runs off-screen and never shows a dialog
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
                ShowActivated = false;
                Opened += (s, e) => Dispatcher.UIThread.Post(DoRunTest, DispatcherPriority.Background);
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
            DoLog("Wizard started with " + Wizard.PageCount.ToString() + " pages");
        }
```
