# TsgcWizardSummaryModel

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Overview

**Unit:** sgcWizard_Model

**TsgcWizardSummaryModel** is the framework neutral content of the summary page: the sections in the order the pages were visited, the layout, the scroll position and the focused and hot Edit link. The summary control of every host owns one, reached through its Model property. Every section is a **TsgcWizardSummarySection**. The wizard fills the model each time the summary becomes the active page, so read it there or in OnFinish. See Summary page.

### TsgcWizardSummaryModel

| Member | Type | Description |
| --- | --- | --- |
| Count | Integer | Read only. The number of sections. |
| Sections[Index] | TsgcWizardSummarySection | Read only, the default property. The section Index. In .NET it is the indexer of the model. |
| Add(aPageIndex, aTitle) | TsgcWizardSummarySection | Adds a section for the page aPageIndex with that title and returns it. |
| Clear |  | Deletes every section. |
| IndexOfPage(aPageIndex) | Integer | The index of the section of that page, -1 when none. |
| Title, EditText, EmptyText | string | The heading of the summary, the text of the Edit links and the text of a section without answers. |
| Theme, Accent | TsgcUITheme, TsgcUIColor | The theme and the accent colour the summary is drawn with, set by the wizard. |
| Layout(aWidth, aHeight, aScale = 1, aCanvas = nil) |  | Lays the sections out for a view of aWidth x aHeight device pixels. aCanvas measures the Edit links, nil uses an estimate. |
| TitleRect, ContentHeight, Scale, LayoutWidth | TsgcUIRect, Double, Double, Integer | Read only. The results of the last Layout. |
| ScrollY, MaxScrollY | Double | The vertical scroll position, kept between 0 and MaxScrollY, the largest position. |
| HitTestEdit(aX, aY) | Integer | The section whose Edit link is under the point, in view coordinates that are not mirrored, -1 when none. |
| EnsureVisible(aIndex) |  | Scrolls so that the section aIndex is visible. |
| FocusIndex, HotIndex, Focused | Integer, Integer, Boolean | The section whose Edit link has the focus and the one under the mouse (-1 when none), and whether the summary control has the focus. |

### TsgcWizardSummarySection

| Member | Type | Description |
| --- | --- | --- |
| PageIndex | Integer | The index of the visited page. |
| Title | string | The heading of the section, the caption of the page. |
| Items | TsgcWizardSummaryItems | Read only. The answers of the page. |
| Bounds, HeaderRect, EditRect | TsgcUIRect | Read only. The rectangles of the section, of its heading and of its Edit link after Layout, in content coordinates (not scrolled, not mirrored). |
| ItemRect(aIndex) | TsgcUIRect | The rectangle of the answer line aIndex. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint Accent { get; set; }` | `uint` | The theme and the accent colour the summary is drawn with, set by the wizard. |
| `double ContentHeight { get; }` | `double` | Read only. The results of the last Layout. |
| `int Count { get; }` | `int` | Read only. The number of sections. |
| `string EditText { get; set; }` | `string` | The heading of the summary, the text of the Edit links and the text of a section without answers. |
| `string EmptyText { get; set; }` | `string` | The heading of the summary, the text of the Edit links and the text of a section without answers. |
| `int FocusIndex { get; set; }` | `int` | The section whose Edit link has the focus and the one under the mouse (-1 when none), and whether the summary control has the focus. |
| `bool Focused { get; set; }` | `bool` | The section whose Edit link has the focus and the one under the mouse (-1 when none), and whether the summary control has the focus. |
| `int HotIndex { get; set; }` | `int` | The section whose Edit link has the focus and the one under the mouse (-1 when none), and whether the summary control has the focus. |
| `TsgcWizardSummarySection this[int aIndex] { get; }` | [TsgcWizardSummarySection](TsgcWizardSummarySection.md) | |
| `int LayoutWidth { get; }` | `int` | Read only. The results of the last Layout. |
| `double Scale { get; }` | `double` | Read only. The results of the last Layout. |
| `double ScrollY { get; set; }` | `double` | The vertical scroll position, kept between 0 and MaxScrollY, the largest position. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | The theme and the accent colour the summary is drawn with, set by the wizard. |
| `string Title { get; set; }` | `string` | The heading of the summary, the text of the Edit links and the text of a section without answers. |
| `TsgcUIRect TitleRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Read only. The results of the last Layout. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcWizardSummarySection Add(int aPageIndex, string aTitle)` | [TsgcWizardSummarySection](TsgcWizardSummarySection.md) | Adds a section for the page aPageIndex with that title and returns it. |
| `void Clear()` | `void` | Deletes every section. |
| `void EnsureVisible(int aIndex)` | `void` | Scrolls so that the section aIndex is visible. |
| `int HitTestEdit(double aX, double aY)` | `int` | The section whose Edit link is under the point, in view coordinates that are not mirrored, -1 when none. |
| `int IndexOfPage(int aPageIndex)` | `int` | The index of the section of that page, -1 when none. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` | Lays the sections out for a view of aWidth x aHeight device pixels. aCanvas measures the Edit links, nil uses an estimate. |
| `double MaxScrollY()` | `double` | The vertical scroll position, kept between 0 and MaxScrollY, the largest position. |

