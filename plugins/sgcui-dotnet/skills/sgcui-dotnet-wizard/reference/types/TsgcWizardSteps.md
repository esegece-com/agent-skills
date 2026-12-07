# TsgcWizardSteps

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Overview

**Unit:** sgcWizard_Model

**TsgcWizardSteps** is the owned collection of TsgcWizardStep items behind the Steps property of a stepper and of TsgcStepperModel. It is edited at design time with the standard collection editor.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int Count { get; }` | `int` | |
| `TsgcWizardStep this[int Index] { get; set; }` | [TsgcWizardStep](TsgcWizardStep.md) | |
| `TsgcStepperModel Owner { get; }` | [TsgcStepperModel](TsgcStepperModel.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcWizardStep Add()` | [TsgcWizardStep](TsgcWizardStep.md) | Adds an empty step. |
| `TsgcWizardStep AddStep(string aCaption, string aDescription, string aGlyph)` | [TsgcWizardStep](TsgcWizardStep.md) | Adds a step with its caption, description and glyph and returns it. |
| `void Assign(TsgcWizardSteps Source)` | `void` | |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Delete(int aIndex)` | `void` | |
| `void EndUpdate()` | `void` | |
| `int IndexOf(TsgcWizardStep aItem)` | `int` | |

