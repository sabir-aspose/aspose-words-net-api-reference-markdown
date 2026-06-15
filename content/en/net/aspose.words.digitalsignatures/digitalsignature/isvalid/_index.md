---
title: "IsValid"
second_title: "Aspose.Words for .NET"
description: "Ensure document integrity with the DigitalSignature IsValid property, confirming authenticity and protection against tampering. Trust your digital signatures!"
type: docs
url: "/net/aspose.words.digitalsignatures/digitalsignature/isvalid/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/digitalsignature/isvalid/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:30+00:00"
---
## DigitalSignature.IsValid property {#digitalsignatureisvalid-property}

Returns `true` if this digital signature is valid and the document has not been tampered with.

```csharp
public bool IsValid { get; }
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

* class [DigitalSignature](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
