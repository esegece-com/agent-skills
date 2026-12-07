# TsgcPDFOptimizer

unit: sgcPDF_Optimize

Add `sgcPDF_Optimize` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Optimize

Rewrites a PDF file to make it smaller: it compresses uncompressed streams, removes duplicate and unreferenced objects and can downsample images and remove optional content such as metadata, bookmarks, annotations, JavaScript and thumbnails.

### TsgcPDFOptimizeOptions

| Field | Default | Description |
| --- | --- | --- |
| CompressStreams | True | Flate compresses uncompressed streams. |
| RemoveDuplicateObjects | True | Merges identical objects. |
| RemoveUnusedObjects | True | Drops objects not reachable from the document. |
| DownsampleImages | False | Reduces images above MaxImageDPI. |
| MaxImageDPI | 150 | Target resolution for downsampling. |
| JPEGQuality | 75 | Quality of recompressed images. |
| RemoveMetadata | False | Removes XMP metadata. |
| RemoveBookmarks | False | Removes the outline. |
| RemoveAnnotations | False | Removes annotations. |
| RemoveJavaScript | False | Removes JavaScript actions. |
| FlattenForms | False | Flattens form fields. |
| RemoveThumbnails | False | Removes embedded page thumbnails. |

Get the defaults with `sgcPDFDefaultOptimizeOptions`, or optimize a file with the defaults in one call with `sgcPDFOptimizeFile(const AInputFile, AOutputFile: string)`.

**Events**

TsgcPDFOptimizer has no events.

### Example

```pascal
procedure OptimizePDF(const AInput, AOutput: string);
var
  oOptimizer: TsgcPDFOptimizer;
  oOptions: TsgcPDFOptimizeOptions;
begin
  oOptimizer := TsgcPDFOptimizer.Create;
  try
    oOptions := sgcPDFDefaultOptimizeOptions;
    oOptions.DownsampleImages := True;
    oOptions.MaxImageDPI := 150;
    oOptions.RemoveMetadata := True;
    oOptimizer.Options := oOptions;
    oOptimizer.Optimize(AInput, AOutput);
    WriteLn('Saved ', oOptimizer.GetSizeReduction, ' bytes');
    WriteLn(oOptimizer.GetLog.Text);
  finally
    oOptimizer.Free;
  end;
end;
```

```cpp
void OptimizePDF(const String AInput, const String AOutput)
{
  TsgcPDFOptimizer *oOptimizer = new TsgcPDFOptimizer();
  try
  {
    TsgcPDFOptimizeOptions oOptions = sgcPDFDefaultOptimizeOptions();
    oOptions.DownsampleImages = true;
    oOptions.MaxImageDPI = 150;
    oOptions.RemoveMetadata = true;
    oOptimizer->Options = oOptions;
    oOptimizer->Optimize(AInput, AOutput);
    std::wcout << L"Saved " << oOptimizer->GetSizeReduction() << L" bytes" << std::endl;
    std::wcout << oOptimizer->GetLog()->Text.c_str() << std::endl;
  }
  __finally
  {
    delete oOptimizer;
  }
}
```

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Options: TsgcPDFOptimizeOptions` | [TsgcPDFOptimizeOptions](../types/TsgcPDFOptimizeOptions.md) | `__property TsgcPDFOptimizeOptions Options;` |

## Methods

Delphi

```pascal
procedure Optimize(const AInputFile, AOutputFile: string);
procedure OptimizeStream(AInputStream, AOutputStream: TStream);
function GetSizeReduction: Int64;
function GetLog: TStringList;
```

C++Builder

```cpp
void __fastcall Optimize(const UnicodeString AInputFile, const UnicodeString AOutputFile);
void __fastcall OptimizeStream(TStream * AInputStream, TStream * AOutputStream);
long long __fastcall GetSizeReduction();
TStringList * __fastcall GetLog();
```

| Methods | Description |
| --- | --- |
| `Optimize` | Optimizes a file. |
| `OptimizeStream` | Optimizes a stream. |
| `GetSizeReduction` | Bytes saved by the last optimization. |
| `GetLog` | Report of the last optimization. Owned by the optimizer, do not free it. |

## Method details

### Optimize

Optimizes a file.

```pascal
procedure Optimize(const AInputFile, AOutputFile: string);
```

```cpp
void __fastcall Optimize(const UnicodeString AInputFile, const UnicodeString AOutputFile);
```

### OptimizeStream

Optimizes a stream.

```pascal
procedure OptimizeStream(AInputStream, AOutputStream: TStream);
```

```cpp
void __fastcall OptimizeStream(TStream * AInputStream, TStream * AOutputStream);
```

### GetSizeReduction

Bytes saved by the last optimization.

```pascal
function GetSizeReduction: Int64;
```

```cpp
long long __fastcall GetSizeReduction();
```

### GetLog

Report of the last optimization. Owned by the optimizer, do not free it.

```pascal
function GetLog: TStringList;
```

```cpp
TStringList * __fastcall GetLog();
```

