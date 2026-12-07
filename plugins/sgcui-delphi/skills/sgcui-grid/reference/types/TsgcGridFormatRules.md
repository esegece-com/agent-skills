# TsgcGridFormatRules

kind: class
unit: sgcGrid_Format

## Overview

The collection of TsgcGridFormatRule items, published as FormatRules by the grids and by TsgcGridRenderOptions.

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcGridFormatRule` | [TsgcGridFormatRule](./TsgcGridFormatRule.md) |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | A rule changed. |

## Methods

```pascal
function Add: TsgcGridFormatRule;
function Add(const aFieldName: string; aOperator: TsgcGridFormatOperator; const aValue: string; aBackColor: TsgcUIColor; aForeColor: TsgcUIColor = 0; aBold: Boolean = False): TsgcGridFormatRule;
function Prepare(aColumns: TsgcGridColumns): Boolean;
procedure EvaluateRow(aData: TsgcGridData; aRow: Integer);
function ApplyToCell(aCol: Integer; var aBack, aFore: TsgcUIColor; var aBold: Boolean): Boolean;
function ApplyToCell(aCol: Integer; var aStyle: TsgcGridRuleStyle): Boolean;
function AddIconSet(const aFieldName: string; aSet: TsgcGridIconSet; const aHigh, aLow: string): TsgcGridFormatRule;
function AddDataBar(const aFieldName: string; aBarColor: TsgcUIColor = 0): TsgcGridFormatRule;
function AddColorScale(const aFieldName: string; aMinColor, aMaxColor: TsgcUIColor; aMidColor: TsgcUIColor = 0): TsgcGridFormatRule;
```

| Methods | Description |
| --- | --- |
| `Add` | Adds an empty rule. |
| `Prepare` | Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule. |
| `EvaluateRow` | Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule. |
| `ApplyToCell` | Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule. |
| `AddIconSet` | Adds three StopOnMatch rules with the icons of aSet (gisArrows3, gisTrafficLights3, gisFlags3, gisSymbols3): values from aHigh get the first icon, values from aLow the second and lower values the third. Returns the first rule. |
| `AddDataBar` | Adds a data bar rule (Kind gfkDataBar) on one column; aBarColor is optional, 0 uses the blue of Excel. See Data Bars and Colour Scales. |
| `AddColorScale` | Adds a colour scale rule (Kind gfkColorScale) on one column; aMidColor is optional, 0 makes a two colour scale. |

## Method details

### Add

Adds an empty rule.

```pascal
function Add: TsgcGridFormatRule;
function Add(const aFieldName: string; aOperator: TsgcGridFormatOperator; const aValue: string; aBackColor: TsgcUIColor; aForeColor: TsgcUIColor = 0; aBold: Boolean = False): TsgcGridFormatRule;
```

```cpp
TsgcGridFormatRule * __fastcall Add();
TsgcGridFormatRule * __fastcall Add(const UnicodeString aFieldName, TsgcGridFormatOperator aOperator, const UnicodeString aValue, TsgcUIColor aBackColor, TsgcUIColor aForeColor = 0, bool aBold = False);
```

**Returns:** TsgcGridFormatRule

### Prepare

Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule.

```pascal
function Prepare(aColumns: TsgcGridColumns): Boolean;
```

```cpp
bool __fastcall Prepare(TsgcGridColumns * aColumns);
```

### EvaluateRow

Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule.

```pascal
procedure EvaluateRow(aData: TsgcGridData; aRow: Integer);
```

```cpp
void __fastcall EvaluateRow(TsgcGridData * aData, int aRow);
```

### ApplyToCell

Used by the renderer while it paints. The ApplyToCell overload with a TsgcGridRuleStyle also returns the font styles and the icon of the last matching rule.

```pascal
function ApplyToCell(aCol: Integer; var aBack, aFore: TsgcUIColor; var aBold: Boolean): Boolean;
function ApplyToCell(aCol: Integer; var aStyle: TsgcGridRuleStyle): Boolean;
```

```cpp
bool __fastcall ApplyToCell(int aCol, TsgcUIColor &aBack, TsgcUIColor &aFore, bool &aBold);
bool __fastcall ApplyToCell(int aCol, TsgcGridRuleStyle &aStyle);
```

### AddIconSet

Adds three StopOnMatch rules with the icons of aSet (gisArrows3, gisTrafficLights3, gisFlags3, gisSymbols3): values from aHigh get the first icon, values from aLow the second and lower values the third. Returns the first rule.

```pascal
function AddIconSet(const aFieldName: string; aSet: TsgcGridIconSet; const aHigh, aLow: string): TsgcGridFormatRule;
```

```cpp
TsgcGridFormatRule * __fastcall AddIconSet(const UnicodeString aFieldName, TsgcGridIconSet aSet, const UnicodeString aHigh, const UnicodeString aLow);
```

**Returns:** TsgcGridFormatRule

### AddDataBar

Adds a data bar rule (Kind gfkDataBar) on one column; aBarColor is optional, 0 uses the blue of Excel. See Data Bars and Colour Scales.

```pascal
function AddDataBar(const aFieldName: string; aBarColor: TsgcUIColor = 0): TsgcGridFormatRule;
```

```cpp
TsgcGridFormatRule * __fastcall AddDataBar(const UnicodeString aFieldName, TsgcUIColor aBarColor = 0);
```

**Returns:** TsgcGridFormatRule

### AddColorScale

Adds a colour scale rule (Kind gfkColorScale) on one column; aMidColor is optional, 0 makes a two colour scale.

```pascal
function AddColorScale(const aFieldName: string; aMinColor, aMaxColor: TsgcUIColor; aMidColor: TsgcUIColor = 0): TsgcGridFormatRule;
```

```cpp
TsgcGridFormatRule * __fastcall AddColorScale(const UnicodeString aFieldName, TsgcUIColor aMinColor, TsgcUIColor aMaxColor, TsgcUIColor aMidColor = 0);
```

**Returns:** TsgcGridFormatRule

