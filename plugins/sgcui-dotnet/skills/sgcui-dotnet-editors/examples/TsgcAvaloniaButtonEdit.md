# TsgcAvaloniaButtonEdit - Example

From the shipped demo `Suite\ThemeGallery\Avalonia\TGallerySample.cs`, trimmed to the parts that touch
`TsgcAvaloniaButtonEdit`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Media;
using Avalonia.Media.Immutable;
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
            TsgcAvaloniaButtonEdit oButton = new TsgcAvaloniaButtonEdit();
            DoPlace(oButton, aX + 96, aY, 280, 30);
            oButton.Text = TGalleryData.Customers[0];
            oButton.Buttons.Add().Kind = TsgcEditorButtonKind.ebkEllipsis;

            DoLabel("Phone", aX, aY + 52, 90);
            TsgcAvaloniaMaskEdit oMask = new TsgcAvaloniaMaskEdit();
            DoPlace(oMask, aX + 96, aY + 46, 280, 30);
            oMask.EditMask = "(999) 000-0000";
            oMask.Text = "(555) 123-4567";

            DoLabel("Quantity", aX, aY + 98, 90);
            TsgcAvaloniaSpinEdit oSpin = new TsgcAvaloniaSpinEdit();
            DoPlace(oSpin, aX + 96, aY + 92, 140, 30);
            oSpin.MaxValue = 100;
            oSpin.Value = 12;

            DoLabel("Discount", aX, aY + 144, 90);
            TsgcAvaloniaRangeSlider oSlider = new TsgcAvaloniaRangeSlider();
            DoPlace(oSlider, aX + 96, aY + 138, 280, 30);
            oSlider.Min = 0;
            oSlider.Max = 100;
            oSlider.Value = 35;

            TsgcAvaloniaCheckGroup oChecks = new TsgcAvaloniaCheckGroup();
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
            TsgcAvaloniaNavigationBar oNav = new TsgcAvaloniaNavigationBar();
            DoPlace(oNav, 16, 16, 220, vBottom - 16);
            oNav.Mode = TsgcNavigationMode.nbmAccordion;
            TGalleryContent.FillNavigation(oNav.Items);
            oNav.SelectedIndex = 1;

            // ribbon: the Home tab with three groups (Registered edition, the
            // Community edition keeps its place free so the other controls do not move)
            double vTop = 16 + CS_RIBBON_SLOT;
#if !SGC_COMMUNITY
            TsgcAvaloniaRibbon oRibbon = new TsgcAvaloniaRibbon();
            TGalleryContent.FillRibbon(oRibbon.Model);
            double vRibbonH = oRibbon.Model.PreferredHeight();
            DoPlace(oRibbon, 252, 16, TGalleryData.CS_SAMPLE_W - 268, vRibbonH);
            vTop = Math.Max(vTop, 16 + vRibbonH + 8);
#else
            DoLabel("Ribbon: Registered edition", 252, 16, 400);
#endif

            // toolbar: buttons, a separator, a toggle and a drop down
            TsgcAvaloniaToolbar oToolbar = new TsgcAvaloniaToolbar();
            DoPlace(oToolbar, 252, vTop, TGalleryData.CS_SAMPLE_W - 268, 40);
            TGalleryContent.FillToolbar(oToolbar.Items);
            vTop += 40 + 16;

            // wizard: three steps, the second one active
            TsgcAvaloniaWizard oWizard = new TsgcAvaloniaWizard();
            DoPlace(oWizard, 252, vTop, 440, 290);
            oWizard.ShowCancel = true;
            oWizard.AddPage("Account").Description = "The login of the customer";
            TsgcAvaloniaWizardPage oStep = oWizard.AddPage("Address");
            oStep.Description = "Where the orders are shipped";
            Canvas oStepPanel = new Canvas();
            oStep.Child = oStepPanel;
            DoLabel(oStepPanel, "Street", 16, 22, 80);
            TsgcAvaloniaButtonEdit oEdit = new TsgcAvaloniaButtonEdit();
            DoPlace(oEdit, oStepPanel, 100, 16, 260, 30);
            oEdit.Text = "1 Microsoft Way";
            DoLabel(oStepPanel, "City", 16, 68, 80);
            oEdit = new TsgcAvaloniaButtonEdit();
            DoPlace(oEdit, oStepPanel, 100, 62, 260, 30);
            oEdit.Text = "Redmond";
            oWizard.AddPage("Confirm").Description = "Review and finish";
            oWizard.GoToPage(1);

            // validation: two fields checked by hand, the summary lists the errors
            DoLabel("Name", 252, vTop + 312, 90);
            TsgcAvaloniaButtonEdit oName = new TsgcAvaloniaButtonEdit();
            DoPlace(oName, 348, vTop + 306, 260, 30);
            oName.TextHint = "Customer name";
            DoLabel("E-mail", 252, vTop + 358, 90);
            TsgcAvaloniaButtonEdit oMail = new TsgcAvaloniaButtonEdit();
            DoPlace(oMail, 348, vTop + 352, 260, 30);
            oMail.Text = TGalleryContent.CS_MAIL_TEXT;
            FValidator = new TsgcAvaloniaValidator();
            FValidator.AutoDiscover = false;
            FValidator.Trigger = TsgcUIValidationTrigger.uvtManual;
            FValidator.FocusFirstInvalid = false;
            FValidator.Container = FPage;
            FValidator.Rules.Add(new TsgcAvaloniaValidationRule { Control = oName,
                Kind = TsgcUIValidationRuleKind.uvrRequired, ErrorMessage = TGalleryContent.CS_NAME_ERROR });
            FValidator.Rules.Add(new TsgcAvaloniaValidationRule { Control = oMail,
                Kind = TsgcUIValidationRuleKind.uvrEmail, ErrorMessage = TGalleryContent.CS_MAIL_ERROR });
            TsgcAvaloniaValidationSummary oSummary = new TsgcAvaloniaValidationSummary();
            DoPlace(oSummary, 252, vTop + 398, 440, vBottom - vTop - 398);
            oSummary.Validator = FValidator;

            // pivot grid with its field list
            TsgcAvaloniaPivotGrid oPivot = new TsgcAvaloniaPivotGrid();
            DoPlace(oPivot, 924, vTop, TGalleryData.CS_SAMPLE_W - 940, vBottom - vTop);
            TGalleryContent.FillPivot(oPivot.Pivot);
            TsgcAvaloniaPivotFieldList oFields = new TsgcAvaloniaPivotFieldList();
            DoPlace(oFields, 708, vTop, 200, vBottom - vTop);
            oFields.PivotGrid = oPivot;
        }
```
