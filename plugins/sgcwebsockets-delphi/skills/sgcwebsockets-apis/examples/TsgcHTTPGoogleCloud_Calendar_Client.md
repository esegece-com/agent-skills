# TsgcHTTPGoogleCloud_Calendar_Client - Example

Extracted from `FGoogleCalendar.pas` in the **20.HTTP_Protocol/03.Google/02.Google_Calendar** demo: the interface `uses` clause, the `TsgcHTTPGoogleCloud_Calendar_Client` instance declarations and the routines that use them.

API reference: [TsgcHTTPGoogleCloud_Calendar_Client](../reference/api/TsgcHTTPGoogleCloud_Calendar_Client.md)
Source demo: `20.HTTP_Protocol/03.Google/02.Google_Calendar` (file `FGoogleCalendar.pas`)

```pascal
uses
  Windows, Messages, SysUtils, Variants, Classes, Graphics, Controls, Forms,
  Dialogs, StdCtrls, ExtCtrls, DateUtils, sgcBase_Classes, sgcHTTP_Google_Cloud,
  sgcHTTP_Google_Calendar, sgcHTTP, ComCtrls, UITypes, System.ImageList,
  Vcl.ImgList;

    GoogleCalendar: TsgcHTTPGoogleCloud_Calendar_Client;

procedure TFRMGoogleCalendar.btnConnectClick(Sender: TObject);
begin
  GoogleCalendar.GoogleCloudOptions.OAuth2.ClientId := txtClientId.Text;
  GoogleCalendar.GoogleCloudOptions.OAuth2.ClientSecret := txtClientSecret.Text;

  DoLoadCalendars;
end;

procedure TFRMGoogleCalendar.btnExecuteACLClick(Sender: TObject);
var
  oResource: TsgcGoogleCalendarResource_ACL;
  oWatch: TsgcGoogleCalendarWatch;
begin
  DoAuthenticate;

  case cboACL.ItemIndex of
    0:
      DoLog(GoogleCalendar.ACL_Delete(txtACLCalendarId.Text,
        txtACLRuleId.Text));
    1:
      DoLog(GoogleCalendar.ACL_Get(txtACLCalendarId.Text, txtACLRuleId.Text));
    2:
      begin
        oResource := TsgcGoogleCalendarResource_ACL.Create;
        Try
          oResource.Role := gcrOwner;
          oResource.Scope._type := gcstDefault;
          DoLog(GoogleCalendar.ACL_Insert(txtACLCalendarId.Text, oResource));
        Finally
          oResource.Free;
        End;
      end;
    3:
      DoLog(GoogleCalendar.ACL_List(txtACLCalendarId.Text));
    4:
      begin
        oResource := TsgcGoogleCalendarResource_ACL.Create;
        Try
          oResource.Role := gcrReader;
          oResource.Scope._type := gcstDefault;
          DoLog(GoogleCalendar.ACL_Patch(txtACLCalendarId.Text,
            txtACLRuleId.Text, oResource));
        Finally
          oResource.Free;
        End;
      end;
    5:
      begin
        oResource := TsgcGoogleCalendarResource_ACL.Create;
        Try
          oResource.Role := gcrReader;
          oResource.Scope._type := gcstDefault;
          DoLog(GoogleCalendar.ACL_Update(txtACLCalendarId.Text,
            txtACLRuleId.Text, oResource));
        Finally
          oResource.Free;
        End;
      end;
    6:
      begin
        oWatch := TsgcGoogleCalendarWatch.Create;
        Try
          oWatch.id := FormatDateTime('yyyymmddhhnnsszzz', Now);
          DoLog(GoogleCalendar.ACL_Watch(txtACLCalendarId.Text, oWatch));
        Finally
          oWatch.Free;
        End;
      end;
  end;
end;

procedure TFRMGoogleCalendar.btnExecuteCalendarClick(Sender: TObject);
var
  oResource: TsgcGoogleCalendarResource_Calendar;
begin
  case cboCalendar.ItemIndex of
    0:
      DoLog(GoogleCalendar.Calendar_Clear(txtCalendarId.Text));
    1:
      DoLog(GoogleCalendar.Calendar_Delete(txtCalendarId.Text));
    2:
      DoLog(GoogleCalendar.Calendar_Get(txtCalendarId.Text));
    3:
      begin
        oResource := TsgcGoogleCalendarResource_Calendar.Create;
        Try
          oResource.Summary := InputBox('Summary',
            'Set the description of New Calendar', '');
          DoLog(GoogleCalendar.Calendar_Insert(oResource));
        Finally
          oResource.Free;
        End;
      end;
    4:
      begin
        oResource := TsgcGoogleCalendarResource_Calendar.Create;
        Try
          oResource.Summary := InputBox('Summary',
            'Patch the description of the Calendar', '');
          DoLog(GoogleCalendar.Calendar_Patch(txtCalendarId.Text, oResource));
        Finally
          oResource.Free;
        End;
      end;
    5:
      begin
        oResource := TsgcGoogleCalendarResource_Calendar.Create;
        Try
          oResource.Summary := InputBox('Summary',
            'Update the description of the Calendar', '');
          DoLog(GoogleCalendar.Calendar_Update(txtCalendarId.Text, oResource));
        Finally
          oResource.Free;
        End;
      end;
  end;
end;

procedure TFRMGoogleCalendar.btnExecuteCalendarListClick(Sender: TObject);
var
  oResource: TsgcGoogleCalendarResource_CalendarList;
  oWatch: TsgcGoogleCalendarWatch;
begin
  case cboCalendarList.ItemIndex of
    0:
      DoLog(GoogleCalendar.CalendarList_Delete(txtCalendarListCalendarId.Text));
    1:
      DoLog(GoogleCalendar.CalendarList_Get(txtCalendarListCalendarId.Text));
    2:
      begin
        oResource := TsgcGoogleCalendarResource_CalendarList.Create;
        Try
          oResource.id := txtCalendarListCalendarId.Text;
          DoLog(GoogleCalendar.CalendarList_Insert(oResource));
        Finally
          oResource.Free;
        End;
      end;
    3:
      DoLog(GoogleCalendar.CalendarList_List);
    4:
      begin
        oResource := TsgcGoogleCalendarResource_CalendarList.Create;
        Try
          oResource.id := txtCalendarListCalendarId.Text;
          oResource.BackgroundColor := '#0088aa';
          oResource.ForegroundColor := '#ffffff';
          DoLog(GoogleCalendar.CalendarList_Patch
            (txtCalendarListCalendarId.Text, oResource, True));
        Finally
          oResource.Free;
        End;
      end;
    5:
      begin
        oResource := TsgcGoogleCalendarResource_CalendarList.Create;
        Try
          oResource.id := txtCalendarListCalendarId.Text;
          oResource.BackgroundColor := '#0088aa';
          oResource.ForegroundColor := '#ffffff';
          DoLog(GoogleCalendar.CalendarList_Update
            (txtCalendarListCalendarId.Text, oResource, True));
        Finally
          oResource.Free;
        End;
      end;
    6:
      begin
        oWatch := TsgcGoogleCalendarWatch.Create;
        Try
          oWatch.id := FormatDateTime('yyyymmddhhnnsszzz', Now);
          DoLog(GoogleCalendar.CalendarList_Watch(oWatch));
        Finally
          oWatch.Free;
        End;
      end;
  end;
end;

procedure TFRMGoogleCalendar.btnExecuteChannelClick(Sender: TObject);
begin
  DoLog(GoogleCalendar.Channel_Stop(txtChannelId.Text,
    txtChannelResourceId.Text));
end;

procedure TFRMGoogleCalendar.btnExecuteColorClick(Sender: TObject);
begin
  DoLog(GoogleCalendar.Color_Get);
end;

{ ... truncated, see the full demo at 20.HTTP_Protocol/03.Google/02.Google_Calendar/FGoogleCalendar.pas }
```

