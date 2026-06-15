---
title: "SignOptions"
second_title: "Aspose.Words for .NET"
description: "Discover how the DigitalSignatureDetails SignOptions property enhances document security by easily managing signing options for seamless digital signatures."
type: docs
url: "/net/aspose.words.saving/digitalsignaturedetails/signoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/digitalsignaturedetails/signoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:49:42+00:00"
---
## DigitalSignatureDetails.SignOptions property {#digitalsignaturedetailssignoptions-property}

Gets or sets a `SignOptions` object used to sign a document.

```csharp
public SignOptions SignOptions { get; set; }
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

* class [SignOptions](../../../aspose.words.digitalsignatures/signoptions/)
* class [DigitalSignatureDetails](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
