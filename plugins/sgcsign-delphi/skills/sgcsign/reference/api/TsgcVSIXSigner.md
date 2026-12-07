# TsgcVSIXSigner

unit: sgcSign_VSIX

Add `sgcSign_VSIX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` |
| `Hash: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm Hash;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function SignPackageStream(aInput, aOutput: TStream): Boolean;
function SignPackageFile(const aInputPath, aOutputPath: string): Boolean;
```

C++Builder

```cpp
bool __fastcall SignPackageStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignPackageFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
```

