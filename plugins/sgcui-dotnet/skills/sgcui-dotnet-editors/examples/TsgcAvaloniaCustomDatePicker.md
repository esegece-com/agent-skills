# TsgcAvaloniaCustomDatePicker - Example

From the shipped demo `Editors\DataFormAvalonia\SelfCheck.cs`, trimmed to the parts that touch
`TsgcAvaloniaCustomDatePicker`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Data;
using System.Diagnostics;
using System.IO;
using System.Threading;
using Avalonia;
using Avalonia.Controls;
using Avalonia.Controls.ApplicationLifetimes;
using Avalonia.Interactivity;
using Avalonia.Media;
using Avalonia.Media.Imaging;
using Avalonia.Threading;
using esegece.sgcEditors;
using esegece.sgcUICore;

        private void DoRunObjectsTest()
        {
            tabPages.SelectedIndex = 2;
            DoIdle();
            TsgcAvaloniaDataForm oForm = dfObjects;
            DoCheck("the object form has one field per property", oForm.Fields.Count == 6);
            DoCheckText("Display(Name) gives the caption", oForm.FindItem("df_Name").Caption, "Full name");
            DoCheck("the attributes give the editors",
                (oForm.EditorOf("Name") is TsgcAvaloniaButtonEdit) && (oForm.EditorOf("Age") is TsgcAvaloniaSpinEdit) &&
                (oForm.EditorOf("Level") is TsgcAvaloniaRadioGroup) && (oForm.EditorOf("Notes") is TsgcAvaloniaMemo) &&
                (oForm.EditorOf("Joined") is TsgcAvaloniaCustomDatePicker));
            DoCheck("Display(GroupName) gives the groups",
                (oForm.FindItem("df_Name").Parent != null) && (oForm.FindItem("df_Name").Parent.Caption == "Contact") &&
                (oForm.FindItem("df_Level").Parent != null) && (oForm.FindItem("df_Level").Parent.Caption == "Membership"));
            DoCheck("Required gives the star", oForm.FindItem("df_Name").Required);
            DoCheckText("the first object is loaded", DoValue(oForm, "Name"), "Laura Gomez");

            ((TsgcAvaloniaButtonEdit)oForm.EditorOf("Email")).Text = "not an e-mail";
            DoCheck("EmailAddress blocks Post", !oForm.RunAction(TsgcDataFormAction.edaPost));
            ((TsgcAvaloniaButtonEdit)oForm.EditorOf("Email")).Text = "laura@contoso.example";
            DoCheck("a valid e-mail posts", oForm.RunAction(TsgcDataFormAction.edaPost) &&
                (FContacts[0].Email == "laura@contoso.example"));

            DoCheck("New adds an object", oForm.RunAction(TsgcDataFormAction.edaNew) && (FContacts.Count == 4));
            DoCheck("a new object starts today", FContacts[3].Joined == DateTime.Today);
            DoCheck("the required name blocks Post", !oForm.RunAction(TsgcDataFormAction.edaPost));
            memPaste.Text = "";
            DoClick(btnSample);
            DoClick(btnPaste);
            DoWaitPaste(oForm);
            DoCheckText("rule based Smart Paste fills the name", DoValue(oForm, "Name"), "Carlos Diaz");
            DoCheckText("and the age", DoValue(oForm, "Age"), "45");
            DoCheck("and the level", ((TsgcAvaloniaRadioGroup)oForm.EditorOf("Level")).ItemIndex == 2);
            DoCheck("the pasted object posts", oForm.RunAction(TsgcDataFormAction.edaPost) &&
                (FContacts[3].Name == "Carlos Diaz") && (FContacts[3].Level == TContactLevel.Gold) &&
                (FContacts[3].Age == 45));
            DoCheck("Delete removes it", oForm.RunAction(TsgcDataFormAction.edaDelete) && (FContacts.Count == 3));
        }
```
