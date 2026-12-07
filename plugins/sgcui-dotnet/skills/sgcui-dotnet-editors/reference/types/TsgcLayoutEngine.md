# TsgcLayoutEngine

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `double ContentHeight { get; }` | `double` |
| `double LineHeight { get; }` | `double` |
| `bool RightToLeft { get; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Arrange(TsgcLayoutModel aModel, TsgcUICanvas aMeasure, TsgcUIFontStyle aFont, double aWidth, double aHeight, bool aRightToLeft)` | `void` |
| `bool HitTest(TsgcLayoutModel aModel, double aX, double aY, out TsgcLayoutItem aItem, out TsgcLayoutPart aPart, out int aTab)` | `bool` |
| `void OffsetItems(TsgcLayoutModel aModel, double aDX, double aDY)` | `void` |
| `void PreferredSize(TsgcLayoutModel aModel, TsgcUICanvas aMeasure, TsgcUIFontStyle aFont, double aWidth, out double aPrefWidth, out double aPrefHeight)` | `void` |
| `int Snap(double aValue, double aScale)` | `int` |
| `bool SplitterMove(TsgcLayoutItem aSplitter, double aDelta)` | `bool` |

