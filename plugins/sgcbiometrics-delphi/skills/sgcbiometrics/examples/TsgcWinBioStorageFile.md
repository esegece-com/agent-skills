# TsgcWinBioStorageFile - Example

Extracted from `FFingerPrint.pas` in the **FingerPrint** demo: the interface `uses` clause, the `TsgcWinBioStorageFile` instance declarations and the routines that use them.

API reference: [TsgcWinBioStorageFile](../reference/api/TsgcWinBioStorageFile.md)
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

    StorageFile: TsgcWinBioStorageFile;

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

procedure TFRMFingerPrint.DoReadINI;
var
  oINI: TINIFile;
begin
  oINI := TINIFile.Create(ChangeFileExt(Application.ExeName, '.ini'));
  Try
    StorageFile.StorageOptions.DatabaseId := oINI.ReadString('STORAGE', 'DatabaseId', '{3478E3EF-0A0E-40C5-9179-F95144C47CE1}');
  Finally
    FreeAndNil(oINI);
  End;
end;

procedure TFRMFingerPrint.StorageFileAddDatabase(Sender: TObject; const aDatabaseId:
    WINBIO_UUID; aUnitId: Integer);
begin
  DoLog('AddDatabase: ' + aDatabaseId.Guid + ' ' + IntToStr(aUnitId));
end;

procedure TFRMFingerPrint.StorageFileRemoveDatabase(Sender: TObject; const aDatabaseId:
    WINBIO_UUID);
begin
  DoLog('RemoveDatabase: ' +aDatabaseId.Guid);
end;

procedure TFRMFingerPrint.StorageFileAddUnit(Sender: TObject; const aDatabaseId:
    WINBIO_UUID; aUnitId: Integer);
begin
  DoLog('AddUnit: ' + aDatabaseId.Guid + ' ' + IntToStr(aUnitId));
end;

procedure TFRMFingerPrint.StorageFileRemoveUnit(Sender: TObject; const aDatabaseId:
    WINBIO_UUID; aUnitId: Integer);
begin
  DoLog('RemoveUnit: ' + aDatabaseId.Guid + ' ' + IntToStr(aUnitId));
end;

procedure TFRMFingerPrint.FingerPrintEnumBiometricUnit(Sender: TObject; const aUnit:
    WINBIO_UNIT_SCHEMA; const aNum: Integer; const aCount: Integer);
begin
  if aNum = 1 then
  begin
    DoLog('Using unit id: ' + IntToStr(aUnit.UnitId));
    DoLog('Device instance id: ' + aUnit.DeviceInstanceId);
    if FingerPrint.Storage <> nil then
      DoLog('Using database: ' +  StorageFile.StorageOptions.DatabaseId);
  end;
end;

procedure TFRMFingerPrint.StorageFileError(Sender: TObject; const aError:
    string; const aCode: Integer);
begin
  DoLog('Error: ' + aError + ' [' + IntToStr(aCode) + ']');
end;

procedure TFRMFingerPrint.tabPrivatePoolSensorShow(Sender: TObject);
var
  vStorageExists: Boolean;
begin
  btnPrevious.Enabled := True;

  vStorageExists := StorageFile.StorageExists;

  optCreateStorage.Enabled := not vStorageExists;
  optOpenStorage.Enabled := vStorageExists;
  optOpenStorage.Checked := vStorageExists;
  optRebuildStorage.Enabled := vStorageExists;

  DoMessage('Select an option', clBlack);
end;

```

