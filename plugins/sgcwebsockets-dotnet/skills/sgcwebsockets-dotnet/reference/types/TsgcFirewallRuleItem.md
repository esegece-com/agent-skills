# TsgcFirewallRuleItem

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcFirewallRuleActionType ActionType { get; set; }` | `TsgcFirewallRuleActionType` |
| `int BanDurationSec { get; set; }` | `int` |
| `TsgcBotClassification BotType { get; set; }` | [TsgcBotClassification](TsgcBotClassification.md) |
| `string CountryCode { get; set; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `string IPPattern { get; set; }` | `string` |
| `string MessagePattern { get; set; }` | `string` |
| `int MinViolations { get; set; }` | `int` |
| `string Name { get; set; }` | `string` |
| `int TimeWindowSec { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcFirewallRuleItem aSource)` | `void` |
| `string GetDisplayName()` | `string` |

