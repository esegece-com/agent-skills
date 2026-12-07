# TsgcSplashController

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `bool Animate { get; set; }` | `bool` |
| `string Footer { get; set; }` | `string` |
| `int Height { get; set; }` | `int` |
| `bool Hiding { get; }` | `bool` |
| `IsgcSplashHost Host { get; }` | [IsgcSplashHost](IsgcSplashHost.md) |
| `TsgcSplashLayout Layout { get; }` | [TsgcSplashLayout](TsgcSplashLayout.md) |
| `string Message { get; set; }` | `string` |
| `int MinimumTime { get; set; }` | `int` |
| `double Opacity { get; }` | `double` |
| `double Phase { get; }` | `double` |
| `int Progress { get; set; }` | `int` |
| `bool ShowProgress { get; set; }` | `bool` |
| `bool Showing { get; }` | `bool` |
| `int TimerInterval { get; }` | `int` |
| `string Title { get; set; }` | `string` |
| `string Version { get; set; }` | `string` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AssignLayout(TsgcSplashLayout aLayout)` | `void` |
| `string DisplayMessage()` | `string` |
| `void Dispose()` | `void` |
| `void Hide(uint aNowMs)` | `void` |
| `void Shown(uint aNowMs)` | `void` |
| `void Tick(uint aNowMs)` | `void` |
| `bool UseAnimation()` | `bool` |

