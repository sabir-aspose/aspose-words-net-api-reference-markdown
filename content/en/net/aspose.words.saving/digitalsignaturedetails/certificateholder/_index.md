---
title: "CertificateHolder"
second_title: "Aspose.Words for .NET"
description: "Discover the DigitalSignatureDetails CertificateHolder property to manage your document's signing certificate effortlessly. Enhance security and streamline processes!"
type: docs
url: "/net/aspose.words.saving/digitalsignaturedetails/certificateholder/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/digitalsignaturedetails/certificateholder/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:40+00:00"
---
## DigitalSignatureDetails.CertificateHolder property {#digitalsignaturedetailscertificateholder-property}

Gets or sets a `CertificateHolder` object that contains the certificate used to sign a document.

```csharp
public CertificateHolder CertificateHolder { get; set; }
```

## Examples {#examples}

Shows how to sign OOXML document.

```csharp
Document doc = new Document(MyDir + "Document.docx");

CertificateHolder certificateHolder = CertificateHolder.Create(MyDir + "morzal.pfx", "aw");
DigitalSignatureDetails digitalSignatureDetails = new DigitalSignatureDetails(
    certificateHolder,
    new SignOptions() { Comments = "Some comments", SignTime = DateTime.Now });

OoxmlSaveOptions saveOptions = new OoxmlSaveOptions();
saveOptions.DigitalSignatureDetails = digitalSignatureDetails;

Assert.That(digitalSignatureDetails.CertificateHolder, Is.EqualTo(certificateHolder));
Assert.That(digitalSignatureDetails.SignOptions.Comments, Is.EqualTo("Some comments"));

doc.Save(ArtifactsDir + "OoxmlSaveOptions.DigitalSignature.docx", saveOptions);
```

### See Also {#see-also}

* class [CertificateHolder](../../../aspose.words.digitalsignatures/certificateholder/)
* class [DigitalSignatureDetails](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
