# TsgcEditorsPainter

kind: class
unit: sgcEditors_Types

## Properties

| Delphi | Type |
| --- | --- |
| `Colors: TsgcEditorsColors (read-only)` | `TsgcEditorsColors` |
| `Theme: TsgcUITheme (read-only)` | `TsgcUITheme` |
| `AccentColor: TsgcUIColor (read-only)` | `TsgcUIColor` |
| `Enabled: Boolean (read-only)` | `Boolean` |
| `Scale: Double (read-only)` | `Double` |
| `FrameRadius: Double (read-only)` | `Double` |

## Methods

```pascal
procedure Setup(aTheme: TsgcUITheme; aAccentColor: TsgcUIColor; aEnabled: Boolean; aScale: Double);
function Px(aValue: Double): Double;
procedure DrawFrame(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aHot, aFocused: Boolean);
procedure DrawFocusRing(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aRadius: Double);
procedure DrawButtonFace(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aHot, aPressed: Boolean);
procedure DrawChevron(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aDirection: TsgcEditorChevron; aColor: TsgcUIColor = 0);
procedure DrawSpinArrows(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aHotButton, aPressedButton: Integer);
procedure DrawErrorFrame(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aRadius: Double);
procedure DrawButtonGlyph(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aKind: TsgcEditorButtonKind; aColor: TsgcUIColor = 0);
```

