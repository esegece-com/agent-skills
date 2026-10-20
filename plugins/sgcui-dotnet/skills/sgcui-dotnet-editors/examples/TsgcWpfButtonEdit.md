# TsgcWpfButtonEdit - Example

From the shipped demo `Suite\ThemeGallery\Wpf\TGallerySample.cs`, trimmed to the parts that touch
`TsgcWpfButtonEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcEditors;
using esegece.sgcGauges;
using esegece.sgcGrid;
using esegece.sgcMaps;
using esegece.sgcNavigation;
using esegece.sgcPDF;
using esegece.sgcPivotGrid;
using esegece.sgcPlanner;
using esegece.sgcToolbar;
using esegece.sgcUICore;
using esegece.sgcWizard;

        private void DoBuildEditors(double aX, double aY)
        {
            DoLabel("Customer", aX, aY + 6, 90);
            TsgcWpfButtonEdit oButton = new TsgcWpfButtonEdit();
            DoPlace(oButton, aX + 96, aY, 280, 30);
            oButton.Text = TGalleryData.Customers[0];
            oButton.Buttons.Add().Kind = TsgcEditorButtonKind.ebkEllipsis;

            DoLabel("Phone", aX, aY + 52, 90);
            TsgcWpfMaskEdit oMask = new TsgcWpfMaskEdit();
            DoPlace(oMask, aX + 96, aY + 46, 280, 30);
            oMask.EditMask = "(999) 000-0000";
            oMask.Text = "(555) 123-4567";

            DoLabel("Quantity", aX, aY + 98, 90);
            TsgcWpfSpinEdit oSpin = new TsgcWpfSpinEdit();
            DoPlace(oSpin, aX + 96, aY + 92, 140, 30);
            oSpin.MaxValue = 100;
            oSpin.Value = 12;

            DoLabel("Discount", aX, aY + 144, 90);
            TsgcWpfRangeSlider oSlider = new TsgcWpfRangeSlider();
            DoPlace(oSlider, aX + 96, aY + 138, 280, 30);
            oSlider.Min = 0;
            oSlider.Max = 100;
            oSlider.Value = 35;

            TsgcWpfCheckGroup oChecks = new TsgcWpfCheckGroup();
            DoPlace(oChecks, aX, aY + 186, 376, 120);
            oChecks.Caption = "Channels";
            oChecks.Columns = 2;
            foreach (string vChannel in TGalleryData.Channels)
                oChecks.Items.Add(vChannel);
            oChecks.SetChecked(0, true);
            oChecks.SetChecked(2, true);
        }

        private void DoBuildControls()
        {
            double vBottom = TGalleryContent.CS_PAGE_H - 16;
            // navigation bar: an accordion with two groups and a badge
            TsgcWpfNavigationBar oNav = new TsgcWpfNavigationBar();
            DoPlace(oNav, 16, 16, 220, vBottom - 16);
            oNav.Mode = TsgcNavigationMode.nbmAccordion;
            TGalleryContent.FillNavigation(oNav.Items);
            oNav.SelectedIndex = 1;

            // ribbon: the Home tab with three groups (Registered edition, the
            // Community edition keeps its place free so the other controls do not move)
            double vTop = 16 + CS_RIBBON_SLOT;
#if !SGC_COMMUNITY
            TsgcWpfRibbon oRibbon = new TsgcWpfRibbon();
            TGalleryContent.FillRibbon(oRibbon.Model);
            double vRibbonH = oRibbon.Model.PreferredHeight();
            DoPlace(oRibbon, 252, 16, TGalleryData.CS_SAMPLE_W - 268, vRibbonH);
            vTop = Math.Max(vTop, 16 + vRibbonH + 8);
#else
            DoLabel("Ribbon: Registered edition", 252, 16, 400);
#endif

            // toolbar: buttons, a separator, a toggle and a drop down
            TsgcWpfToolbar oToolbar = new TsgcWpfToolbar();
            DoPlace(oToolbar, 252, vTop, TGalleryData.CS_SAMPLE_W - 268, 40);
            TGalleryContent.FillToolbar(oToolbar.Items);
            vTop += 40 + 16;

            // wizard: three steps, the second one active
            TsgcWpfWizard oWizard = new TsgcWpfWizard();
            DoPlace(oWizard, 252, vTop, 440, 290);
            oWizard.ShowCancel = true;
            oWizard.AddPage("Account").Description = "The login of the customer";
            TsgcWpfWizardPage oStep = oWizard.AddPage("Address");
            oStep.Description = "Where the orders are shipped";
            Canvas oStepPanel = new Canvas();
            oStep.Content = oStepPanel;
            DoLabel(oStepPanel, "Street", 16, 22, 80);
            TsgcWpfButtonEdit oEdit = new TsgcWpfButtonEdit();
            DoPlace(oEdit, oStepPanel, 100, 16, 260, 30);
            oEdit.Text = "1 Microsoft Way";
            DoLabel(oStepPanel, "City", 16, 68, 80);
            oEdit = new TsgcWpfButtonEdit();
            DoPlace(oEdit, oStepPanel, 100, 62, 260, 30);
            oEdit.Text = "Redmond";
            oWizard.AddPage("Confirm").Description = "Review and finish";
            oWizard.GoToPage(1);

            // validation: two fields checked by hand, the summary lists the errors
            DoLabel("Name", 252, vTop + 312, 90);
            TsgcWpfButtonEdit oName = new TsgcWpfButtonEdit();
            DoPlace(oName, 348, vTop + 306, 260, 30);
            oName.TextHint = "Customer name";
            DoLabel("E-mail", 252, vTop + 358, 90);
            TsgcWpfButtonEdit oMail = new TsgcWpfButtonEdit();
            DoPlace(oMail, 348, vTop + 352, 260, 30);
            oMail.Text = TGalleryContent.CS_MAIL_TEXT;
            FValidator = new TsgcWpfValidator();
            FValidator.AutoDiscover = false;
            FValidator.Trigger = TsgcUIValidationTrigger.uvtManual;
            FValidator.FocusFirstInvalid = false;
            FValidator.Container = FPage;
            FValidator.Rules.Add(new TsgcWpfValidationRule { Control = oName,
                Kind = TsgcUIValidationRuleKind.uvrRequired, ErrorMessage = TGalleryContent.CS_NAME_ERROR });
            FValidator.Rules.Add(new TsgcWpfValidationRule { Control = oMail,
                Kind = TsgcUIValidationRuleKind.uvrEmail, ErrorMessage = TGalleryContent.CS_MAIL_ERROR });
            TsgcWpfValidationSummary oSummary = new TsgcWpfValidationSummary();
            DoPlace(oSummary, 252, vTop + 398, 440, vBottom - vTop - 398);
            oSummary.Validator = FValidator;

            // pivot grid with its field list
            TsgcWpfPivotGrid oPivot = new TsgcWpfPivotGrid();
            DoPlace(oPivot, 924, vTop, TGalleryData.CS_SAMPLE_W - 940, vBottom - vTop);
            TGalleryContent.FillPivot(oPivot.Pivot);
            TsgcWpfPivotFieldList oFields = new TsgcWpfPivotFieldList();
            DoPlace(oFields, 708, vTop, 200, vBottom - vTop);
            oFields.PivotGrid = oPivot;
        }
```
