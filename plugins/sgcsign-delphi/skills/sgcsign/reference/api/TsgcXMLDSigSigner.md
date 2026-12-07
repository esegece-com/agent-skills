# TsgcXMLDSigSigner

unit: sgcSign_XMLDSig

Add `sgcSign_XMLDSig` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` |
| `C14NMethod: TsgcC14NMethod` | [TsgcC14NMethod](../types/TsgcC14NMethod.md) | `__property TsgcC14NMethod C14NMethod;` |
| `Options: TsgcXMLDSigOptions` | [TsgcXMLDSigOptions](../types/TsgcXMLDSigOptions.md) | `__property TsgcXMLDSigOptions * Options;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function SignXML(const aSourceXML: string): string;
function SignXML(const aSourceXML: WideString): WideString;
```

C++Builder

```cpp
UnicodeString __fastcall SignXML(const UnicodeString aSourceXML);
WideString __fastcall SignXML(const WideString aSourceXML);
```

