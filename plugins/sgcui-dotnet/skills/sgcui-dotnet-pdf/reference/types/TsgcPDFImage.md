# TsgcPDFImage

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `byte[] AlphaChannel { get; }` | `byte[]` |
| `int BitsPerComponent { get; }` | `int` |
| `TsgcPDFColorSpace ColorSpace { get; }` | [TsgcPDFColorSpace](esegece.sgcPDF.TsgcPDFColorSpace.md) |
| `int Components { get; }` | `int` |
| `int DPI { get; set; }` | `int` |
| `bool HasAlpha { get; }` | `bool` |
| `int Height { get; }` | `int` |
| `bool IsCCITT { get; }` | `bool` |
| `bool IsJPEG { get; }` | `bool` |
| `byte[] JPEGData { get; }` | `byte[]` |
| `int ObjectNumber { get; set; }` | `int` |
| `byte[] Palette { get; }` | `byte[]` |
| `int PaletteSize { get; }` | `int` |
| `byte[] PixelData { get; }` | `byte[]` |
| `int Width { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void ConvertToGray()` | `void` |
| `void ConvertToRGB()` | `void` |
| `string GetPDFFilterName()` | `string` |
| `byte[] GetPDFImageData()` | `byte[]` |
| `void LoadBMP(byte[] AData)` | `void` |
| `void LoadFromARGB(uint[] APixels, int AWidth, int AHeight)` | `void` |
| `void LoadFromBytes(byte[] AData)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void LoadJPEG(byte[] AData)` | `void` |
| `void LoadPNG(byte[] AData)` | `void` |
| `void LoadTIFF(byte[] AData, int APageIndex)` | `void` |
| `void WriteToWriter(object AWriter)` | `void` |

