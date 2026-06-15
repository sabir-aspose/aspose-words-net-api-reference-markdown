---
title: "DigitalSignatureDetails"
second_title: "Aspose.Words for .NET"
description: "Discover the DigitalSignatureDetails constructor to easily initialize digital signature instances, enhancing your application's security and efficiency."
type: docs
url: "/net/aspose.words.saving/digitalsignaturedetails/digitalsignaturedetails/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/digitalsignaturedetails/digitalsignaturedetails/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:41+00:00"
---
## DigitalSignatureDetails constructor {#digitalsignaturedetails-constructor}

Initializes a new instance of [`DigitalSignatureDetails`](../) class.

```csharp
public DigitalSignatureDetails(CertificateHolder certificateHolder, SignOptions signOptions)
```

| Parameter | Type | Description |
| --- | --- | --- |
| certificateHolder | CertificateHolder | A certificate holder which contains the certificate itself. |
| signOptions | SignOptions | Signature options to use for signing a document. |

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
* class [SignOptions](../../../aspose.words.digitalsignatures/signoptions/)
* class [DigitalSignatureDetails](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
