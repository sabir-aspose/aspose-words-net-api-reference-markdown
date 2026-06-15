---
title: "Permissions"
second_title: "Aspose.Words for .NET"
description: "Discover the PdfEncryptionDetails Permissions property, which defines user operations on encrypted PDFs. Unlock secure document management with customizable access!"
type: docs
url: "/net/aspose.words.saving/pdfencryptiondetails/permissions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfencryptiondetails/permissions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:30+00:00"
---
## PdfEncryptionDetails.Permissions property {#pdfencryptiondetailspermissions-property}

Specifies the operations that are allowed to a user on an encrypted PDF document. The default value is DisallowAll.

```csharp
public PdfPermissions Permissions { get; set; }
```

## Examples {#examples}

Shows how to set permissions on a saved PDF document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Hello world!");

// Extend permissions to allow the editing of annotations.
PdfEncryptionDetails encryptionDetails =
    new PdfEncryptionDetails("password", string.Empty, PdfPermissions.ModifyAnnotations | PdfPermissions.DocumentAssembly);

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions saveOptions = new PdfSaveOptions();
// Enable encryption via the "EncryptionDetails" property.
saveOptions.EncryptionDetails = encryptionDetails;

// When we open this document, we will need to provide the password before accessing its contents.
doc.Save(ArtifactsDir + "PdfSaveOptions.EncryptionPermissions.pdf", saveOptions);
```

### See Also {#see-also}

* enum [PdfPermissions](../../pdfpermissions/)
* class [PdfEncryptionDetails](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
