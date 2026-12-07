# TsgcLayoutEngine

kind: class
unit: sgcEditors_Layout_Engine

## Properties

| Delphi | Type |
| --- | --- |
| `LineHeight: Double (read-only)` | `Double` |
| `RightToLeft: Boolean (read-only)` | `Boolean` |
| `ContentHeight: Double (read-only)` | `Double` |

## Methods

```pascal
procedure Arrange(aModel: TsgcLayoutModel; aMeasure: TsgcUICanvas; const aFont: TsgcUIFontStyle; aWidth, aHeight: Double; aRightToLeft: Boolean);
procedure PreferredSize(aModel: TsgcLayoutModel; aMeasure: TsgcUICanvas; const aFont: TsgcUIFontStyle; aWidth: Double; out aPrefWidth, aPrefHeight: Double);
function HitTest(aModel: TsgcLayoutModel; aX, aY: Double; out aItem: TsgcLayoutItem; out aPart: TsgcLayoutPart; out aTab: Integer): Boolean;
function Snap(aValue, aScale: Double): Integer;
function SplitterMove(aSplitter: TsgcLayoutItem; aDelta: Double): Boolean;
procedure OffsetItems(aModel: TsgcLayoutModel; aDX, aDY: Double);
```

