# TsgcPivotPrefilterEditor

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcPivotEngine Engine { get; }` | [TsgcPivotEngine](TsgcPivotEngine.md) |
| `TsgcUIFilterFields Fields { get; }` | [TsgcUIFilterFields](TsgcUIFilterFields.md) |
| `TsgcUIFilter Filter { get; }` | [TsgcUIFilter](TsgcUIFilter.md) |
| `string LastError { get; }` | `string` |
| `TsgcPivotPrefilterView View { get; }` | [TsgcPivotPrefilterView](TsgcPivotPrefilterView.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Apply()` | `bool` |
| `void Clear()` | `void` |
| `void Load(TsgcPivotEngine aEngine)` | `void` |
| `string Text()` | `string` |
| `bool Validate(out string aError)` | `bool` |

