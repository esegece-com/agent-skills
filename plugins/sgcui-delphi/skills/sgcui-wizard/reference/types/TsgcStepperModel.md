# TsgcStepperModel

kind: class
unit: sgcWizard_Model

## Properties

| Delphi | Type |
| --- | --- |
| `ConnectorCount: Integer (read-only)` | `Integer` |
| `Connectors[Index: Integer]: TsgcWizardConnector (read-only)` | [TsgcWizardConnector](./TsgcWizardConnector.md) |
| `HotIndex: Integer` | `Integer` |
| `LayoutWidth: Integer (read-only)` | `Integer` |
| `LayoutHeight: Integer (read-only)` | `Integer` |
| `LayoutScale: Double (read-only)` | `Double` |
| `Steps: TsgcWizardSteps` | [TsgcWizardSteps](./TsgcWizardSteps.md) |
| `Orientation: TsgcWizardOrientation` | [TsgcWizardOrientation](./TsgcWizardOrientation.md) |
| `ActiveIndex: Integer` | `Integer` |
| `AutoStates: Boolean` | `Boolean` |
| `ShowDescriptions: Boolean` | `Boolean` |
| `CircleSize: Integer` | `Integer` |
| `ConnectorThickness: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Clickable: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure ApplyAutoStates;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcWizardMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): Integer;
function IsStepClickable(aIndex: Integer): Boolean;
function IsConnectorDone(aToIndex: Integer): Boolean;
function VisibleCount: Integer;
function NextStep(aIndex: Integer): Integer;
function PrevStep(aIndex: Integer): Integer;
function GetAccent: TsgcUIColor;
```

