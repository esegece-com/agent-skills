# TsgcClickOnceSigner

unit: sgcSign_ClickOnce

Add `sgcSign_ClickOnce` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` |
| `Hash: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm Hash;` |
| `PublisherName: string` | `string` | `__property UnicodeString PublisherName;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function SignManifestXML(const aXML: string): string;
function SignManifestStream(aInput, aOutput: TStream): Boolean;
function SignManifestFile(const aInputPath, aOutputPath: string): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall SignManifestXML(const UnicodeString aXML);
bool __fastcall SignManifestStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignManifestFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

