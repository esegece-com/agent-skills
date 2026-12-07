# TsgcPDFImageExtractor

unit: sgcPDF_ImageExtract

Add `sgcPDF_ImageExtract` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFImageExtractor** (unit sgcPDF_ImageExtract) lists the images of a PDF and saves them as PNG, JPEG or BMP files, or returns their pixels. It finds image XObjects, inline images and images inside form XObjects (and optionally inside annotations), with the position where each image is painted. It is on the sgcPDF palette page.

### Example: List and Save Images

```pascal
procedure ExtractImages(const APDFFile, AFolder: string);
var
  oPDF: TsgcPDFDocument;
  oExtractor: TsgcPDFImageExtractor;
  oItem: TsgcPDFImageItem;
  i: Integer;
begin
  oPDF := TsgcPDFDocument.Create;
  try
    oPDF.LoadFromFile(APDFFile);
    oExtractor := TsgcPDFImageExtractor.Create(nil);
    try
      oExtractor.Document := oPDF;
      oExtractor.UniqueOnly := True;
      for i := 0 to oExtractor.Count - 1 do
      begin
        oItem := oExtractor.Items[i];
        WriteLn(Format('page %d: %dx%d %s [%s] at %.0f,%.0f', [oItem.PageIndex +
          1, oItem.Width, oItem.Height, oItem.ColorSpace, oItem.Filters,
          oItem.Rect.Left, oItem.Rect.Bottom]));
      end;
      // one file per image: page number and image number in the name
      oExtractor.FileNamePattern := 'page%p_img%n';
      WriteLn('files written: ', oExtractor.ExtractAll(AFolder, pifPNG));
      // or a single image in the format given by the extension
      if oExtractor.Count > 0 then
        oExtractor.SaveToFile(0, IncludeTrailingPathDelimiter(AFolder) +
          'first.bmp');
    finally
      oExtractor.Free;
    end;
  finally
    oPDF.Free;
  end;
end;
```

```cpp
void ExtractImages(const String APDFFile, const String AFolder)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  try
  {
    oPDF->LoadFromFile(APDFFile);
    TsgcPDFImageExtractor *oExtractor = new TsgcPDFImageExtractor(NULL);
    try
    {
      oExtractor->Document = oPDF;
      oExtractor->UniqueOnly = true;
      for (int i = 0; i < oExtractor->Count; i++)
      {
        TsgcPDFImageItem *oItem = oExtractor->Items[i];
        std::wcout << Format("page %d: %dx%d %s [%s] at %.0f,%.0f",
          ARRAYOFCONST((oItem->PageIndex + 1, oItem->Width, oItem->Height,
          oItem->ColorSpace, oItem->Filters, (Extended)oItem->Rect.Left,
          (Extended)oItem->Rect.Bottom))).c_str() << std::endl;
      }
      // one file per image: page number and image number in the name
      oExtractor->FileNamePattern = "page%p_img%n";
      std::wcout << L"files written: " << oExtractor->ExtractAll(AFolder, pifPNG) << std::endl;
      // or a single image in the format given by the extension
      if (oExtractor->Count > 0)
        oExtractor->SaveToFile(0, IncludeTrailingPathDelimiter(AFolder) + "first.bmp");
    }
    __finally
    {
      delete oExtractor;
    }
  }
  __finally
  {
    delete oPDF;
  }
}
```

### Example: Pixels

```pascal
procedure ReadImagePixels(const APDFFile: string);
var
  oPDF: TsgcPDFDocument;
  oExtractor: TsgcPDFImageExtractor;
  vPixels: TBytes;
  vWidth, vHeight, vChannels: Integer;
begin
  oPDF := TsgcPDFDocument.Create;
  try
    oPDF.LoadFromFile(APDFFile);
    oExtractor := TsgcPDFImageExtractor.Create(nil);
    try
      oExtractor.Document := oPDF;
      oExtractor.ScanPage(0);
      if oExtractor.Count > 0 then
      begin
        // decoded samples, 8 bits per channel, top-down rows
        vPixels := oExtractor.GetPixels(0, vWidth, vHeight, vChannels);
        WriteLn(Format('%d x %d, %d channels, %d bytes', [vWidth, vHeight,
          vChannels, Length(vPixels)]));
      end;
    finally
      oExtractor.Free;
    end;
  finally
    oPDF.Free;
  end;
end;
```

```cpp
void ReadImagePixels(const String APDFFile)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  try
  {
    oPDF->LoadFromFile(APDFFile);
    TsgcPDFImageExtractor *oExtractor = new TsgcPDFImageExtractor(NULL);
    try
    {
      oExtractor->Document = oPDF;
      oExtractor->ScanPage(0);
      if (oExtractor->Count > 0)
      {
        int vWidth, vHeight, vChannels;
        // decoded samples, 8 bits per channel, top-down rows
        TBytes vPixels = oExtractor->GetPixels(0, vWidth, vHeight, vChannels);
        std::wcout << Format("%d x %d, %d channels, %d bytes", ARRAYOFCONST((vWidth,
          vHeight, vChannels, vPixels.Length))).c_str() << std::endl;
      }
    }
    __finally
    {
      delete oExtractor;
    }
  }
  __finally
  {
    delete oPDF;
  }
}
```

The encoders are also available as functions: `sgcPDFEncodePNG` and `sgcPDFEncodeBMP(const APixels: TBytes; AWidth, AHeight, AChannels: Integer): TBytes`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` | The images found. Scanning runs on demand. |
| `Items[AIndex: Integer]: TsgcPDFImageItem (read-only)` | [TsgcPDFImageItem](../types/TsgcPDFImageItem.md) | `__property TsgcPDFImageItem * Items[AIndex: Integer] /* read-only */;` | The images found. Scanning runs on demand. |
| `Errors: TStringList (read-only)` | `TStringList` | `__property TStringList * Errors /* read-only */;` | Images that ExtractAll could not save. |
| `Parser: TsgcPDFParser` | [TsgcPDFParser](../types/TsgcPDFParser.md) | `__property TsgcPDFParser * Parser;` | An explicit parser. It takes precedence over Document. |
| `Document: TsgcPDFDocument` | [TsgcPDFDocument](../types/TsgcPDFDocument.md) | `__property TsgcPDFDocument * Document;` | A loaded document. |
| `IncludeInline: Boolean` | `Boolean` | `__property bool IncludeInline;` | Lists inline images (BI, ID, EI). Default True. |
| `IncludeAnnotations: Boolean` | `Boolean` | `__property bool IncludeAnnotations;` | Lists images painted by annotation appearance streams. Default False. |
| `IncludeUnused: Boolean` | `Boolean` | `__property bool IncludeUnused;` | Lists images of the page resources that the content never paints. Default True. |
| `UniqueOnly: Boolean` | `Boolean` | `__property bool UniqueOnly;` | Lists every image object once. UseCount tells how many times it is painted. Default False. |
| `IncludeAlpha: Boolean` | `Boolean` | `__property bool IncludeAlpha;` | Adds the /SMask or /Mask transparency as an alpha channel. Default True. |
| `MaxFormDepth: Integer` | `Integer` | `__property int MaxFormDepth;` | Maximum nesting of form XObjects. Default 16. |
| `FileNamePattern: string` | `string` | `__property UnicodeString FileNamePattern;` | File name used by ExtractAll, without extension: %p page number, %i image number, %n image number within the page, %o object number, %r resource name. |

## Methods

Delphi

```pascal
procedure Clear;
procedure Scan;
procedure ScanPage(APageIndex: Integer);
function PageCount: Integer;
function GetRawBytes(AIndex: Integer): TBytes;
function GetPixels(AIndex: Integer; out AWidth, AHeight, AChannels: Integer): TBytes;
function CanSaveAsJPEG(AIndex: Integer): Boolean;
function GetJPEGBytes(AIndex: Integer): TBytes;
function GetPNGBytes(AIndex: Integer): TBytes;
function GetBMPBytes(AIndex: Integer): TBytes;
procedure SaveAsPNG(AIndex: Integer; const AFileName: string);
procedure SaveAsJPEG(AIndex: Integer; const AFileName: string);
procedure SaveAsBMP(AIndex: Integer; const AFileName: string);
procedure SaveToFile(AIndex: Integer; const AFileName: string);
procedure SaveToStream(AIndex: Integer; AStream: TStream; AFormat: TsgcPDFImageFormat = pifAuto);
function ExtractAll(const AFolder: string; AFormat: TsgcPDFImageFormat = pifAuto): Integer;
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall Scan();
void __fastcall ScanPage(int APageIndex);
int __fastcall PageCount();
System::DynamicArray<System::Byte> __fastcall GetRawBytes(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetPixels(int AIndex, int &AWidth, int &AHeight, int &AChannels);
bool __fastcall CanSaveAsJPEG(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetJPEGBytes(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetPNGBytes(int AIndex);
System::DynamicArray<System::Byte> __fastcall GetBMPBytes(int AIndex);
void __fastcall SaveAsPNG(int AIndex, const UnicodeString AFileName);
void __fastcall SaveAsJPEG(int AIndex, const UnicodeString AFileName);
void __fastcall SaveAsBMP(int AIndex, const UnicodeString AFileName);
void __fastcall SaveToFile(int AIndex, const UnicodeString AFileName);
void __fastcall SaveToStream(int AIndex, TStream * AStream, TsgcPDFImageFormat AFormat = pifAuto);
int __fastcall ExtractAll(const UnicodeString AFolder, TsgcPDFImageFormat AFormat = pifAuto);
```

| Methods | Description |
| --- | --- |
| `Clear` | Lists the images of all pages or of one page. |
| `Scan` | Lists the images of all pages or of one page. |
| `ScanPage` | Lists the images of all pages or of one page. |
| `GetRawBytes` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `GetPixels` | Decoded 8 bit pixels, top-down: 1 Gray, 2 Gray and alpha, 3 RGB, 4 RGBA. |
| `CanSaveAsJPEG` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `GetJPEGBytes` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `GetPNGBytes` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `GetBMPBytes` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `SaveAsPNG` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `SaveAsJPEG` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `SaveAsBMP` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `SaveToFile` | Chooses the format from the extension: .png, .jpg, .jpeg, .bmp. The extensions .jp2, .jpx, .j2k, .jb2, .bin and .raw save the stream data as stored. |
| `SaveToStream` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `ExtractAll` | Saves every listed image and returns the number of files written. |

## Method details

### Clear

Lists the images of all pages or of one page.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### Scan

Lists the images of all pages or of one page.

```pascal
procedure Scan;
```

```cpp
void __fastcall Scan();
```

### ScanPage

Lists the images of all pages or of one page.

```pascal
procedure ScanPage(APageIndex: Integer);
```

```cpp
void __fastcall ScanPage(int APageIndex);
```

### GetRawBytes

Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression.

```pascal
function GetRawBytes(AIndex: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetRawBytes(int AIndex);
```

### GetPixels

Decoded 8 bit pixels, top-down: 1 Gray, 2 Gray and alpha, 3 RGB, 4 RGBA.

```pascal
function GetPixels(AIndex: Integer; out AWidth, AHeight, AChannels: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetPixels(int AIndex, int &AWidth, int &AHeight, int &AChannels);
```

### CanSaveAsJPEG

Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression.

```pascal
function CanSaveAsJPEG(AIndex: Integer): Boolean;
```

```cpp
bool __fastcall CanSaveAsJPEG(int AIndex);
```

### GetJPEGBytes

Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression.

```pascal
function GetJPEGBytes(AIndex: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetJPEGBytes(int AIndex);
```

### GetPNGBytes

Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression.

```pascal
function GetPNGBytes(AIndex: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetPNGBytes(int AIndex);
```

### GetBMPBytes

Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression.

```pascal
function GetBMPBytes(AIndex: Integer): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall GetBMPBytes(int AIndex);
```

### SaveAsPNG

Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw.

```pascal
procedure SaveAsPNG(AIndex: Integer; const AFileName: string);
```

```cpp
void __fastcall SaveAsPNG(int AIndex, const UnicodeString AFileName);
```

### SaveAsJPEG

Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw.

```pascal
procedure SaveAsJPEG(AIndex: Integer; const AFileName: string);
```

```cpp
void __fastcall SaveAsJPEG(int AIndex, const UnicodeString AFileName);
```

### SaveAsBMP

Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw.

```pascal
procedure SaveAsBMP(AIndex: Integer; const AFileName: string);
```

```cpp
void __fastcall SaveAsBMP(int AIndex, const UnicodeString AFileName);
```

### SaveToFile

Chooses the format from the extension: .png, .jpg, .jpeg, .bmp. The extensions .jp2, .jpx, .j2k, .jb2, .bin and .raw save the stream data as stored.

```pascal
procedure SaveToFile(AIndex: Integer; const AFileName: string);
```

```cpp
void __fastcall SaveToFile(int AIndex, const UnicodeString AFileName);
```

### SaveToStream

Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw.

```pascal
procedure SaveToStream(AIndex: Integer; AStream: TStream; AFormat: TsgcPDFImageFormat = pifAuto);
```

```cpp
void __fastcall SaveToStream(int AIndex, TStream * AStream, TsgcPDFImageFormat AFormat = pifAuto);
```

### ExtractAll

Saves every listed image and returns the number of files written.

```pascal
function ExtractAll(const AFolder: string; AFormat: TsgcPDFImageFormat = pifAuto): Integer;
```

```cpp
int __fastcall ExtractAll(const UnicodeString AFolder, TsgcPDFImageFormat AFormat = pifAuto);
```

