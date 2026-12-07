# TIdMessageEncoderYenc

unit: IdMessageCoderYenc

Add `IdMessageCoderYenc` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Filename: string` | `string` | `__property UnicodeString Filename;` |
| `PermissionCode: integer` | `integer` | `__property int PermissionCode;` |
| `WorkTarget: TIdComponent` | [TIdComponent](../types/TIdComponent.md) | `__property TIdComponent * WorkTarget;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnStatus: TIdStatusEvent` | [TIdStatusEvent](../types/TIdStatusEvent.md) | `__property TIdStatusEvent OnStatus;` |

## Methods

Delphi

```pascal
procedure Encode(ASrc: TStream; ADest: TStream);
procedure Encode(const AFilename: string; ADest: TStream);
procedure Encode(ASrc: TStream; ADest: TStrings);
procedure BeginWork(AWorkMode: TWorkMode; const ASize: Int64 = 0);
procedure DoWork(AWorkMode: TWorkMode; const ACount: Int64);
procedure EndWork(AWorkMode: TWorkMode);
procedure RemoveFreeNotification(AComponent: TComponent);
```

C++Builder

```cpp
void __fastcall Encode(TStream * ASrc, TStream * ADest);
void __fastcall Encode(const UnicodeString AFilename, TStream * ADest);
void __fastcall Encode(TStream * ASrc, TStrings * ADest);
void __fastcall BeginWork(TWorkMode AWorkMode, const long long ASize = 0);
void __fastcall DoWork(TWorkMode AWorkMode, const long long ACount);
void __fastcall EndWork(TWorkMode AWorkMode);
void __fastcall RemoveFreeNotification(TComponent * AComponent);
```

