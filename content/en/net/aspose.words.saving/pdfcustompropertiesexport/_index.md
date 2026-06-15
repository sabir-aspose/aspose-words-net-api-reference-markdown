---
title: "PdfCustomPropertiesExport"
second_title: "Aspose.Words for .NET"
description: "Discover how the Aspose.Words.PdfCustomPropertiesExport enum enhances PDF exports by customizing document properties for optimal results."
type: docs
url: "/net/aspose.words.saving/pdfcustompropertiesexport/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfcustompropertiesexport/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:15+00:00"
---
## PdfCustomPropertiesExport enumeration {#pdfcustompropertiesexport-enumeration}

Specifies the way [`CustomDocumentProperties`](../../aspose.words/document/customdocumentproperties/) are exported to PDF file.

```csharp
public enum PdfCustomPropertiesExport
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | No custom properties are exported. |
| Standard | `1` | Custom properties are exported as entries in /Info dictionary. |
| Metadata | `2` | Custom properties are Metadata. |

## Examples {#examples}

Shows how to export custom properties while converting a document to PDF.

```csharp
Document doc = new Document();

doc.CustomDocumentProperties.Add("Company", "My value");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions options = new PdfSaveOptions();

// Set the "CustomPropertiesExport" property to "PdfCustomPropertiesExport.None" to discard
// custom document properties as we save the document to .PDF.
// Set the "CustomPropertiesExport" property to "PdfCustomPropertiesExport.Standard"
// to preserve custom properties within the output PDF document.
// Set the "CustomPropertiesExport" property to "PdfCustomPropertiesExport.Metadata"
// to preserve custom properties in an XMP packet.
options.CustomPropertiesExport = pdfCustomPropertiesExportMode;

doc.Save(ArtifactsDir + "PdfSaveOptions.CustomPropertiesExport.pdf", options);
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
