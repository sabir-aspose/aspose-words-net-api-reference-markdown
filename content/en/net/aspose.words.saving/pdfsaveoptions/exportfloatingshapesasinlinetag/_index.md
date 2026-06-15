---
title: "ExportFloatingShapesAsInlineTag"
second_title: "Aspose.Words for .NET"
description: "Define how floating shapes appear in PDF by setting ExportFloatingShapesAsInlineTag for precise structure and layout control."
type: docs
url: "/net/aspose.words.saving/pdfsaveoptions/exportfloatingshapesasinlinetag/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pdfsaveoptions/exportfloatingshapesasinlinetag/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:46+00:00"
---
## PdfSaveOptions.ExportFloatingShapesAsInlineTag property {#pdfsaveoptionsexportfloatingshapesasinlinetag-property}

Gets or sets a value determining whether floating shapes are exported as inline tags in the document structure.

```csharp
public bool ExportFloatingShapesAsInlineTag { get; set; }
```

## Remarks {#remarks}

Default value is `false` and floating shapes will be exported as block-level tags, placed after the paragraph in which they are anchored.

When the value is `true` floating shapes will be exported as inline tags, placed within the paragraph where they are anchored.

This value is ignored when [`ExportDocumentStructure`](../exportdocumentstructure/) is `false`.

## Examples {#examples}

Shows how to export floating shapes as inline tags.

```csharp
Document doc = new Document(MyDir + "Floating object.docx");

PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.ExportFloatingShapesAsInlineTag = true;

doc.Save(ArtifactsDir + "PdfSaveOptions.ExportFloatingShapesAsInlineTag.pdf", saveOptions);
```

### See Also {#see-also}

* class [PdfSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
