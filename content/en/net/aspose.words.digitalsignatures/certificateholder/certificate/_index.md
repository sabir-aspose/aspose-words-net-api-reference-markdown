---
title: "Certificate"
second_title: "Aspose.Words for .NET"
description: "Access the X509Certificate2 instance with private keys and certificate chain. Simplify your security management with our CertificateHolder property."
type: docs
url: "/net/aspose.words.digitalsignatures/certificateholder/certificate/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/certificateholder/certificate/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:23+00:00"
---
## CertificateHolder.Certificate property {#certificateholdercertificate-property}

Returns the instance of **X509Certificate2** which holds private, public keys and certificate chain.

```csharp
public X509Certificate2 Certificate { get; }
```

### Return Value {#return-value}

X509Certificate2 instance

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

* class [CertificateHolder](../)
* namespace [Aspose.Words.DigitalSignatures](../../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../../)
