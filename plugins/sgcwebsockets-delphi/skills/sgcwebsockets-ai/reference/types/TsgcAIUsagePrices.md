# TsgcAIUsagePrices

kind: class
unit: sgcAI_UsageMeter

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcAIUsagePrice` | [TsgcAIUsagePrice](./TsgcAIUsagePrice.md) |

## Methods

```pascal
function Add: TsgcAIUsagePrice;
function Find(const aProvider, aModel: string): TsgcAIUsagePrice;
procedure LoadFromJSON(const aJSON: string);
procedure LoadFromFile(const aFileName: string);
```

