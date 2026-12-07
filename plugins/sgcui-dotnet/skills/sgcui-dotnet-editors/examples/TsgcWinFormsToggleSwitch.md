# TsgcWinFormsToggleSwitch - Example

From the shipped demo `Editors\ToggleSwitch\TFRMToggleSwitch.cs`, trimmed to the parts that touch
`TsgcWinFormsToggleSwitch`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWinFormsToggleSwitch[] FSwitches;
        public TFRMToggleSwitch(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            FSwitches = new TsgcWinFormsToggleSwitch[] { swWifi, swBluetooth, swMobileData, swAirplane, swLocation,
                swNotifications, swSounds, swUpdates, swAnimations };
        }

        private void ThemeChanged(object sender, EventArgs e)
        {
            TsgcUITheme vTheme = cboTheme.SelectedIndex == 3 ? TsgcUITheme.utHighContrast :
                (TsgcUITheme)cboTheme.SelectedIndex;
            foreach (TsgcWinFormsToggleSwitch oSwitch in FSwitches)
                oSwitch.Theme = vTheme;
            // the page follows the theme, so the captions stay readable
            if (vTheme == TsgcUITheme.utDark)
            {
                pnlSettings.BackColor = Color.FromArgb(32, 32, 32);
                pnlSettings.ForeColor = Color.White;
            }
            else if (vTheme == TsgcUITheme.utHighContrast)
            {
                pnlSettings.BackColor = Color.Black;
                pnlSettings.ForeColor = Color.White;
            }
            else
            {
                pnlSettings.BackColor = SystemColors.Control;
                pnlSettings.ForeColor = SystemColors.ControlText;
            }
        }

        private void SwitchChange(object Sender)
        {
            TsgcWinFormsToggleSwitch oSwitch = (TsgcWinFormsToggleSwitch)Sender;
            lblStatus.Text = oSwitch.Caption + " is " + (oSwitch.Checked ? "on" : "off") + ".";
        }

        private void AnimationsChange(object Sender)
        {
            foreach (TsgcWinFormsToggleSwitch oSwitch in FSwitches)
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
                foreach (TsgcWinFormsToggleSwitch oSwitch in FSwitches)
                    vAnimated = vAnimated || oSwitch.Animated;
                DoCheck("Animations off", !vAnimated);
                cboTheme.SelectedIndex = 2;
                bool vDark = true;
                foreach (TsgcWinFormsToggleSwitch oSwitch in FSwitches)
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
