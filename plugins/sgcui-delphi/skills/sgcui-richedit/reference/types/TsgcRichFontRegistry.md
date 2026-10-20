# TsgcRichFontRegistry

kind: class
unit: sgcRichEdit_Fonts

## Properties

| Delphi | Type |
| --- | --- |
| `FaceCount: Integer (read-only)` | `Integer` |
| `Faces[aIndex: Integer]: TsgcRichFontFace (read-only)` | [TsgcRichFontFace](./TsgcRichFontFace.md) |
| `ScanPlatform: Boolean` | `Boolean` |
| `Version: Integer (read-only)` | `Integer` |

## Methods

```pascal
function AddFontFile(const aFileName: string): Boolean;
function AddFontStream(aStream: TStream; const aFamily: string = ''): Boolean;
procedure AddFallbackFile(const aFileName: string);
procedure AddAlias(const aFamily, aSubstitute: string);
function Resolve(const aFamily: TsgcRichString; aBold, aItalic: Boolean) : TsgcRichFontMatch;
function FaceOf(aFont: TsgcUIFont; aCode: Cardinal): TsgcUIFont;
function Shaper(aFont: TsgcUIFont): TsgcUIShaper;
class procedure GetPlatformFontFolders(aList: TStrings);
```

