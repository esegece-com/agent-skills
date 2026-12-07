# TsgcWpfToggleSwitch - Example

From the shipped demo `Editors\ToggleSwitchWpf\TFRMToggleSwitch.xaml.cs`, trimmed to the parts that touch
`TsgcWpfToggleSwitch`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Documents;
using System.Windows.Media;
using System.Windows.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private readonly TsgcWpfToggleSwitch[] FSwitches;
        internal TFRMToggleSwitch(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            FSwitches = new TsgcWpfToggleSwitch[] { swWifi, swBluetooth, swMobileData, swAirplane, swLocation,
                swNotifications, swSounds, swUpdates, swAnimations };
            swWifi.OnChange = SwitchChange;
            swBluetooth.OnChange = SwitchChange;
            swMobileData.OnChange = SwitchChange;
            swMobileData.OnChanging = MobileDataChanging;
            swAirplane.OnChange = AirplaneChange;
            swNotifications.OnChange = SwitchChange;
            swSounds.OnChange = SwitchChange;
            swAnimations.OnChange = AnimationsChange;
            if (FTestFile != null)
            {
                WindowStartupLocation = WindowStartupLocation.Manual;
                Left = -32000;
                Top = -32000;
                ShowInTaskbar = false;
                ShowActivated = false;
            }
        }

        private void ThemeChanged(object sender, SelectionChangedEventArgs e)
        {
            if (FSwitches == null)
                return;
            TsgcUITheme vTheme = cboTheme.SelectedIndex == 3 ? TsgcUITheme.utHighContrast :
                (TsgcUITheme)cboTheme.SelectedIndex;
            foreach (TsgcWpfToggleSwitch oSwitch in FSwitches)
                oSwitch.Theme = vTheme;
            // the page follows the theme, so the captions stay readable
            if (vTheme == TsgcUITheme.utDark)
            {
                pnlSettings.Background = new SolidColorBrush(Color.FromRgb(32, 32, 32));
                TextElement.SetForeground(pnlSettings, Brushes.White);
            }
            else if (vTheme == TsgcUITheme.utHighContrast)
            {
                pnlSettings.Background = Brushes.Black;
                TextElement.SetForeground(pnlSettings, Brushes.White);
            }
            else
            {
                pnlSettings.ClearValue(Panel.BackgroundProperty);
                pnlSettings.ClearValue(TextElement.ForegroundProperty);
            }
        }

        private void SwitchChange(object Sender)
        {
            TsgcWpfToggleSwitch oSwitch = (TsgcWpfToggleSwitch)Sender;
            lblStatus.Text = oSwitch.Caption + " is " + (oSwitch.Checked ? "on" : "off") + ".";
        }

        private void AnimationsChange(object Sender)
        {
            foreach (TsgcWpfToggleSwitch oSwitch in FSwitches)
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
                foreach (TsgcWpfToggleSwitch oSwitch in FSwitches)
                    vAnimated = vAnimated || oSwitch.Animated;
                DoCheck("Animations off", !vAnimated);
                cboTheme.SelectedIndex = 2;
                bool vDark = true;
                foreach (TsgcWpfToggleSwitch oSwitch in FSwitches)
                    vDark = vDark && (oSwitch.Theme == TsgcUITheme.utDark);
                DoCheck("dark theme", vDark);
            }
            catch (Exception E)
            {
                DoCheck("exception " + E.Message, false);
            }
            File.WriteAllLines(FTestFile, FTestLines.ToArray());
            TestResult = FFailed;
            Close();
        }
```
