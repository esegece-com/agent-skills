# TsgcAIOCRTesseract

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `ExecutablePath: string` | `string` | `__property UnicodeString ExecutablePath;` |
| `ExtraArguments: string` | `string` | `__property UnicodeString ExtraArguments;` |
| `PageSegMode: Integer` | `Integer` | `__property int PageSegMode;` |
| `TimeoutMs: Integer` | `Integer` | `__property int TimeoutMs;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnOCRText: TsgcAIOCRTextEvent` | [TsgcAIOCRTextEvent](../types/TsgcAIOCRTextEvent.md) | `__property TsgcAIOCRTextEvent OnOCRText;` |

## Methods

Delphi

```pascal
function RecognizeFile(const aFileName: string): string;
function IsAvailable: Boolean;
function RecognizeStream(const aStream: TStream; const aExtension: string) : string;
```

C++Builder

```cpp
UnicodeString __fastcall RecognizeFile(const UnicodeString aFileName);
bool __fastcall IsAvailable();
UnicodeString __fastcall RecognizeStream(TStream * const aStream, const UnicodeString aExtension);
```

