# TsgcWinFormsWizard - Example

From the shipped demo `Wizard\Onboarding\Program.cs`, trimmed to the parts that touch
`TsgcWinFormsWizard`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private readonly TsgcWinFormsWizard Wizard;
        private readonly TsgcWinFormsWizardPage pgWelcome;
        private readonly TsgcWinFormsWizardPage pgAccount;
        private readonly TsgcWinFormsWizardPage pgOptions;
        private readonly TsgcWinFormsWizardPage pgSummary;
        public TFRMOnboarding(string aTestFile)
        {
            FTestFile = aTestFile;
            Text = "sgcWizard - Onboarding: a four page account wizard";
            ClientSize = new Size(960, 560);
            StartPosition = FormStartPosition.CenterScreen;

            // the wizard and its four pages; the stepper band shows the Caption
            // and the Description of every page
            Wizard = new TsgcWinFormsWizard();
            Wizard.Dock = DockStyle.Fill;
            pgWelcome = Wizard.AddPage("Welcome");
            pgWelcome.Description = "Get started";
            pgAccount = Wizard.AddPage("Account");
            pgAccount.Description = "Name and email";
            pgOptions = Wizard.AddPage("Options");
            pgOptions.Description = "Plan and alerts";
            pgSummary = Wizard.AddPage("Summary");
            pgSummary.Description = "Check and finish";

            // Welcome
            Label lblWelcomeTitle = NewLabel(pgWelcome, "Welcome to your new account", 24, 24, 500);
            lblWelcomeTitle.Font = new Font(Font.FontFamily, 14, FontStyle.Bold);
            lblWelcomeTitle.Height = 32;
            Label lblWelcomeText = NewLabel(pgWelcome, "This wizard creates your account in three short steps. " +
                "Click Next to enter your name and email, choose your options and check the summary before you finish.",
                24, 70, 560);
            lblWelcomeText.Height = 60;

            // Account
            NewLabel(pgAccount, "Name:", 24, 28, 80);
            edtName = new TextBox();
            edtName.SetBounds(110, 24, 300, 24);
            pgAccount.Controls.Add(edtName);
            NewLabel(pgAccount, "Email:", 24, 64, 80);
            edtEmail = new TextBox();
            edtEmail.SetBounds(110, 60, 300, 24);
            pgAccount.Controls.Add(edtEmail);
            chkDefaults = new CheckBox();
            chkDefaults.Text = "Use the default options (skip the Options page)";
            chkDefaults.SetBounds(110, 96, 400, 24);
            chkDefaults.CheckedChanged += (s, e) => DoDefaultsChanged();
            pgAccount.Controls.Add(chkDefaults);
            lblAccountError = NewLabel(pgAccount, "", 110, 130, 460);
            lblAccountError.ForeColor = Color.Red;

            // Options
            NewLabel(pgOptions, "Plan:", 24, 28, 80);
            cbPlan = new ComboBox();
            cbPlan.DropDownStyle = ComboBoxStyle.DropDownList;
            cbPlan.Items.AddRange(new object[] { "Free", "Standard", "Professional" });
            cbPlan.SelectedIndex = 0;
            cbPlan.SetBounds(110, 24, 200, 24);
            pgOptions.Controls.Add(cbPlan);
            chkNewsletter = new CheckBox();
            chkNewsletter.Text = "Send me the monthly newsletter";
            chkNewsletter.SetBounds(110, 62, 360, 24);
            pgOptions.Controls.Add(chkNewsletter);
            chkNotifications = new CheckBox();
            chkNotifications.Text = "Notify me about security events";
            chkNotifications.Checked = true;
            chkNotifications.SetBounds(110, 92, 360, 24);
            pgOptions.Controls.Add(chkNotifications);

            // Summary
            memoSummary = new TextBox();
            memoSummary.Multiline = true;
            memoSummary.ReadOnly = true;
            memoSummary.SetBounds(24, 24, 480, 140);
            pgSummary.Controls.Add(memoSummary);

            Wizard.OnBeforePageChange = WizardBeforePageChange;
            Wizard.OnPageChanged = WizardPageChanged;
            Wizard.OnFinish = WizardFinish;
            Wizard.OnCancel = WizardCancel;

            // toolbar: theme and stepper position
            pnlTop = new Panel();
            pnlTop.Dock = DockStyle.Top;
            pnlTop.Height = 40;
            NewLabel(pnlTop, "Theme:", 8, 12, 50);
            cbTheme = NewCombo(pnlTop, 60, new object[] { "Light", "Dark" });
            cbTheme.SelectedIndexChanged += (s, e) => DoThemeChanged();
            NewLabel(pnlTop, "Stepper:", 200, 12, 56);
            cbStepper = NewCombo(pnlTop, 258, new object[] { "Top", "Left", "None" });
            cbStepper.SelectedIndexChanged += (s, e) => DoStepperChanged();

            // event log
            memoLog = new TextBox();
            memoLog.Multiline = true;
            memoLog.ReadOnly = true;
            memoLog.ScrollBars = ScrollBars.Vertical;
            memoLog.Dock = DockStyle.Right;
            memoLog.Width = 300;

            Controls.Add(Wizard);
            Controls.Add(memoLog);
            Controls.Add(pnlTop);

            if (FTestFile != null)
            {
                // the self-check runs off-screen and never shows a message box
                StartPosition = FormStartPosition.Manual;
                Location = new Point(-32000, -32000);
                ShowInTaskbar = false;
                Shown += (s, e) => BeginInvoke(new MethodInvoker(DoRunTest));
            }
            DoLog("Wizard started with " + Wizard.PageCount.ToString() + " pages");
        }
```
