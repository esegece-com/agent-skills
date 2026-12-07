# TsgcToolbarModel

kind: class
unit: sgcToolbar_Model

## Overview

**Unit:** sgcToolbar_Model

**TsgcToolbarModel** is the framework neutral model of a toolbar. Every toolbar owns one, available through its **Model** property, and a model created in code draws a toolbar with no window. Sizes are logical pixels. Layout multiplies them by the scale, and every computed rectangle is in device pixels.

### Example

Layout and HitTest without a control, as a test or a server does.

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcToolbar_Model;

var
  oModel: TsgcToolbarModel;
  vMeasure: TsgcToolbarMeasureEvent;
  vIndex: Integer;
begin
  oModel := TsgcToolbarModel.Create;
  try
    oModel.BeginUpdate;
    try
      oModel.ShowCaptions := False;
      oModel.ButtonSize := 28;
      oModel.Items.Add.Caption := 'Cut';
      oModel.Items.Add.Caption := 'Copy';
      oModel.Items.Add.Caption := 'Paste';
      oModel.Items[0].Glyph := 'X';
      oModel.Items[1].Glyph := 'C';
      oModel.Items[2].Glyph := 'V';
    finally
      oModel.EndUpdate;
    end;
    // nil measures the text with an estimate; a TsgcUICanvas measures it exactly
    vMeasure := nil;
    oModel.Layout(200, 40, 1, vMeasure);
    vIndex := oModel.HitTest(50, 20);
    if vIndex >= 0 then
      WriteLn('hit ', oModel.Items[vIndex].Caption, ' from x=',
        oModel.Items[vIndex].BoundsRect.Left:0:0);
    WriteLn('overflow items: ', oModel.OverflowCount);
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `HotIndex: Integer` | `Integer` | The interaction state: an item index, CS_TOOLBAR_HIT_OVERFLOW for the overflow button, or -1. |
| `PressedIndex: Integer` | `Integer` | The interaction state: an item index, CS_TOOLBAR_HIT_OVERFLOW for the overflow button, or -1. |
| `FocusedIndex: Integer` | `Integer` | The interaction state: an item index, CS_TOOLBAR_HIT_OVERFLOW for the overflow button, or -1. |
| `HasOverflow: Boolean (read-only)` | `Boolean` | True when the last layout moved items into the overflow list. |
| `OverflowRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | The overflow button of the last layout, in device pixels. |
| `OverflowCount: Integer (read-only)` | `Integer` | The number of items in the overflow list. |
| `OverflowItem[Index: Integer]: TsgcToolbarItem (read-only)` | [TsgcToolbarItem](./TsgcToolbarItem.md) | An item of the overflow list. |
| `Owner: TPersistent` | `TPersistent` | The component that owns the model, used for the name path at design time. |
| `CommandSource: TsgcToolbarCommandSource (read-only)` | [TsgcToolbarCommandSource](./TsgcToolbarCommandSource.md) |  |
| `Items: TsgcToolbarItems` | [TsgcToolbarItems](./TsgcToolbarItems.md) | The published properties of the toolbar, see TsgcVCLToolbar. |
| `ShowCaptions: Boolean` | `Boolean` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `ButtonSize: Integer` | `Integer` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `Spacing: Integer` | `Integer` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `Padding: Integer` | `Integer` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The published properties of the toolbar, see TsgcVCLToolbar. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The published properties of the toolbar, see TsgcVCLToolbar. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | The model changed. The bars repaint on it. |
| `OnGetImage: TsgcToolbarImageEvent` | [TsgcToolbarImageEvent](./TsgcToolbarImageEvent.md) | Returns the image of an ImageIndex as a TsgcUIImage for Render and the headless output. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
function GetAccent: TsgcUIColor;
function ShowsCaption(aItem: TsgcToolbarItem): Boolean;
function HasIcon(aItem: TsgcToolbarItem): Boolean;
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): Integer;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Groups changes into a single OnChange. |
| `EndUpdate` | Groups changes into a single OnChange. |
| `GetAccent` | AccentColor, or the accent of the theme when it is 0. |
| `ShowsCaption` | True when the item draws its caption: ShowCaptions, or the item has no icon. |
| `HasIcon` | True when the item has a Glyph or an ImageIndex. |
| `Layout` | Computes the item rectangles for a bar of aWidth by aHeight device pixels. aMeasure (a TsgcToolbarMeasureEvent) or aCanvas measures the text; a nil measure uses an estimate of 0.55 times the font size per character. Spacers share the free width. With the overflow menu the items that do not fit move to the overflow list, otherwise they are clipped. |
| `HitTest` | The item at a point of the last layout, CS_TOOLBAR_HIT_OVERFLOW or CS_TOOLBAR_HIT_NONE. |
| `Render` | Paints the bar on an sgcUICore canvas, using OnGetImage for the images. |
| `SaveToPNG` | Writes the bar as an image. See Headless rendering. |
| `SaveToSVG` | Writes the bar as an image. See Headless rendering. |

## Method details

### BeginUpdate

Groups changes into a single OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Groups changes into a single OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### GetAccent

AccentColor, or the accent of the theme when it is 0.

```pascal
function GetAccent: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall GetAccent();
```

**Returns:** TsgcUIColor

### ShowsCaption

True when the item draws its caption: ShowCaptions, or the item has no icon.

```pascal
function ShowsCaption(aItem: TsgcToolbarItem): Boolean;
```

```cpp
bool __fastcall ShowsCaption(TsgcToolbarItem * aItem);
```

**Returns:** Boolean

### HasIcon

True when the item has a Glyph or an ImageIndex.

```pascal
function HasIcon(aItem: TsgcToolbarItem): Boolean;
```

```cpp
bool __fastcall HasIcon(TsgcToolbarItem * aItem);
```

**Returns:** Boolean

### Layout

Computes the item rectangles for a bar of aWidth by aHeight device pixels. aMeasure (a TsgcToolbarMeasureEvent) or aCanvas measures the text; a nil measure uses an estimate of 0.55 times the font size per character. Spacers share the free width. With the overflow menu the items that do not fit move to the overflow list, otherwise they are clipped.

```pascal
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcToolbarMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
```

```cpp
void __fastcall Layout(int aWidth, int aHeight, double aScale, TsgcToolbarMeasureEvent aMeasure);
void __fastcall Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas * aCanvas);
```

### HitTest

The item at a point of the last layout, CS_TOOLBAR_HIT_OVERFLOW or CS_TOOLBAR_HIT_NONE.

```pascal
function HitTest(aX, aY: Double): Integer;
```

```cpp
int __fastcall HitTest(double aX, double aY);
```

**Returns:** Integer

### Render

Paints the bar on an sgcUICore canvas, using OnGetImage for the images.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale = 1);
```

### SaveToPNG

Writes the bar as an image. See Headless rendering.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveToSVG

Writes the bar as an image. See Headless rendering.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

