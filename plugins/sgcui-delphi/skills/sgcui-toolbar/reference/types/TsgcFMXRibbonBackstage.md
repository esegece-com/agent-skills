# TsgcFMXRibbonBackstage

kind: class
unit: sgcToolbar_Ribbon_FMX

## Overview

**Unit:** sgcToolbar_Ribbon_FMX

**TsgcFMXRibbonBackstage** is the backstage of a TsgcFMXRibbon: a control on the form, hidden until **ShowBackstage**, with a strip of commands at the left and one **TsgcFMXRibbonBackstagePage** at a time on the right. Put it on the form, assign it to the **Backstage** property of the ribbon and add pages to it, like the items of a TTabControl. See Backstage.

The backstage is form-level only: it must be a child of the form, because it covers the whole form.

### TsgcFMXRibbonBackstage

| Member | Type | Description |
| --- | --- | --- |
| ActivePage | TsgcFMXRibbonBackstagePage | The page shown (published). |
| ActivePageIndex | Integer | Index of the page shown (public). |
| Pages[Index], PageCount | TsgcFMXRibbonBackstagePage, Integer | The pages (public, read-only). |
| Color | TAlphaColor | Background of the page area. Default White. |
| Visible | Boolean | Default False. |
| Ribbon, Nav | TsgcFMXRibbon, TsgcFMXRibbonBackstageNav | The ribbon that uses it and the left strip (public, read-only). |
| ExecuteCommand(aIndex) | method | Runs command aIndex of the ribbon BackstageCommands: an rbkPage command selects Pages[PageIndex], an rbkCommand fires OnBackstageCommand and closes the backstage. |
| HandleKey(var Key, var KeyChar, Shift): Boolean | method | The keys of the open backstage: Esc hides the KeyTips, then the backstage; F10 toggles the KeyTips; letters and digits, with Alt or while the KeyTips are shown, run the command of their KeyTip. |

### TsgcFMXRibbonBackstagePage

A TControl that holds the controls of an rbkPage command. **PageIndex** is its position in the backstage; Align is Client by default, and Margins and Padding are published.

### Example

```pascal
procedure TMainForm.FormCreate(Sender: TObject);
var
  oCommand: TsgcRibbonBackstageCommand;
begin
  Ribbon.Backstage := RibbonBackstage1;   // with the page PageInfo
  oCommand := Ribbon.BackstageCommands.Add;
  oCommand.Caption := 'Info';
  oCommand.Kind := rbkPage;
  oCommand.PageIndex := 0;
  oCommand := Ribbon.BackstageCommands.Add;
  oCommand.Name := 'Exit';
  oCommand.Caption := 'Exit';
  Ribbon.OnBackstageCommand := RibbonBackstageCommand;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Ribbon: TsgcFMXRibbon (read-only)` | [TsgcFMXRibbon](./TsgcFMXRibbon.md) | The ribbon that uses it and the left strip (public, read-only). |
| `Nav: TsgcFMXRibbonBackstageNav (read-only)` | [TsgcFMXRibbonBackstageNav](./TsgcFMXRibbonBackstageNav.md) | The ribbon that uses it and the left strip (public, read-only). |
| `Pages[Index: Integer]: TsgcFMXRibbonBackstagePage (read-only)` | [TsgcFMXRibbonBackstagePage](./TsgcFMXRibbonBackstagePage.md) | The pages (public, read-only). |
| `PageCount: Integer (read-only)` | `Integer` | The pages (public, read-only). |
| `ActivePageIndex: Integer` | `Integer` | Index of the page shown (public). |
| `ActivePage: TsgcFMXRibbonBackstagePage` | [TsgcFMXRibbonBackstagePage](./TsgcFMXRibbonBackstagePage.md) | The page shown (published). |
| `Color: TAlphaColor` | `TAlphaColor` | Background of the page area. Default White. |
| `Visible: Boolean` | `Boolean` | Default False. |

## Methods

```pascal
procedure ExecuteCommand(aIndex: Integer);
function HandleKey(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
```

| Methods | Description |
| --- | --- |
| `ExecuteCommand` | Runs command aIndex of the ribbon BackstageCommands: an rbkPage command selects Pages[PageIndex], an rbkCommand fires OnBackstageCommand and closes the backstage. |
| `HandleKey` | The keys of the open backstage: Esc hides the KeyTips, then the backstage; F10 toggles the KeyTips; letters and digits, with Alt or while the KeyTips are shown, run the command of their KeyTip. |

## Method details

### ExecuteCommand

Runs command aIndex of the ribbon BackstageCommands: an rbkPage command selects Pages[PageIndex], an rbkCommand fires OnBackstageCommand and closes the backstage.

```pascal
procedure ExecuteCommand(aIndex: Integer);
```

```cpp
void __fastcall ExecuteCommand(int aIndex);
```

### HandleKey

The keys of the open backstage: Esc hides the KeyTips, then the backstage; F10 toggles the KeyTips; letters and digits, with Alt or while the KeyTips are shown, run the command of their KeyTip.

```pascal
function HandleKey(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;
```

```cpp
bool __fastcall HandleKey(unsigned short &Key, wchar_t &KeyChar, TShiftState Shift);
```

