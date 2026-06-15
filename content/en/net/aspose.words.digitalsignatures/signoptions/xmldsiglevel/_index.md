---
title: "XmlDsigLevel"
second_title: "Aspose.Words for .NET"
description: "Discover the XmlDsigLevel property in SignOptions, defining digital signature strength per XMLDSig standards. Ensure secure and reliable signatures!"
type: docs
url: "/net/aspose.words.digitalsignatures/signoptions/xmldsiglevel/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/signoptions/xmldsiglevel/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:58+00:00"
---
## SignOptions.XmlDsigLevel property {#signoptionsxmldsiglevel-property}

Specifies the level of a digital signature based on XML-DSig standard. The default value is XmlDSig.

```csharp
public XmlDsigLevel XmlDsigLevel { get; set; }
```

## Remarks {#remarks}

Different levels of XAdES signatures can be created starting from Office 2010.

## Examples {#examples}

Shows how to sign document based on XML-DSig standard.

```csharp
CertificateHolder certificateHolder = CertificateHolder.Create(MyDir + "morzal.pfx", "aw");
SignOptions signOptions = new SignOptions { XmlDsigLevel = XmlDsigLevel.XAdEsEpes };

string inputFileName = MyDir + "Document.docx";
string outputFileName = ArtifactsDir + "DigitalSignatureUtil.XmlDsig.docx";
DigitalSignatureUtil.Sign(inputFileName, outputFileName, certificateHolder, signOptions);
```

### See Also {#see-also}

* enum [XmlDsigLevel](../../xmldsiglevel/)
* class [SignOptions](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
