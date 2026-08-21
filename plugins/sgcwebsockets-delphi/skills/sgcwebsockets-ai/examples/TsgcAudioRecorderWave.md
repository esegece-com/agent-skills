# TsgcAudioRecorderWave - Example

Extracted from `fOpenAI_RealTime.pas` in the **15.AI/01.QuickStart/06.RealTime** demo: the interface `uses` clause, the `TsgcAudioRecorderWave` instance declarations and the routines that use them.

API reference: [TsgcAudioRecorderWave](../reference/api/TsgcAudioRecorderWave.md)
Source demo: `15.AI/01.QuickStart/06.RealTime` (file `fOpenAI_RealTime.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics,
  Controls, Forms, Dialogs, ExtCtrls, ComCtrls, StdCtrls,
  // sgc
  sgcBase_Classes, sgcSocket_Classes,
  sgcTCP_Classes, sgcWebSocket_Classes, sgcWebSocket_API_OpenAI,
  sgcWebSocket_APIs, sgcWebSocket_Classes_Indy, sgcWebSocket_Client,
  sgcWebSocket, sgcAI_AudioRecorder, sgcAI_AudioRecorder_Wave, sgcAI;

    sgcAudioRecorder: TsgcAudioRecorderWave;

```

