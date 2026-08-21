# TsgcWinBioFingerPrint - Example

Extracted from `FFingerPrint.pas` in the **FingerPrint** demo: the interface `uses` clause, the `TsgcWinBioFingerPrint` instance declarations and the routines that use them.

API reference: [TsgcWinBioFingerPrint](../reference/api/TsgcWinBioFingerPrint.md)
Source demo: `FingerPrint` (file `FFingerPrint.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ComCtrls, jpeg, ExtCtrls,
  // sgc
  sgcBiometrics_WinBio_Types, sgcBiometrics, sgcBiometrics_WinBio_Storage,
  sgcBiometrics_WinBio_Storage_File, sgcBiometrics_Classes,
  sgcBiometrics_Client, sgcBiometrics_WinBio_Client,
  sgcBiometrics_WinBio_Client_FingerPrint;

    FingerPrint: TsgcWinBioFingerPrint;

procedure TFRMFingerPrint.btnNextClick(Sender: TObject);
var
  oIdentity: WINBIO_IDENTITY;
begin
  if PageControl1.ActivePage = tabStart then
  begin
    if optSystemSensorPool.Checked then
    begin
      FingerPrint.Storage := nil;
      PageControl1.ActivePage := tabSensors;
    end
    else if optPrivateSensorPool.Checked then
    begin
      FingerPrint.Storage := StorageFile;
      PageControl1.ActivePage := tabPrivatePoolSensor;
    end
    else if optCaptureSample.Checked then
    begin
      if not sgcIsAdmin then
        raise Exception.Create('Your application does NOT have Administrator level privileges!');

      FingerPrint.Storage := nil;
      DoMessage('Put finger over sensor to identiy', clBlack);
      FingerPrint.CaptureSample;
    end;
  end
  else if PageControl1.ActivePage = tabPrivatePoolSensor then
  begin
    if optOpenStorage.Checked then
      PageControl1.ActivePage := tabSensors
    else if optCreateStorage.Checked then
    begin
      if not sgcIsAdmin then
        raise Exception.Create('Your application does NOT have Administrator level privileges!');
      FingerPrint.InitializeSensors;
    end
    else
    begin
      if not sgcIsAdmin then
        raise Exception.Create('Your application does NOT have Administrator level privileges!');
      FingerPrint.RebuildStorage;
    end;
  end
  else if PageControl1.ActivePage = tabSensors then
  begin
    if optLocate.checked then
    begin
      DoMessage('Press sensor to locate', clBlack);
      FingerPrint.LocateSensor;
    end
    else if optIdentify.checked then
    begin
      DoMessage('Put finger over sensor to identiy', clBlack);
      FingerPrint.Identify;
    end
    else if optEnumEnrollments.Checked then
      FingerPrint.EnumEnrollments
    else if optDeleteTemplate.Checked then
      pageControl1.ActivePage := tabDeleteTemplate
    else if optEnroll.Checked then
      PageControl1.ActivePage := tabEnroll;
  end
  else if PageControl1.ActivePage = tabDeleteTemplate then
  begin
    FillChar(oIdentity, SizeOf(oIdentity), 0);
    if optGUID.Checked then
    begin
      oIdentity._Type := WINBIO_ID_TYPE_GUID;
      oIdentity.TemplateGuid._Guid := StringToGUID(txtDeleteTemplateId.text);
    end
    else if optSID.Checked then
    begin
      oIdentity._Type := WINBIO_ID_TYPE_SID;
//      oIdentity.AccountSid.Data := txtDeleteTemplateId.Text;
    end;

    case cboDeleteTemplateSubFactor.ItemIndex of
      0: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_RH_THUMB);
      1: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_RH_INDEX_FINGER);
      2: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_RH_MIDDLE_FINGER);
      3: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_RH_RING_FINGER);
      4: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_RH_LITTLE_FINGER);

      5: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_LH_THUMB);
      6: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_LH_INDEX_FINGER);
      7: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_LH_MIDDLE_FINGER);
      8: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_LH_RING_FINGER);
      9: FingerPrint.DeleteTemplate(oIdentity, WINBIO_ANSI_381_POS_LH_LITTLE_FINGER);
    end;
  end
  else if PageControl1.ActivePage = tabEnroll then
  begin
    // ... right
    if optRH_THUMB.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_RH_THUMB)
    else if optRH_INDEX_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_RH_INDEX_FINGER)
    else if optRH_MIDDLE_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_RH_MIDDLE_FINGER)
    else if optRH_RING_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_RH_RING_FINGER)
    else if optRH_LITTLE_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_RH_LITTLE_FINGER)
    // ... left
    else if optLH_THUMB.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_LH_THUMB)
    else if optLH_INDEX_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_LH_INDEX_FINGER)
    else if optLH_MIDDLE_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_LH_MIDDLE_FINGER)
    else if optLH_RING_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_LH_RING_FINGER)
    else if optLH_LITTLE_FINGER.Checked then
      FingerPrint.EnrollBiometric(WINBIO_ANSI_381_POS_LH_LITTLE_FINGER);
  end;
end;

procedure TFRMFingerPrint.chkAsynchronousClick(Sender: TObject);
begin
  FingerPrint.Asynchronous := chkAsynchronous.Checked;
end;

procedure TFRMFingerPrint.FingerPrintAfterInitializeStorage(Sender: TObject; const
    aDatabaseId: WINBIO_GUID);
begin
  DoLog('Start Biometric Service');
  ExecAndWait('net start WbioSrvc', True);

  DoLog('Restart Biometric Service');
  // ... do full service restart
  ExecAndWait('net stop WbioSrvc', True);
  sleep(3000);
  ExecAndWait('net start WbioSrvc', True);
  sleep(3000);

  DoLog('Application must be restarted!!!');
  sleep(3000);
  Halt(0);
end;

procedure TFRMFingerPrint.FingerPrintBeforeInitializeStorage(Sender: TObject; const
    aDatabaseId: WINBIO_GUID);
begin
  DoLog('Stop Biometric Service');
  ExecAndWait('net stop WbioSrvc', True);
end;

procedure TFRMFingerPrint.FingerPrintCancel(Sender: TObject; const
    aSession: Cardinal);
begin
  DoLog('Cancelled operation.');
end;

procedure TFRMFingerPrint.FingerPrintCaptureSample(Sender: TObject; const
    aSample: WINBIO_BIR; const aHeader: WINBIO_BIR_HEADER; const
    aAnsiBdbHeader: WINBIO_BDB_ANSI_381_HEADER; const aAnsiBdbRecord:
    WINBIO_BDB_ANSI_381_RECORD; const aFirstPixel: PByte);
var
  x, y: integer;
  oBMP: TBitmap;
  oByte: Byte;
  vFilePath: String;
begin
  DoLog('Sample captured: ' +
    'Width --> ' + IntToStr(aAnsiBdbHeader.VerticalScanResolution) + ' ' +
    'Height --> ' + IntToStr(aAnsiBdbHeader.HorizontalImageResolution) + ' ' +
    'PixelDepth --> ' + IntToStr(aAnsiBdbHeader.PixelDepth));

  oBMP := TBitmap.Create;
  Try
    oBMP.SetSize(aAnsiBdbHeader.VerticalScanResolution, aAnsiBdbHeader.HorizontalImageResolution);
    oBMP.PixelFormat := pf8bit;
    for y := 0 to aAnsiBdbRecord.VerticalLineLength - 1 do
    begin
      for x := 0 to aAnsiBdbRecord.HorizontalLineLength - 1 do
      begin
        oByte := aFirstPixel[(y * aAnsiBdbHeader.VerticalScanResolution) + x];
        oBMP.Canvas.Pixels[x, y] := RGB(oByte, oByte, oByte);
      end;
    end;
    vFilePath := IncludeTrailingPathDelimiter(GetEnvironmentVariable('TEMP')) + 'fingerprint.bmp';
    oBMP.SaveToFile(vFilePath);
    imgFingerprint.Picture.LoadFromFile(vFilePath);
  Finally
    FreeAndNil(oBMP);
  End;
end;

procedure TFRMFingerPrint.FingerPrintCaptureSampleReject(Sender: TObject; const
    aSample: WINBIO_BIR; aRejectDetail: WINBIO_REJECT_DETAIL);
begin
  DoLog('Bad Capture Sample');
end;

procedure TFRMFingerPrint.FingerPrintCloseSession(Sender: TObject; const
    aSession: Cardinal);
begin
  DoLog('Session Closed');
end;

procedure TFRMFingerPrint.FingerPrintEnrollBegin(Sender: TObject);
var
  vMessage: string;
begin
  vMessage := 'Begin Enrollment';
  DoLog(vMessage);
  DoMessage(vMessage);
end;

{ ... truncated, see the full demo at FingerPrint/FFingerPrint.pas }
```

