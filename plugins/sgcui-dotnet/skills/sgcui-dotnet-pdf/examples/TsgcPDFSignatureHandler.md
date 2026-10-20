# TsgcPDFSignatureHandler - Example

From the shipped demo `PDF\PDFSignature\MainForm.cs`, trimmed to the parts that touch
`TsgcPDFSignatureHandler`. Open the demo for the whole program.

```csharp
using System;
using System.Drawing;
using System.IO;
using System.Windows.Forms;
using esegece.sgcPDF;

        private void btnListCertsClick(object Sender, EventArgs e)
        {
            memoLog.Clear();
            Log("Listing certificates from Windows certificate store...");
            lstCerts.Items.Clear();

            TsgcPDFSignatureHandler vHandler = new TsgcPDFSignatureHandler();
            TsgcStringList vCerts = vHandler.ListCertificates();
            if (vCerts.Count == 0)
            {
                Log("No certificates found in the personal store.");
                Log("Install a certificate to use digital signing.");
            }
            else
            {
                for (int I = 0; I < vCerts.Count; I++)
                {
                    lstCerts.Items.Add(vCerts[I]);
                    Log("  [" + sgcPDF_RTL.IntToStr(I) + "] " + vCerts[I]);
                }
                Log("");
                Log("Found " + sgcPDF_RTL.IntToStr(vCerts.Count) + " certificate(s).");
                Log("Select one and click \"Sign PDF\".");
            }
        }

        private void btnSignClick(object Sender, EventArgs e)
        {
            if (lstCerts.SelectedIndex < 0)
            {
                MessageBox.Show(this, "Please list certificates and select one first.", Text);
                return;
            }

            if (dlgOpen.ShowDialog(this) != DialogResult.OK)
                return;

            memoLog.Clear();
            string vCertName = (string)lstCerts.Items[lstCerts.SelectedIndex];
            Log("Signing PDF: " + Path.GetFileName(dlgOpen.FileName));
            Log("Certificate: " + vCertName);

            TsgcPDFSignatureHandler vHandler = new TsgcPDFSignatureHandler();
            try
            {
                // Load certificate
                vHandler.LoadCertificateFromStore(vCertName);
                TsgcPDFCertificateInfo vCertInfo = vHandler.GetCertificateInfo();
                Log("Certificate loaded:");
                Log("  Subject: " + vCertInfo.SubjectName);
                Log("  Issuer: " + vCertInfo.IssuerName);
                Log("  Valid: " + vCertInfo.NotBefore.ToShortDateString() + " - " +
                    vCertInfo.NotAfter.ToShortDateString());

                // Set signature properties
                vHandler.Reason = edtReason.Text;
                vHandler.Location = edtLocation.Text;
                vHandler.SignerName = vCertName;
                vHandler.HashAlgorithm = TsgcPDFSignatureHashAlgorithm.shaSHA256;

                // Set visible signature field
                vHandler.SetField("Signature1", 0, 50, 50, 250, 100);

                // Sign and save
                if (dlgSave.ShowDialog(this) == DialogResult.OK)
                {
                    vHandler.SignDocument(dlgOpen.FileName, dlgSave.FileName);
                    Log("");
                    Log("PDF signed successfully!");
                    Log("Saved to: " + dlgSave.FileName);
                    Log("Done!");
                }
            }
            catch (Exception E)
            {
                Log("");
                Log("ERROR: " + E.Message);
            }
        }
```
