# TsgcPAdESVisibleSignature

kind: class
unit: sgcSign_PAdES

## Properties

| Delphi | Type |
| --- | --- |
| `ImageData: TBytes` | `TBytes` |
| `Enabled: Boolean` | `Boolean` |
| `Page: Integer` | `Integer` |
| `Left: Integer` | `Integer` |
| `Bottom: Integer` | `Integer` |
| `Right: Integer` | `Integer` |
| `Top: Integer` | `Integer` |
| `SignerName: string` | `string` |
| `Reason: string` | `string` |
| `Location: string` | `string` |
| `ContactInfo: string` | `string` |
| `ShowSigningTime: Boolean` | `Boolean` |
| `BackgroundColor: Cardinal` | `Cardinal` |
| `TextColor: Cardinal` | `Cardinal` |
| `FontSize: Single` | `Single` |
| `Pages: string` | `string` |
| `Anchor: TsgcPAdESSignatureAnchor` | [TsgcPAdESSignatureAnchor](./TsgcPAdESSignatureAnchor.md) |
| `MarginX: Integer` | `Integer` |
| `MarginY: Integer` | `Integer` |
| `Text: TStrings` | `TStrings` |
| `DateFormat: string` | `string` |
| `TimeZone: TsgcPAdESDateTimeZone` | [TsgcPAdESDateTimeZone](./TsgcPAdESDateTimeZone.md) |
| `Transparent: Boolean` | `Boolean` |
| `WordWrap: Boolean` | `Boolean` |
| `ImageFile: string` | `string` |
| `ImagePosition: TsgcPAdESImagePosition` | [TsgcPAdESImagePosition](./TsgcPAdESImagePosition.md) |
| `QRCode: string` | `string` |
| `QRCodePosition: TsgcPAdESQRCodePosition` | [TsgcPAdESQRCodePosition](./TsgcPAdESQRCodePosition.md) |

## Methods

```pascal
procedure LoadImageFromStream(aStream: TStream);
procedure LoadImageFromBytes(const aBytes: TBytes);
```

