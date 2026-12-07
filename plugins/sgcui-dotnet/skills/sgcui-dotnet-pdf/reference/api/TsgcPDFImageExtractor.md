# TsgcPDFImageExtractor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFImageExtractor (unit sgcPDF_ImageExtract)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFImageExtractor** (unit sgcPDF_ImageExtract) lists the images of a PDF and saves them as PNG, JPEG or BMP files, or returns their pixels. It finds image XObjects, inline images and images inside form XObjects (and optionally inside annotations), with the position where each image is painted. It is on the sgcPDF palette page.

### Example: List and Save Images

```csharp
static void ExtractImages(string APDFFile, string AFolder)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    oPDF.LoadFromFile(APDFFile);
    using (TsgcPDFImageExtractor oExtractor = new TsgcPDFImageExtractor())
    {
      oExtractor.Document = oPDF;
      oExtractor.UniqueOnly = true;
      for (int i = 0; i < oExtractor.Count; i++)
      {
        TsgcPDFImageItem oItem = oExtractor.Items(i);
        Console.WriteLine(string.Format("page {0}: {1}x{2} {3} [{4}] at {5:F0},{6:F0}",
          oItem.PageIndex + 1, oItem.Width, oItem.Height, oItem.ColorSpace, oItem.Filters,
          oItem.Rect.Left, oItem.Rect.Bottom));
      }
      // one file per image: page number and image number in the name
      oExtractor.FileNamePattern = "page%p_img%n";
      Console.WriteLine("files written: " +
        oExtractor.ExtractAll(AFolder, TsgcPDFImageExtractFormat.pifPNG));
      // or a single image in the format given by the extension
      if (oExtractor.Count > 0)
        oExtractor.SaveToFile(0, Path.Combine(AFolder, "first.bmp"));
    }
  }
}
```

### Example: Pixels

```csharp
static void ReadImagePixels(string APDFFile)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  {
    oPDF.LoadFromFile(APDFFile);
    using (TsgcPDFImageExtractor oExtractor = new TsgcPDFImageExtractor())
    {
      oExtractor.Document = oPDF;
      oExtractor.ScanPage(0);
      if (oExtractor.Count > 0)
      {
        int vWidth, vHeight, vChannels;
        // decoded samples, 8 bits per channel, top-down rows
        byte[] vPixels = oExtractor.GetPixels(0, out vWidth, out vHeight, out vChannels);
        Console.WriteLine(string.Format("{0} x {1}, {2} channels, {3} bytes", vWidth, vHeight,
          vChannels, vPixels.Length));
      }
    }
  }
}
```

The encoders are also available as functions: `sgcPDFEncodePNG` and `sgcPDFEncodeBMP(const APixels: TBytes; AWidth, AHeight, AChannels: Integer): TBytes`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | The images found. Scanning runs on demand. |
| `TsgcPDFDocument Document { get; set; }` | `TsgcPDFDocument` | A loaded document. |
| `TsgcStringList Errors { get; }` | [TsgcStringList](../types/TsgcStringList.md) | Images that ExtractAll could not save. |
| `string FileNamePattern { get; set; }` | `string` | File name used by ExtractAll, without extension: %p page number, %i image number, %n image number within the page, %o object number, %r resource name. |
| `bool IncludeAlpha { get; set; }` | `bool` | Adds the /SMask or /Mask transparency as an alpha channel. Default True. |
| `bool IncludeAnnotations { get; set; }` | `bool` | Lists images painted by annotation appearance streams. Default False. |
| `bool IncludeInline { get; set; }` | `bool` | Lists inline images (BI, ID, EI). Default True. |
| `bool IncludeUnused { get; set; }` | `bool` | Lists images of the page resources that the content never paints. Default True. |
| `TsgcPDFImageItem this[int AIndex] { get; }` | [TsgcPDFImageItem](../types/TsgcPDFImageItem.md) | |
| `int MaxFormDepth { get; set; }` | `int` | Maximum nesting of form XObjects. Default 16. |
| `TsgcPDFParser Parser { get; set; }` | [TsgcPDFParser](../types/TsgcPDFParser.md) | An explicit parser. It takes precedence over Document. |
| `bool UniqueOnly { get; set; }` | `bool` | Lists every image object once. UseCount tells how many times it is painted. Default False. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool CanSaveAsJPEG(int AIndex)` | `bool` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `void Clear()` | `void` | Lists the images of all pages or of one page. |
| `int ExtractAll(string AFolder, TsgcPDFImageExtractFormat AFormat)` | `int` | Saves every listed image and returns the number of files written. |
| `byte[] GetBMPBytes(int AIndex)` | `byte[]` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `byte[] GetJPEGBytes(int AIndex)` | `byte[]` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `byte[] GetPNGBytes(int AIndex)` | `byte[]` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `byte[] GetPixels(int AIndex, out int AWidth, out int AHeight, out int AChannels)` | `byte[]` | Decoded 8 bit pixels, top-down: 1 Gray, 2 Gray and alpha, 3 RGB, 4 RGBA. |
| `byte[] GetRawBytes(int AIndex)` | `byte[]` | Image data in memory. JPEG output is available for DCTDecode images, which are saved without recompression. |
| `TsgcPDFImageItem Items(int AIndex)` | [TsgcPDFImageItem](../types/TsgcPDFImageItem.md) | The images found. Scanning runs on demand. |
| `int PageCount()` | `int` | |
| `void SaveAsBMP(int AIndex, string AFileName)` | `void` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `void SaveAsJPEG(int AIndex, string AFileName)` | `void` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `void SaveAsPNG(int AIndex, string AFileName)` | `void` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `void SaveToFile(int AIndex, string AFileName)` | `void` | Chooses the format from the extension: .png, .jpg, .jpeg, .bmp. The extensions .jp2, .jpx, .j2k, .jb2, .bin and .raw save the stream data as stored. |
| `void SaveToStream(int AIndex, Stream AStream, TsgcPDFImageExtractFormat AFormat)` | `void` | Save one image. AFormat: pifAuto (JPEG images as JPEG, JPEG 2000 as stored, the rest as PNG), pifPNG, pifJPEG, pifBMP or pifRaw. |
| `void Scan()` | `void` | Lists the images of all pages or of one page. |
| `void ScanPage(int APageIndex)` | `void` | Lists the images of all pages or of one page. |

