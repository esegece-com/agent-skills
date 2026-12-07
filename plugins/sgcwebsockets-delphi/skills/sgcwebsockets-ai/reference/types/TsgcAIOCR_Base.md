# TsgcAIOCR_Base

kind: class
unit: sgcAI_OCR

## Properties

| Delphi | Type |
| --- | --- |
| `Language: string` | `string` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnOCRText: TsgcAIOCRTextEvent` | [TsgcAIOCRTextEvent](./TsgcAIOCRTextEvent.md) |

## Methods

```pascal
function RecognizeFile(const aFileName: string): string;
function RecognizeStream(const aStream: TStream; const aExtension: string) : string;
```

