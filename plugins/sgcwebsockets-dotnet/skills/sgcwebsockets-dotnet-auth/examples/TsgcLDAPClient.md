# TsgcLDAPClient - Example

From the shipped demo `26.Authentication\05.LDAP_ActiveDirectory\LDAP\FRMLDAP.cs`, trimmed to the parts that touch
`TsgcLDAPClient`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading;
using System.Windows.Forms;
using esegece.sgcWebSockets;

        private void DoConnect()
        {
            TsgcLDAPClient oLDAP = FForm.LDAP;
            // ... TCP connection, then the LDAPS handshake or the StartTLS upgrade
            oLDAP.Connect();
            if (oLDAP.BindDN == "" && oLDAP.Password == "")
                FForm.DoLog("#anonymous session, no bind");
            else if (oLDAP.Bind(oLDAP.BindDN, oLDAP.Password))
                FForm.DoLog("#bound as " + oLDAP.BindDN);
            else
                FForm.DoLog("#bind rejected (" + oLDAP.LastResultCode.ToString() +
                    "): " + oLDAP.LastErrorMessage);
        }

        private void DoAuthenticate()
        {
            TsgcLDAPClient oLDAP = FForm.LDAP;
            // ... binds as the user, then binds again with BindDN / Password
            if (oLDAP.Authenticate(FParam1, FParam2, out FUserDN))
                FResultText = "Valid credentials";
            else
                FResultText = "Rejected (" + oLDAP.LastResultCode.ToString() + "): " +
                    oLDAP.LastErrorMessage;
            FForm.DoLog("#authenticate " + FParam1 + ": " + FResultText);
            if (FUserDN != "")
                FForm.DoLog("#user DN: " + FUserDN);
        }

        internal TsgcLDAPClient LDAP;
        public FRMLDAP()
        {
            InitializeComponent();

            LDAP = new TsgcLDAPClient();
            LDAP.OnConnect += LDAPConnect;
            LDAP.OnDisconnect += LDAPDisconnect;
            LDAP.OnError += LDAPError;
        }
```
