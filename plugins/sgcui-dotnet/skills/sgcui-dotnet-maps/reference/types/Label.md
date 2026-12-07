# Label

namespace: esegece.sgcMaps
assembly: esegece.sgcMaps

## Overview

**Classes:** TsgcVCLLabel (unit sgcEditors_VCL_Label, Windows), TsgcFMXLabel (unit sgcEditors_FMX_Label) and the model TsgcEditorsLabel (unit sgcEditors_Label). .NET: TsgcWinFormsLabel, TsgcWpfLabel and TsgcAvaloniaLabel, see .NET Label.

The label shows themed text: titles, subtitles, body text and captions in the colors of the theme, with word wrap, an ellipsis and an accelerator that moves the focus to another control. With IsLink True the label is a link: the text takes the accent color, an underline shows under the mouse, and a click opens a URL in the default browser or runs your code.

The control is custom drawn with sgcUICore, follows the theme of the form and scales with the DPI. The default size of the control is 100 x 20, and AutoSize is True, so the control takes the size of its text.

The label has no fill of its own. The VCL control paints its Color behind the text, which is the color of the parent through ParentColor, so a label on a TsgcVCLPanel, a TsgcVCLCard or a colored panel blends in. The FMX control is transparent.

The label is new in 2026.12.0 and is in every edition, Community included.

### Text kind, Intent and ControlSize

TextStyle.Size, ControlSize and TextKind set the size of the text. The font size is TextStyle.Size (11 by default) scaled by ControlSize (ucsMedium keeps it, ucsLarge turns 11 into 13), times the factor of the text kind, and the line height is 1.4 times the font size. Intent sets the color of the text. Intent and ControlSize are the shared style vocabulary of sgcUI, see Intent, Appearance and ControlSize. The label has no Appearance.

| TextKind | Size | Use |
| --- | --- | --- |
| ltkBody (default) | 1 x, regular | Body text. |
| ltkBodyStrong | 1 x, bold | Body text that stands out. |
| ltkTitle | 1.75 x, bold | The title of a page or a section. |
| ltkSubtitle | 1.25 x, bold | The title of a group. |
| ltkCaption | 0.85 x, regular | Small text under a field or a picture. |

The color of a plain label is the intent color while Intent is not uinDefault, else the muted text color of the theme while Muted is True, else the color of TextStyle, else the text color of the theme. uinPrimary uses the accent of the theme or AccentColor. A disabled label uses the disabled text color.

### Wrap, ellipsis and alignment

WordWrap breaks the text at spaces; a word wider than the control is cut, and CR LF or LF always start a new line. Ellipsis, without WordWrap, ends a line that does not fit with an ellipsis. Alignment (taLeftJustify, taCenter, taRightJustify) places the text horizontally and Layout (lalTop, lalCenter, lalBottom) vertically. The Layout values are not tlTop and the like, so the unit does not clash with TTextLayout of StdCtrls.

AutoSize (default True) sizes the control to the text. With WordWrap the width stays and the height follows the wrapped lines.

### Accelerator and FocusControl

An & in Caption marks the accelerator character, drawn underlined while ShowAccelChar is True (default). On VCL, Alt with that character moves the focus to FocusControl. A click on a label that is not a link moves the focus to FocusControl too, on VCL and on FMX. FMX draws the underline but has no Alt handling for the label.

### Link mode

With IsLink True the text takes the accent color (or the intent color while Intent is not uinDefault), the cursor is the hand and an underline shows under the mouse. Muted does not apply to a link. A click, Enter or Space fire OnLinkClick; when the handler leaves aHandled False and OpenURL is True (default), the default browser opens URL. Visited becomes True, and a visited link draws a blend of the link color and the text color. ActivateLink does the same from code.

A link without a URL runs only OnLinkClick, so a link can start any action of your application. The VCL control opens the URL with ShellExecute (OpenURL of the LCL with Lazarus). The FMX control opens it on Windows; on the other platforms open it in OnLinkClick.

The label takes the focus (TabStop on VCL) only while IsLink is True.

### Mouse and keyboard

| Input | Action |
| --- | --- |
| Click on a link | Fires OnLinkClick, then opens URL. |
| Enter, Space on a focused link | The same as a click. |
| Tab | Moves the focus through the links. |
| Alt + the accelerator character | Moves the focus to FocusControl (VCL). |
| Click on a plain label | Moves the focus to FocusControl. |

### Accessibility

The label is Text for screen readers, and a Hyperlink with the Invoke pattern while IsLink is True. The name is the text of Caption. See Keyboard and accessibility.

### Demos

The Label demo (VCL, LabelDemo.dpr) is in `Demos\Editors\Delphi\Label` and the LabelFMX demo (FireMonkey) in `Demos\Editors\FMX\Label`, with their C++Builder twins Label and LabelFMX in `Demos\Editors\CBuilder`. The .NET demos are Label (WinForms), LabelWpf and LabelAvalonia in `.net\demos\Editors`.

## Properties

| Property | Type |
| --- | --- |
| `uint BackgroundColor { get; set; }` | `uint` |
| `uint FontColor { get; set; }` | `uint` |
| `int FontSize { get; set; }` | `int` |
| `double Latitude { get; set; }` | `double` |
| `double Longitude { get; set; }` | `double` |
| `bool ShowBackground { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `bool Visible { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `Changed` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(MapItem source)` | `void` |

