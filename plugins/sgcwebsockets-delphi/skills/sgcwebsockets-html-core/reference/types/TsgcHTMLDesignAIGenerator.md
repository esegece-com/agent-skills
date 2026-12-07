# TsgcHTMLDesignAIGenerator

kind: class
unit: sgcHTMLDesign_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Chat: TsgcAI_Chat` | [TsgcAI_Chat](./TsgcAI_Chat.md) |
| `Provider: TsgcHTMLAIProvider` | [TsgcHTMLAIProvider](./TsgcHTMLAIProvider.md) |
| `APIKey: string` | `string` |
| `Model: string` | `string` |
| `BaseUrl: string` | `string` |
| `Surface: TsgcHTMLDesignSurface` | [TsgcHTMLDesignSurface](./TsgcHTMLDesignSurface.md) |
| `Language: string` | `string` |
| `MaxNodes: Integer` | `Integer` |
| `AllowRawHTML: Boolean` | `Boolean` |
| `Classes: TStringList` | `TStringList` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforePrompt: TsgcHTMLDesignAIPromptEvent` | [TsgcHTMLDesignAIPromptEvent](./TsgcHTMLDesignAIPromptEvent.md) |
| `OnAIError: TsgcHTMLDesignAIErrorEvent` | [TsgcHTMLDesignAIErrorEvent](./TsgcHTMLDesignAIErrorEvent.md) |

## Methods

```pascal
function HasProvider: Boolean;
function GetSchemaJSON: string;
function Generate(const aPrompt: string; aErrors: TStrings): string;
function GenerateFromImage(const aImageFileName, aPrompt: string; aErrors: TStrings): string;
function GenerateFromImageBase64(const aImageBase64, aImageMediaType, aPrompt: string; aErrors: TStrings): string;
function Refine(const aTreeJSON, aInstruction: string; aErrors: TStrings): string;
function NormalizeTree(const aJSON: string; aErrors: TStrings): string;
function Apply(const aTreeJSON: string; aErrors: TStrings): Boolean;
function CurrentTree: string;
```

