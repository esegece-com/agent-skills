# TsgcAudioPlayerMCI

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This component is used to play the mp3 files received from the text-to-speech providers.

This component is used to play the mp3 files received from the text-to-speech providers. Currently only Windows is supported.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Returns the current version string of the sgcWebSockets library. |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnStart: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStart;` |
| `OnStop: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStop;` |

## Methods

Delphi

```pascal
procedure Play(const aFileName: String);
```

C++Builder

```cpp
void __fastcall Play(const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `Play` | Plays the specified audio file (wav or mp3) through MCI. |

## Method details

### Play

Plays the specified audio file (wav or mp3) through MCI.

```pascal
procedure Play(const aFileName: String);
```

```cpp
void __fastcall Play(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const String` | Full path to the audio file to play. Supported formats include wav and mp3. |

**Remarks**

Opens the file through the Windows Media Control Interface (MCI) and starts playback asynchronously. Internally the component issues an MCI `open` followed by a `play ... notify` command, so control returns immediately to the caller. The `OnStart` event is raised when playback begins, and `OnStop` is raised when the MCI device signals that playback has finished. Only Windows is supported.

**Example**

```pascal
sgcAudioPlayerMCI1.Play('C:\audio\hello.mp3');
```

