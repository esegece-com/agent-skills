# TsgcPDFOptimizer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFOptimizer (unit sgcPDF_Optimize)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

### Example

```csharp
static void OptimizePDF(string AInput, string AOutput)
{
  using (TsgcPDFOptimizer oOptimizer = new TsgcPDFOptimizer())
  {
    TsgcPDFOptimizeOptions oOptions = sgcPDF_Optimize.sgcPDFDefaultOptimizeOptions();
    oOptions.DownsampleImages = true;
    oOptions.MaxImageDPI = 150;
    oOptions.RemoveMetadata = true;
    oOptimizer.Options = oOptions;
    oOptimizer.Optimize(AInput, AOutput);
    Console.WriteLine("Saved " + oOptimizer.GetSizeReduction() + " bytes");
    Console.WriteLine(oOptimizer.GetLog().Text);
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPDFOptimizeOptions Options { get; set; }` | [TsgcPDFOptimizeOptions](../types/TsgcPDFOptimizeOptions.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcStringList GetLog()` | [TsgcStringList](../types/TsgcStringList.md) | Report of the last optimization. Owned by the optimizer, do not free it. |
| `long GetSizeReduction()` | `long` | Bytes saved by the last optimization. |
| `void Optimize(string AInputFile, string AOutputFile)` | `void` | Optimizes a file. |
| `void OptimizeStream(Stream AInputStream, Stream AOutputStream)` | `void` | Optimizes a stream. |

