---
title: "PdfTextCompression"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.PdfTextCompression enum for efficient PDF content compression, enhancing file size and performance while preserving quality."
type: docs
url: "/net/aspose.words.saving/pdftextcompression/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdftextcompression/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:06+00:00"
---
## PdfTextCompression enumeration {#pdftextcompression-enumeration}

Specifies a type of compression applied to all content in the PDF file except images.

```csharp
public enum PdfTextCompression
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No compression. |
| Flate | `1` | Flate (ZIP) compression. |

## Examples {#examples}

Shows how to apply text compression when saving a document to PDF.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

for (int i = 0; i < 100; i++)
    builder.Writeln("Lorem ipsum dolor sit amet, consectetur adipiscing elit, " +
                    "sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions options = new PdfSaveOptions();

// Set the "TextCompression" property to "PdfTextCompression.None" to not apply any
// compression to text when we save the document to PDF.
// Set the "TextCompression" property to "PdfTextCompression.Flate" to apply ZIP compression
// to text when we save the document to PDF. The larger the document, the bigger the impact that this will have.
options.TextCompression = pdfTextCompression;

doc.Save(ArtifactsDir + "PdfSaveOptions.TextCompression.pdf", options);
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
