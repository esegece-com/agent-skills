# TsgcToolbarModel

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Overview

**Unit:** sgcToolbar_Model

**TsgcToolbarModel** is the framework neutral model of a toolbar. Every toolbar owns one, available through its **Model** property, and a model created in code draws a toolbar with no window. Sizes are logical pixels. Layout multiplies them by the scale, and every computed rectangle is in device pixels.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `int ButtonSize { get; set; }` | `int` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `TsgcToolbarCommandSource CommandSource { get; }` | [TsgcToolbarCommandSource](TsgcToolbarCommandSource.md) | |
| `int FocusedIndex { get; set; }` | `int` | The interaction state: an item index, CS_TOOLBAR_HIT_OVERFLOW for the overflow button, or -1. |
| `bool HasOverflow { get; }` | `bool` | True when the last layout moved items into the overflow list. |
| `int HotIndex { get; set; }` | `int` | The interaction state: an item index, CS_TOOLBAR_HIT_OVERFLOW for the overflow button, or -1. |
| `TsgcToolbarItems Items { get; set; }` | [TsgcToolbarItems](TsgcToolbarItems.md) | The published properties of the toolbar, see TsgcVCLToolbar. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | The model changed. The bars repaint on it. |
| `TsgcToolbarImageEvent OnGetImage { get; set; }` | [TsgcToolbarImageEvent](TsgcToolbarImageEvent.md) | Returns the image of an ImageIndex as a TsgcUIImage for Render and the headless output. |
| `int OverflowCount { get; }` | `int` | The number of items in the overflow list. |
| `TsgcUIRect OverflowRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | The overflow button of the last layout, in device pixels. |
| `object Owner { get; set; }` | `object` | The component that owns the model, used for the name path at design time. |
| `int Padding { get; set; }` | `int` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `int PressedIndex { get; set; }` | `int` | The interaction state: an item index, CS_TOOLBAR_HIT_OVERFLOW for the overflow button, or -1. |
| `bool ShowCaptions { get; set; }` | `bool` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `int Spacing { get; set; }` | `int` | The published properties of the toolbar, see TsgcVCLToolbar. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | The published properties of the toolbar, see TsgcVCLToolbar. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `void BeginUpdate()` | `void` | Groups changes into a single OnChange. |
| `void EndUpdate()` | `void` | Groups changes into a single OnChange. |
| `uint GetAccent()` | `uint` | AccentColor, or the accent of the theme when it is 0. |
| `bool HasIcon(TsgcToolbarItem aItem)` | `bool` | True when the item has a Glyph or an ImageIndex. |
| `int HitTest(double aX, double aY)` | `int` | The item at a point of the last layout, CS_TOOLBAR_HIT_OVERFLOW or CS_TOOLBAR_HIT_NONE. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` | Computes the item rectangles for a bar of aWidth by aHeight device pixels. aMeasure (a TsgcToolbarMeasureEvent) or aCanvas measures the text; a nil measure uses an estimate of 0.55 times the font size per character. Spacers share the free width. With the overflow menu the items that do not fit move to the overflow list, otherwise they are clipped. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcToolbarMeasureEvent aMeasure)` | `void` | Computes the item rectangles for a bar of aWidth by aHeight device pixels. aMeasure (a TsgcToolbarMeasureEvent) or aCanvas measures the text; a nil measure uses an estimate of 0.55 times the font size per character. Spacers share the free width. With the overflow menu the items that do not fit move to the overflow list, otherwise they are clipped. |
| `TsgcToolbarItem OverflowItem(int Index)` | [TsgcToolbarItem](TsgcToolbarItem.md) | An item of the overflow list. |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` | Paints the bar on an sgcUICore canvas, using OnGetImage for the images. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Writes the bar as an image. See Headless rendering. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | Writes the bar as an image. See Headless rendering. |
| `bool ShowsCaption(TsgcToolbarItem aItem)` | `bool` | True when the item draws its caption: ShowCaptions, or the item has no icon. |

