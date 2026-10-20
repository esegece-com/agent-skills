# TsgcStepperModel

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveIndex { get; set; }` | `int` |
| `bool AutoStates { get; set; }` | `bool` |
| `int CircleSize { get; set; }` | `int` |
| `bool Clickable { get; set; }` | `bool` |
| `int ConnectorCount { get; }` | `int` |
| `int ConnectorThickness { get; set; }` | `int` |
| `IReadOnlyList<TsgcWizardConnector> Connectors { get; }` | `IReadOnlyList<TsgcWizardConnector>` |
| `int HotIndex { get; set; }` | `int` |
| `int LayoutHeight { get; }` | `int` |
| `double LayoutScale { get; }` | `double` |
| `int LayoutWidth { get; }` | `int` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcWizardOrientation Orientation { get; set; }` | [TsgcWizardOrientation](TsgcWizardOrientation.md) |
| `bool ShowDescriptions { get; set; }` | `bool` |
| `TsgcWizardSteps Steps { get; set; }` | [TsgcWizardSteps](TsgcWizardSteps.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyAutoStates()` | `void` |
| `void Assign(TsgcStepperModel Source)` | `void` |
| `uint GetAccent()` | `uint` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsConnectorDone(int aToIndex)` | `bool` |
| `bool IsStepClickable(int aIndex)` | `bool` |
| `void Layout(int aWidth, int aHeight, double aScale)` | `void` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcWizardMeasureEvent aMeasure)` | `void` |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` |
| `int NextStep(int aIndex)` | `int` |
| `int PrevStep(int aIndex)` | `int` |
| `int VisibleCount()` | `int` |

