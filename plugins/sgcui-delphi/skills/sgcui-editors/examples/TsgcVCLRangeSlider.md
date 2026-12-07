# TsgcVCLRangeSlider - Example

Extracted from `uEditorValues.pas` in the **Editors/Delphi/00.QuickStart/02.EditorValues** demo: the interface `uses` clause, the `TsgcVCLRangeSlider` instance declarations and the routines that use them.

API reference: [TsgcVCLRangeSlider](../reference/api/TsgcVCLRangeSlider.md)
Source demo: `Editors/Delphi/00.QuickStart/02.EditorValues` (file `uEditorValues.pas`)

```pascal
uses
  SysUtils, Classes, Controls, Forms, StdCtrls,
  // sgc
  sgcEditors_VCL, sgcEditors_VCL_Date, sgcEditors_VCL_Value,
  sgcEditors_VCL_Mask;

    sldDiscount: TsgcVCLRangeSlider;

procedure TfrmEditorValues.DoStartValues;
begin
  { writing Value (or Date) changes what the editor shows and fires its
    OnChange, so EditorChange runs and the total follows }
  spnQuantity.Value := 4;
  curPrice.Value := 249.90;
  sldDiscount.Value := 10;
  dtpDelivery.Date := Date + 7;
end;

procedure TfrmEditorValues.EditorChange(Sender: TObject);
var
  vTotal: Currency;
begin
  { read the values back: every editor exposes a typed Value }
  vTotal := spnQuantity.Value * curPrice.Value *
    (100 - sldDiscount.Value) / 100;
  lblTotal.Caption := FormatFloat('#,##0.00', vTotal);
  lblSummary.Caption := Format('%d x %s less %d%%, delivered on %s',
    [Round(spnQuantity.Value), FormatFloat('#,##0.00', curPrice.Value),
    Round(sldDiscount.Value), DateToStr(dtpDelivery.Date)]);
end;

```

