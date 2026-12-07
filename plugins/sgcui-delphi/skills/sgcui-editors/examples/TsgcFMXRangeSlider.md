# TsgcFMXRangeSlider - Example

Extracted from `uEditorValues.pas` in the **Editors/FMX/00.QuickStart/02.EditorValues** demo: the interface `uses` clause, the `TsgcFMXRangeSlider` instance declarations and the routines that use them.

API reference: [TsgcFMXRangeSlider](../reference/api/TsgcFMXRangeSlider.md)
Source demo: `Editors/FMX/00.QuickStart/02.EditorValues` (file `uEditorValues.pas`)

```pascal
uses
  System.Types, System.UITypes, System.Variants, FMX.Types, FMX.Graphics,
  FMX.Dialogs, FMX.Controls.Presentation, System.SysUtils, System.Classes,
  FMX.Controls, FMX.Forms, FMX.StdCtrls,
  // sgc
  sgcEditors_FMX, sgcEditors_FMX_Date, sgcEditors_FMX_Value,
  sgcEditors_FMX_Mask;

    sldDiscount: TsgcFMXRangeSlider;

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
  lblTotal.Text := FormatFloat('#,##0.00', vTotal);
  lblSummary.Text := Format('%d x %s less %d%%, delivered on %s',
    [Round(spnQuantity.Value), FormatFloat('#,##0.00', curPrice.Value),
    Round(sldDiscount.Value), DateToStr(dtpDelivery.Date)]);
end;

```

