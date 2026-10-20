# TsgcGridCardLayout

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `int BandCount { get; }` | `int` |
| `int BandPitch { get; }` | `int` |
| `int CaptionColumn { get; }` | `int` |
| `int CardH { get; }` | `int` |
| `int CardW { get; }` | `int` |
| `int CardsPerBand { get; }` | `int` |
| `int FieldCount { get; }` | `int` |
| `int ImageColumn { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIRect CaptionRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect CardRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect FieldCaptionRect(int aIndex, int aField)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect FieldRect(int aIndex, int aField)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect FieldValueRect(int aIndex, int aField)` | [TsgcUIRect](TsgcUIRect.md) |
| `int Fields(int aIndex)` | `int` |
| `void HitTest(double aX, double aY, out int aIndex, out int aField, out TsgcGridCardPart aPart)` | `void` |
| `TsgcUIRect ImageRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `int Navigate(int aIndex, TsgcGridCardNavigation aNav, int aPageBands)` | `int` |
| `void Prepare(TsgcGridCardOptions aOptions, TsgcGridColumns aColumns, int aCount, int aViewportWidth, int aRowHeight, bool aRightToLeft)` | `void` |
| `void VisibleRange(double aScrollY, double aHeight, out int aFirst, out int aLast)` | `void` |

