# TsgcPDFBarcodeFMX - Example

Extracted from `frmMainFMX.pas` in the **PDF/Delphi/PDFBarcodeControlsFMX** demo: the interface `uses` clause, the `TsgcPDFBarcodeFMX` instance declarations and the routines that use them.

API reference: [TsgcPDFBarcodeFMX](../reference/api/TsgcPDFBarcodeFMX.md)
Source demo: `PDF/Delphi/PDFBarcodeControlsFMX` (file `frmMainFMX.pas`)

```pascal
uses
  System.SysUtils, System.Types, System.UITypes, System.Classes, System.Math,
  System.IOUtils,
  FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs,
  FMX.StdCtrls, FMX.Objects, FMX.Layouts, FMX.ListBox, FMX.Memo,
  FMX.ScrollBox, FMX.Edit, FMX.EditBox, FMX.SpinBox,
  FMX.Controls.Presentation,
  // sgc
  sgcPDF_Document, sgcPDF_Fonts, sgcPDF_Barcodes, sgcPDF_Barcode_Symbol,
  sgcPDF_Barcode_FMX;

  oBarcode: TsgcPDFBarcodeFMX;

procedure TformMainFMX.DoCreateCells;
var
  vType: TsgcPDFBarcodeType;
  oCell: TRectangle;
  oName: TLabel;
  oBarcode: TsgcPDFBarcodeFMX;
begin
  for vType := Low(TsgcPDFBarcodeType) to High(TsgcPDFBarcodeType) do
  begin
    oCell := TRectangle.Create(Self);
    oCell.Parent := grdCells;
    oCell.Margins.Rect := RectF(4, 4, 4, 4);
    oCell.Stroke.Kind := TBrushKind.None;
    oCell.Fill.Color := CS_CELL_COLOR;
    oCell.HitTest := False;
    // a symbol that does not fit at one pixel per module overflows its
    // control, the cell clips it like the VCL parent window does
    oCell.ClipChildren := True;
    FCells[vType] := oCell;
    // the symbology name above the control and its status below it
    oName := TLabel.Create(Self);
    oName.Parent := oCell;
    oName.Align := TAlignLayout.Top;
    oName.Height := 20;
    oName.Margins.Rect := RectF(6, 2, 6, 0);
    oName.StyledSettings := oName.StyledSettings - [TStyledSetting.Style];
    oName.TextSettings.Font.Style := [TFontStyle.fsBold];
    oName.Text := CS_NAMES[vType];
    FStatus[vType] := TLabel.Create(Self);
    FStatus[vType].Parent := oCell;
    FStatus[vType].Align := TAlignLayout.Bottom;
    FStatus[vType].Height := 20;
    FStatus[vType].Margins.Rect := RectF(6, 0, 6, 2);
    FStatus[vType].StyledSettings := FStatus[vType].StyledSettings -
      [TStyledSetting.FontColor];
    FStatus[vType].Trimming := TTextTrimming.Character;
    oBarcode := TsgcPDFBarcodeFMX.Create(Self);
    oBarcode.Parent := oCell;
    oBarcode.Align := TAlignLayout.Client;
    oBarcode.Margins.Rect := RectF(6, 2, 6, 2);
    oBarcode.Symbology := vType;
    oBarcode.Tag := Ord(vType);
    oBarcode.HitTest := True;
    oBarcode.Cursor := crHandPoint;
    oBarcode.OnClick := DoBarcodeClick;
    oBarcode.OnError := DoBarcodeError;
    FBarcodes[vType] := oBarcode;
  end;
end;

procedure TformMainFMX.DoDrawSymbol(aPage: TsgcPDFPage;
  aControl: TsgcPDFBarcodeFMX; aLeft, aBottom, aWidth, aHeight: Double);
begin
  // TAlphaColor is $AARRGGBB, DrawToPDF takes $RRGGBB and ignores the alpha
  // byte. The symbol of the control draws itself: the same modules,
  // rotation, quiet zone, bar height and text line as the control, fitted
  // in the cell.
  aControl.Symbol.DrawToPDF(aPage, aLeft, aBottom, aWidth, aHeight,
    aControl.BarColor, aControl.Color, sfHelvetica);
end;

```

