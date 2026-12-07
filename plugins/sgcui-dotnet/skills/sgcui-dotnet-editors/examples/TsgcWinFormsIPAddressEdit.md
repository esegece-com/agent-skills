# TsgcWinFormsIPAddressEdit - Example

From the shipped demo `Editors\IPAddress\TFRMIPAddress.cs`, trimmed to the parts that touch
`TsgcWinFormsIPAddressEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private TsgcWinFormsIPAddressEdit[] FEdits;
        public TFRMIPAddress(string aTestFile)
        {
            FTestFile = aTestFile;
            InitializeComponent();
            FEdits = new TsgcWinFormsIPAddressEdit[] { edtAddress, edtMask, edtGateway, edtDns1, edtDns2, edtIPv6 };
        }

        private static string DoCanonical(TsgcWinFormsIPAddressEdit aEdit)
        {
            if (aEdit.Mode == TsgcIPAddressMode.ipmIPv6)
            {
                global::System.Net.IPAddress vAddress;
                if (global::System.Net.IPAddress.TryParse(aEdit.Address, out vAddress))
                    return vAddress.ToString();
                return aEdit.Address;
            }
            return aEdit.GetOctet(0) + "." + aEdit.GetOctet(1) + "." + aEdit.GetOctet(2) + "." + aEdit.GetOctet(3);
        }

        private static string DoDescribe(TsgcWinFormsIPAddressEdit aEdit)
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
            lblStatus.Text = DoDescribe((TsgcWinFormsIPAddressEdit)Sender);
        }

        private void ClearClick(object sender, EventArgs e)
        {
            foreach (TsgcWinFormsIPAddressEdit oEdit in FEdits)
                oEdit.Clear();
            lblStatus.Text = DoDescribe(edtAddress);
            edtAddress.Focus();
        }

        private void ThemeChanged(object sender, EventArgs e)
        {
            TsgcUITheme vTheme = cboTheme.SelectedIndex == 3 ? TsgcUITheme.utHighContrast :
                (TsgcUITheme)cboTheme.SelectedIndex;
            foreach (TsgcWinFormsIPAddressEdit oEdit in FEdits)
                oEdit.Theme = vTheme;
            // the page follows the theme, so the labels stay readable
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

        private void DoSelfCheck()
        {
            try
            {
                DoCheck("initial state", edtAddress.Required && !edtAddress.IsValid && edtAddress.Model.ShowsError &&
                    (edtIPv6.Mode == TsgcIPAddressMode.ipmIPv6) && (edtMask.Mode == TsgcIPAddressMode.ipmIPv4) &&
                    (edtMask.Address == ""));
                btnSample.PerformClick();
                bool vValid = true;
                foreach (TsgcWinFormsIPAddressEdit oEdit in FEdits)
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
                btnClear.PerformClick();
                bool vEmpty = true;
                foreach (TsgcWinFormsIPAddressEdit oEdit in FEdits)
                    vEmpty = vEmpty && (oEdit.Address == "");
                DoCheck("Clear empties every field", vEmpty &&
                    (lblStatus.Text == "IPv4 address: empty, it is required."));
                cboTheme.SelectedIndex = 2;
                bool vDark = true;
                foreach (TsgcWinFormsIPAddressEdit oEdit in FEdits)
                    vDark = vDark && (oEdit.Theme == TsgcUITheme.utDark);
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
