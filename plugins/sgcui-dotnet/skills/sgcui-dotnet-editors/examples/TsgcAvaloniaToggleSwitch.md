# TsgcAvaloniaToggleSwitch - Example

From the shipped demo `Editors\ToggleSwitchAvalonia\MainWindow.axaml.cs`, trimmed to the parts that touch
`TsgcAvaloniaToggleSwitch`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Styling;
using Avalonia.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaToggleSwitch[] FSwitches;
        internal MainWindow(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            FSwitches = new TsgcAvaloniaToggleSwitch[] { swWifi, swBluetooth, swMobileData, swAirplane, swLocation,
                swNotifications, swSounds, swUpdates, swAnimations };
            swWifi.OnChange = SwitchChange;
            swBluetooth.OnChange = SwitchChange;
            swMobileData.OnChange = SwitchChange;
            swMobileData.OnChanging = MobileDataChanging;
            swAirplane.OnChange = AirplaneChange;
            swNotifications.OnChange = SwitchChange;
            swSounds.OnChange = SwitchChange;
            swAnimations.OnChange = AnimationsChange;
            Opened += WindowOpened;
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Position = new PixelPoint(-32000, -32000);
                ShowInTaskbar = false;
                ShowActivated = false;
            }
            else
                WindowStartupLocation = WindowStartupLocation.CenterScreen;
        }

        private void ThemeChanged(object sender, SelectionChangedEventArgs e)
        {
            if (FSwitches == null)
                return;
            TsgcUITheme vTheme = cboTheme.SelectedIndex == 3 ? TsgcUITheme.utHighContrast :
                (TsgcUITheme)cboTheme.SelectedIndex;
            foreach (TsgcAvaloniaToggleSwitch oSwitch in FSwitches)
                oSwitch.Theme = vTheme;
            if (Application.Current != null)
                Application.Current.RequestedThemeVariant = vTheme == TsgcUITheme.utDark ? ThemeVariant.Dark :
                    (vTheme == TsgcUITheme.utLight ? ThemeVariant.Light : ThemeVariant.Default);
        }

        private void SwitchChange(object Sender)
        {
            TsgcAvaloniaToggleSwitch oSwitch = (TsgcAvaloniaToggleSwitch)Sender;
            lblStatus.Text = oSwitch.Caption + " is " + (oSwitch.Checked ? "on" : "off") + ".";
        }

        private void AnimationsChange(object Sender)
        {
            foreach (TsgcAvaloniaToggleSwitch oSwitch in FSwitches)
                oSwitch.Animated = swAnimations.Checked;
            SwitchChange(Sender);
        }

        private void DoSelfCheck()
        {
            try
            {
                DoCheck("initial state", swWifi.Checked && !swBluetooth.Checked && swMobileData.Checked &&
                    !swAirplane.Checked && swLocation.Checked && swUpdates.Checked);
                DoCheck("caption positions", (swWifi.CaptionPosition == TsgcToggleSwitchCaptionPosition.tscpRight) &&
                    (swNotifications.CaptionPosition == TsgcToggleSwitchCaptionPosition.tscpLeft) &&
                    swNotifications.ShowText && (swSounds.OnText == "Yes"));
                DoCheck("a user toggle changes Wi-Fi", swWifi.Model.Toggle() && !swWifi.Checked);
                DoCheck("OnChange writes the status", lblStatus.Text == "Wi-Fi is off.");
                swWifi.Model.Toggle();
                DoCheck("Airplane mode turns the connections off", swAirplane.Model.Toggle() && !swWifi.Checked &&
                    !swBluetooth.Checked && !swMobileData.Checked);
                DoCheck("OnChanging refuses Mobile data", !swMobileData.Model.Toggle() && !swMobileData.Checked &&
                    lblStatus.Text.StartsWith("Mobile data stays off"));
                swAirplane.Model.Toggle();
                DoCheck("Mobile data on after Airplane mode", swMobileData.Model.Toggle() && swMobileData.Checked);
                DoCheck("ReadOnly takes no input", !swUpdates.Model.Toggle() && swUpdates.Checked);
                DoCheck("disabled takes no input", !swLocation.Model.Toggle() && swLocation.Checked);
                swAnimations.Model.Toggle();
                bool vAnimated = false;
                foreach (TsgcAvaloniaToggleSwitch oSwitch in FSwitches)
                    vAnimated = vAnimated || oSwitch.Animated;
                DoCheck("Animations off", !vAnimated);
                cboTheme.SelectedIndex = 2;
                bool vDark = true;
                foreach (TsgcAvaloniaToggleSwitch oSwitch in FSwitches)
                    vDark = vDark && (oSwitch.Theme == TsgcUITheme.utDark);
                DoCheck("dark theme", vDark);
            }
            catch (Exception E)
            {
                DoCheck("exception " + E.Message, false);
            }
            File.WriteAllLines(FTestFile, FTestLines.ToArray());
            IClassicDesktopStyleApplicationLifetime oDesktop =
                Application.Current.ApplicationLifetime as IClassicDesktopStyleApplicationLifetime;
            if (oDesktop != null)
                oDesktop.Shutdown(FFailed);
            else
                Close();
        }
```
