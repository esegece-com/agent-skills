# TsgcAvaloniaIPAddressEdit - Example

From the shipped demo `Editors\IPAddressAvalonia\MainWindow.axaml.cs`, trimmed to the parts that touch
`TsgcAvaloniaIPAddressEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Styling;
using Avalonia.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private readonly TsgcAvaloniaIPAddressEdit[] FEdits;
        internal MainWindow(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            FEdits = new TsgcAvaloniaIPAddressEdit[] { edtAddress, edtMask, edtGateway, edtDns1, edtDns2, edtIPv6 };
            foreach (TsgcAvaloniaIPAddressEdit oEdit in FEdits)
                oEdit.OnChange = AddressChange;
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

        private static string DoCanonical(TsgcAvaloniaIPAddressEdit aEdit)
        {
            if (aEdit.Mode == TsgcIPAddressMode.ipmIPv6)
            {
                System.Net.IPAddress vAddress;
                if (System.Net.IPAddress.TryParse(aEdit.Address, out vAddress))
                    return vAddress.ToString();
                return aEdit.Address;
            }
            return aEdit.GetOctet(0) + "." + aEdit.GetOctet(1) + "." + aEdit.GetOctet(2) + "." + aEdit.GetOctet(3);
        }

        private static string DoDescribe(TsgcAvaloniaIPAddressEdit aEdit)
        {
            string vCaption = (string)aEdit.Tag;
            if (aEdit.IsValid)
                return vCaption + ": valid, canonical text " + DoCanonical(aEdit) + ".";
            if (aEdit.Address == "")
                return vCaption + ": empty" + (aEdit.Required ? ", it is required." : ".");
            return vCaption + ": not valid yet (" + aEdit.Address + ").";
        }

        private void AddressChange(object Sender)
        {
            lblStatus.Text = DoDescribe((TsgcAvaloniaIPAddressEdit)Sender);
        }

        private void ClearClick(object sender, RoutedEventArgs e)
        {
            foreach (TsgcAvaloniaIPAddressEdit oEdit in FEdits)
                oEdit.Clear();
            lblStatus.Text = DoDescribe(edtAddress);
            edtAddress.Focus();
        }

        private void ThemeChanged(object sender, SelectionChangedEventArgs e)
        {
            if (FEdits == null)
                return;
            TsgcUITheme vTheme = cboTheme.SelectedIndex == 3 ? TsgcUITheme.utHighContrast :
                (TsgcUITheme)cboTheme.SelectedIndex;
            foreach (TsgcAvaloniaIPAddressEdit oEdit in FEdits)
                oEdit.Theme = vTheme;
            if (Application.Current != null)
                Application.Current.RequestedThemeVariant = vTheme == TsgcUITheme.utDark ? ThemeVariant.Dark :
                    (vTheme == TsgcUITheme.utLight ? ThemeVariant.Light : ThemeVariant.Default);
        }

        private void DoSelfCheck()
        {
            try
            {
                DoCheck("initial state", edtAddress.Required && !edtAddress.IsValid && edtAddress.Model.ShowsError &&
                    (edtIPv6.Mode == TsgcIPAddressMode.ipmIPv6) && (edtMask.Mode == TsgcIPAddressMode.ipmIPv4) &&
                    (edtMask.Address == ""));
                SampleClick(btnSample, null);
                bool vValid = true;
                foreach (TsgcAvaloniaIPAddressEdit oEdit in FEdits)
                    vValid = vValid && oEdit.IsValid;
                DoCheck("sample values are valid", vValid && !edtAddress.Model.ShowsError);
                DoCheck("octets of the gateway", (edtGateway.GetOctet(0) == 192) && (edtGateway.GetOctet(3) == 1));
                DoCheck("canonical IPv6 in the status", lblStatus.Text ==
                    "IPv6 address: valid, canonical text 2001:db8::ff00:42:8329.");
                edtAddress.SetOctet(3, -1);
                DoCheck("an incomplete address", !edtAddress.IsValid && edtAddress.Model.ShowsError &&
                    lblStatus.Text.StartsWith("IPv4 address: not valid yet"));
                edtAddress.SetOctet(3, 20);
                DoCheck("OnChange writes the canonical text", edtAddress.IsValid &&
                    (lblStatus.Text == "IPv4 address: valid, canonical text 192.168.1.20."));
                edtIPv6.Address = "2001:db8::1::2";
                DoCheck("an invalid IPv6 text", !edtIPv6.IsValid && lblStatus.Text.StartsWith("IPv6 address: not valid"));
                ClearClick(btnClear, null);
                bool vEmpty = true;
                foreach (TsgcAvaloniaIPAddressEdit oEdit in FEdits)
                    vEmpty = vEmpty && (oEdit.Address == "");
                DoCheck("Clear empties every field", vEmpty &&
                    (lblStatus.Text == "IPv4 address: empty, it is required."));
                cboTheme.SelectedIndex = 2;
                bool vDark = true;
                foreach (TsgcAvaloniaIPAddressEdit oEdit in FEdits)
                    vDark = vDark && (oEdit.Theme == TsgcUITheme.utDark);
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
