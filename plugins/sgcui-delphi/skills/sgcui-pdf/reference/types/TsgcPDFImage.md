# TsgcPDFImage

kind: class
unit: sgcPDF_Images

## Properties

| Delphi | Type |
| --- | --- |
| `Width: Integer (read-only)` | `Integer` |
| `Height: Integer (read-only)` | `Integer` |
| `BitsPerComponent: Integer (read-only)` | `Integer` |
| `ColorSpace: TsgcPDFImageColorSpace (read-only)` | [TsgcPDFImageColorSpace](./TsgcPDFImageColorSpace.md) |
| `Components: Integer (read-only)` | `Integer` |
| `PixelData: TBytes (read-only)` | `TBytes` |
| `JPEGData: TBytes (read-only)` | `TBytes` |
| `IsJPEG: Boolean (read-only)` | `Boolean` |
| `IsCCITT: Boolean (read-only)` | `Boolean` |
| `HasAlpha: Boolean (read-only)` | `Boolean` |
| `AlphaChannel: TBytes (read-only)` | `TBytes` |
| `Palette: TBytes (read-only)` | `TBytes` |
| `PaletteSize: Integer (read-only)` | `Integer` |
| `DPI: Integer` | `Integer` |
| `ObjectNumber: Integer` | `Integer` |

## Methods

```pascal
procedure LoadFromFile(const AFileName: string);
procedure LoadFromStream(AStream: TStream);
procedure LoadFromBytes(const AData: TBytes);
procedure LoadJPEG(const AData: TBytes);
procedure LoadPNG(const AData: TBytes);
procedure LoadBMP(const AData: TBytes);
procedure LoadFromARGB(const APixels: array of Cardinal; AWidth, AHeight: Integer);
procedure LoadTIFF(const AData: TBytes; APageIndex: Integer = 0);
class function TIFFPageCount(const AData: TBytes): Integer;
procedure ConvertToRGB;
procedure ConvertToGray;
function GetPDFImageData: TBytes;
function GetPDFFilterName: TsgcPDFAnsiString;
class function DetectFormat(const AData: TBytes): TsgcPDFImageFormat;
procedure WriteToWriter(AWriter: TObject);
```

