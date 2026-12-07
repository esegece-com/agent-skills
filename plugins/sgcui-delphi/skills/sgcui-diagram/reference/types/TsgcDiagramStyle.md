# TsgcDiagramStyle

kind: class
unit: sgcDiagram_Model

## Overview

Every node and connector has a Style, and the document has a NodeStyle and a ConnectorStyle. A colour or a size left at 0 comes from the document style, and a colour still 0 there comes from the theme, so a diagram follows a theme change unless its colours are set.

### Example

```pascal
uses
  sgcUICore_Theme, sgcDiagram_Types, sgcDiagram_Model;

procedure ApplyHouseStyle(aDocument: TsgcDiagramDocument);
begin
  aDocument.NodeStyle.Fill := sgcUIARGB($FF, $E3, $F2, $FD);
  aDocument.NodeStyle.Stroke := sgcUIARGB($FF, $15, $65, $C0);
  aDocument.NodeStyle.CornerRadius := 6;
  aDocument.NodeStyle.Text.Bold := True;
  aDocument.ConnectorStyle.StrokeWidth := 2;
end;

procedure MarkAsError(aNode: TsgcDiagramNode);
begin
  aNode.Style.Fill := sgcUIARGB($FF, $E5, $39, $35);
  aNode.Style.Text.Color := sgcUIARGB($FF, $FF, $FF, $FF);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Fill: TsgcUIColor` | `TsgcUIColor` | The fill colour, a TsgcUIColor (build one with sgcUIARGB). |
| `Stroke: TsgcUIColor` | `TsgcUIColor` | The outline or line colour. |
| `StrokeWidth: Double` | `Double` | The outline or line width in world units, 1 by default. |
| `Dash: TsgcDiagramDash` | `TsgcDiagramDash` | dgdSolid (default), dgdDash or dgdDot. |
| `CornerRadius: Double` | `Double` | The corner radius of rectangles and round rectangles. |
| `Text: TsgcUITextStyle` | `TsgcUITextStyle` | The text style: Size, Bold and Color. |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```

