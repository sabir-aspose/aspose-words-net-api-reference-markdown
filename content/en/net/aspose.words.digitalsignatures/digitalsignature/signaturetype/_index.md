---
title: "SignatureType"
second_title: "Aspose.Words for .NET"
description: "Discover the DigitalSignature SignatureType property to easily identify your digital signature type and enhance your document security today!"
type: docs
url: "/net/aspose.words.digitalsignatures/digitalsignature/signaturetype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/digitalsignature/signaturetype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:32+00:00"
---
## DigitalSignature.SignatureType property {#digitalsignaturesignaturetype-property}

Gets the type of the digital signature.

```csharp
public DigitalSignatureType SignatureType { get; }
```

## Examples {#examples}

Shows how to validate and display information about each signature in a document.

```csharp
Document doc = new Document(MyDir + "Digitally signed.docx");

foreach (DigitalSignature signature in doc.DigitalSignatures)
{
    Console.WriteLine($"{(signature.IsValid ? "Valid" : "Invalid")} signature: ");
    Console.WriteLine($"\tReason:\t{signature.Comments}");
    Console.WriteLine($"\tType:\t{signature.SignatureType}");
    Console.WriteLine($"\tSign time:\t{signature.SignTime}");
    Console.WriteLine($"\tSubject name:\t{signature.CertificateHolder.Certificate.SubjectName}");
    Console.WriteLine($"\tIssuer name:\t{signature.CertificateHolder.Certificate.IssuerName.Name}");
    Console.WriteLine();
}
```

### See Also {#see-also}

* enum [DigitalSignatureType](../../digitalsignaturetype/)
* class [DigitalSignature](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
