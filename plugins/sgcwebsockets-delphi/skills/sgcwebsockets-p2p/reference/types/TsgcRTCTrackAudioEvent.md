# TsgcRTCTrackAudioEvent

kind: event handler type
unit: sgcP2P_RTC_Media

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aPCM: TBytes; aSampleRate, aChannels, aSamplesPerChannel: Integer) of object
```

