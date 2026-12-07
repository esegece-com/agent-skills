# TsgcWizardSummaryItems

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Overview

**Unit:** sgcWizard_Model

**TsgcWizardSummaryItems** holds the answers of one page of the summary, in order. Every line has a caption and a value, shown as "caption: value". The wizard fills it with the answers it finds on the page and passes it to OnGetSummaryItems, where the application adds, changes or deletes lines. The Items property of a TsgcWizardSummarySection is the same list after the summary was built. See Summary page.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWizardSummaryTexts Captions { get; }` | `TsgcWizardSummaryTexts` | The caption of the line Index. |
| `int Count { get; }` | `int` | Read only. The number of lines. |
| `TsgcWizardSummaryTexts Values { get; }` | `TsgcWizardSummaryTexts` | The value of the line Index. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int Add(string aCaption, string aValue)` | `int` | Adds a line at the end and returns its index. |
| `void Clear()` | `void` | Deletes every line. A page without lines shows "No answers". |
| `void Delete(int aIndex)` | `void` | Deletes the line aIndex. |
| `int IndexOf(string aCaption)` | `int` | The index of the first line with that caption, not case sensitive, -1 when none. |

