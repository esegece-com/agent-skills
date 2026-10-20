# TsgcUIAccElement

kind: class
unit: sgcUICore_Access

## Properties

| Delphi | Type |
| --- | --- |
| `Provider: TsgcUIAccProvider (read-only)` | [TsgcUIAccProvider](./TsgcUIAccProvider.md) |
| `Key: TsgcUIAccKey (read-only)` | [TsgcUIAccKey](./TsgcUIAccKey.md) |

## Methods

```pascal
function Role: TsgcUIAccRole;
function Name: string;
function Value: string;
function HelpText: string;
function LocalizedRole: string;
function AccessKey: string;
function AcceleratorKey: string;
function AutomationId: string;
function States: TsgcUIAccStates;
function Patterns: TsgcUIAccPatterns;
function Bounds: TsgcUIRect;
function Parent: TsgcUIAccElement;
function ChildCount: Integer;
function Child(aIndex: Integer): TsgcUIAccElement;
function IndexInParent: Integer;
function PositionInSet: Integer;
function SizeOfSet: Integer;
function Level: Integer;
function IsAlive: Boolean;
function IsRoot: Boolean;
function Invoke: Boolean;
function Toggle: Boolean;
function Expand: Boolean;
function Collapse: Boolean;
function Select: Boolean;
function AddToSelection: Boolean;
function RemoveFromSelection: Boolean;
function SetValue(const aValue: string): Boolean;
function GetRange(out aRange: TsgcUIAccRange): Boolean;
function SetRangeValue(aValue: Double): Boolean;
function ScrollIntoView: Boolean;
function DoFocus: Boolean;
function TextProvider: TsgcUIAccTextProvider;
function GridRowCount: Integer;
function GridColumnCount: Integer;
function GridItem(aRow, aColumn: Integer): TsgcUIAccElement;
function CellPos(out aPos: TsgcUIAccCellPos): Boolean;
function ContainingGrid: TsgcUIAccElement;
procedure GetHeaders(aColumns: Boolean; aList: TList);
procedure GetSelection(aList: TList);
function SelectionContainer: TsgcUIAccElement;
```

