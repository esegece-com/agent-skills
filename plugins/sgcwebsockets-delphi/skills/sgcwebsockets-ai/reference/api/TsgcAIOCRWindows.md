# TsgcAIOCRWindows

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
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
procedure GetAvailableLanguages(const aList: TStrings);
function RecognizeStream(const aStream: TStream; const aExtension: string) : string;
```

C++Builder

```cpp
UnicodeString __fastcall RecognizeFile(const UnicodeString aFileName);
bool __fastcall IsAvailable();
void __fastcall GetAvailableLanguages(TStrings * const aList);
UnicodeString __fastcall RecognizeStream(TStream * const aStream, const UnicodeString aExtension);
```

