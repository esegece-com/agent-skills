# TsgcWinFormsButtonEdit - Example

From the shipped demo `Suite\ThemeGallery\WinForms\TgForm.cs`, trimmed to the parts that touch
`TsgcWinFormsButtonEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Drawing;
using System.Drawing.Imaging;
using System.Globalization;
using System.IO;
using System.Runtime.InteropServices;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcMaps.WinForms;
using esegece.sgcNavigation;
using esegece.sgcPDF;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using esegece.sgcWizard;
using Label = System.Windows.Forms.Label;

        private void DoBuildEditors(int aX, int aY)
        {
            DoLabel(FPage, "Customer", aX, aY + 6, 90);
            TsgcWinFormsButtonEdit oButton = new TsgcWinFormsButtonEdit();
            DoPlace(oButton, FPage, aX + 96, aY, 280, 30);
            oButton.Text = CS_CUSTOMERS[0];
            oButton.Buttons.Add().Kind = TsgcEditorButtonKind.ebkEllipsis;

            DoLabel(FPage, "Phone", aX, aY + 52, 90);
            TsgcWinFormsMaskEdit oMask = new TsgcWinFormsMaskEdit();
            DoPlace(oMask, FPage, aX + 96, aY + 46, 280, 30);
            oMask.EditMask = "(999) 000-0000";
            oMask.Text = "(555) 123-4567";

            DoLabel(FPage, "Quantity", aX, aY + 98, 90);
            TsgcWinFormsSpinEdit oSpin = new TsgcWinFormsSpinEdit();
            DoPlace(oSpin, FPage, aX + 96, aY + 92, 140, 30);
            oSpin.MaxValue = 100;
            oSpin.Value = 12;

            DoLabel(FPage, "Discount", aX, aY + 144, 90);
            TsgcWinFormsRangeSlider oSlider = new TsgcWinFormsRangeSlider();
            DoPlace(oSlider, FPage, aX + 96, aY + 138, 280, 30);
            oSlider.Min = 0;
            oSlider.Max = 100;
            oSlider.Value = 35;

            TsgcWinFormsCheckGroup oChecks = new TsgcWinFormsCheckGroup();
            DoPlace(oChecks, FPage, aX, aY + 186, 376, 120);
            oChecks.Caption = "Channels";
            oChecks.Columns = 2;
            oChecks.Items.Add("Web shop").Checked = true;
            oChecks.Items.Add("Retail");
            oChecks.Items.Add("Partners").Checked = true;
            oChecks.Items.Add("Phone");
        }

        private void DoBuildControls()
        {
            int vBottom = TGalleryContent.CS_PAGE_H - 16;
            // navigation bar: an accordion with two groups and a badge
            TsgcWinFormsNavigationBar oNav = new TsgcWinFormsNavigationBar { Dock = DockStyle.None };
            DoPlace(oNav, FPage, 16, 16, 220, vBottom - 16);
            oNav.Mode = TsgcNavigationMode.nbmAccordion;
            TGalleryContent.FillNavigation(oNav.Items);
            oNav.SelectedIndex = 1;

            // ribbon: the Home tab with three groups (Registered edition, the
            // Community edition keeps its place free so the other controls do not move)
            int vTop = 16 + CS_RIBBON_SLOT;
#if !SGC_COMMUNITY
            TsgcWinFormsRibbon oRibbon = new TsgcWinFormsRibbon { Dock = DockStyle.None };
            TGalleryContent.FillRibbon(oRibbon.Model);
            int vRibbonH = oRibbon.Model.PreferredHeight();
            DoPlace(oRibbon, FPage, 252, 16, CS_SAMPLE_W - 268, vRibbonH);
            vTop = Math.Max(vTop, 16 + oRibbon.Height + 8);
#else
            DoLabel(FPage, "Ribbon: Registered edition", 252, 16, 400);
#endif

            // toolbar: buttons, a separator, a toggle and a drop down
            TsgcWinFormsToolbar oToolbar = new TsgcWinFormsToolbar { Dock = DockStyle.None };
            DoPlace(oToolbar, FPage, 252, vTop, CS_SAMPLE_W - 268, 40);
            TGalleryContent.FillToolbar(oToolbar.Items);
            vTop += 40 + 16;

            // wizard: three steps, the second one active
            TsgcWinFormsWizard oWizard = new TsgcWinFormsWizard();
            DoPlace(oWizard, FPage, 252, vTop, 440, 290);
            oWizard.ShowCancel = true;
            oWizard.AddPage("Account").Description = "The login of the customer";
            TsgcWinFormsWizardPage oStep = oWizard.AddPage("Address");
            oStep.Description = "Where the orders are shipped";
            DoLabel(oStep, "Street", 16, 22, 80);
            TsgcWinFormsButtonEdit oEdit = new TsgcWinFormsButtonEdit();
            DoPlace(oEdit, oStep, 100, 16, 260, 30);
            oEdit.Text = "1 Microsoft Way";
            DoLabel(oStep, "City", 16, 68, 80);
            oEdit = new TsgcWinFormsButtonEdit();
            DoPlace(oEdit, oStep, 100, 62, 260, 30);
            oEdit.Text = "Redmond";
            oWizard.AddPage("Confirm").Description = "Review and finish";
            oWizard.GoToPage(1);

            // validation: two fields checked by hand, the summary lists the errors
            DoLabel(FPage, "Name", 252, vTop + 312, 90);
            TsgcWinFormsButtonEdit oName = new TsgcWinFormsButtonEdit();
            DoPlace(oName, FPage, 348, vTop + 306, 260, 30);
            oName.TextHint = "Customer name";
            DoLabel(FPage, "E-mail", 252, vTop + 358, 90);
            TsgcWinFormsButtonEdit oMail = new TsgcWinFormsButtonEdit();
            DoPlace(oMail, FPage, 348, vTop + 352, 260, 30);
            oMail.Text = TGalleryContent.CS_MAIL_TEXT;
            FValidator = new TsgcWinFormsValidator();
            FValidator.AutoDiscover = false;
            FValidator.Trigger = TsgcUIValidationTrigger.uvtManual;
            FValidator.FocusFirstInvalid = false;
            FValidator.Container = FPage;
            FValidator.Rules.Add(new TsgcWinFormsValidationRule { Control = oName,
                Kind = TsgcUIValidationRuleKind.uvrRequired, ErrorMessage = TGalleryContent.CS_NAME_ERROR });
            FValidator.Rules.Add(new TsgcWinFormsValidationRule { Control = oMail,
                Kind = TsgcUIValidationRuleKind.uvrEmail, ErrorMessage = TGalleryContent.CS_MAIL_ERROR });
            TsgcWinFormsValidationSummary oSummary = new TsgcWinFormsValidationSummary();
            DoPlace(oSummary, FPage, 252, vTop + 398, 440, vBottom - vTop - 398);
            oSummary.Validator = FValidator;

            // pivot grid with its field list
            TsgcWinFormsPivotGrid oPivot = new TsgcWinFormsPivotGrid();
            DoPlace(oPivot, FPage, 924, vTop, CS_SAMPLE_W - 940, vBottom - vTop);
            TGalleryContent.FillPivot(oPivot.Pivot);
            TsgcWinFormsPivotFieldList oFields = new TsgcWinFormsPivotFieldList();
            DoPlace(oFields, FPage, 708, vTop, 200, vBottom - vTop);
            oFields.PivotGrid = oPivot;
        }
```
