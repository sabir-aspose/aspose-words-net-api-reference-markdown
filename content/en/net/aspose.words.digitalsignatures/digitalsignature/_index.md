---
title: "DigitalSignature"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.DigitalSignatures.DigitalSignature class for secure document signing and verification. Enhance your document security effortlessly!"
type: docs
url: "/net/aspose.words.digitalsignatures/digitalsignature/"
source_url: "https://reference.aspose.com/words/net/aspose.words.digitalsignatures/digitalsignature/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:25+00:00"
---
## DigitalSignature class {#digitalsignature-class}

Represents a digital signature on a document and the result of its verification.

To learn more, visit the [Work with Digital Signatures](https://docs.aspose.com/words/net/working-with-digital-signatures/) documentation article.

```csharp
public class DigitalSignature
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [ApplicationVersion](../../aspose.words.digitalsignatures/digitalsignature/applicationversion/) { get; } | Gets the application version for the digital signature. |
| [CertificateHolder](../../aspose.words.digitalsignatures/digitalsignature/certificateholder/) { get; } | Returns the certificate holder object that contains the certificate was used to sign the document. |
| [ColorDepth](../../aspose.words.digitalsignatures/digitalsignature/colordepth/) { get; } | Gets the color depth for the digital signature. |
| [Comments](../../aspose.words.digitalsignatures/digitalsignature/comments/) { get; } | Gets the signing purpose comment. |
| [HorizontalResolution](../../aspose.words.digitalsignatures/digitalsignature/horizontalresolution/) { get; } | Gets the horizontal resolution for the digital signature. |
| [IssuerName](../../aspose.words.digitalsignatures/digitalsignature/issuername/) { get; } | Returns the subject distinguished name of the certificate isuuer. |
| [IsValid](../../aspose.words.digitalsignatures/digitalsignature/isvalid/) { get; } | Returns `true` if this digital signature is valid and the document has not been tampered with. |
| [OfficeVersion](../../aspose.words.digitalsignatures/digitalsignature/officeversion/) { get; } | Gets the Office version for the digital signature. |
| [SignatureType](../../aspose.words.digitalsignatures/digitalsignature/signaturetype/) { get; } | Gets the type of the digital signature. |
| [SignatureValue](../../aspose.words.digitalsignatures/digitalsignature/signaturevalue/) { get; } | Gets an array of bytes representing a signature value. |
| [SignTime](../../aspose.words.digitalsignatures/digitalsignature/signtime/) { get; } | Gets the time the document was signed. |
| [SubjectName](../../aspose.words.digitalsignatures/digitalsignature/subjectname/) { get; } | Returns the subject distinguished name of the certificate that was used to sign the document. |
| [VerticalResolution](../../aspose.words.digitalsignatures/digitalsignature/verticalresolution/) { get; } | Gets the vertical resolution for the digital signature. |
| [WindowsVersion](../../aspose.words.digitalsignatures/digitalsignature/windowsversion/) { get; } | Gets the Windows version for the digital signature. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| override [ToString](../../aspose.words.digitalsignatures/digitalsignature/tostring/)() | Returns a user-friendly string that displays the value of this object. |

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

* namespace [Aspose.Words.DigitalSignatures](../../aspose.words.digitalsignatures/)
* assembly [Aspose.Words](../../)
