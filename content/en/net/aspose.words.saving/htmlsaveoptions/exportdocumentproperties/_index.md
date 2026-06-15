---
title: "ExportDocumentProperties"
second_title: "Aspose.Words for .NET"
description: "Discover how HtmlSaveOptions' ExportDocumentProperties enhances your HTML, MHTML, or EPUB exports by including essential built-in and custom document properties."
type: docs
url: "/net/aspose.words.saving/htmlsaveoptions/exportdocumentproperties/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/htmlsaveoptions/exportdocumentproperties/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:50:57+00:00"
---
## HtmlSaveOptions.ExportDocumentProperties property {#htmlsaveoptionsexportdocumentproperties-property}

Specifies whether to export built-in and custom document properties to HTML, MHTML or EPUB. Default value is `false`.

```csharp
public bool ExportDocumentProperties { get; set; }
```

## Examples {#examples}

Shows how to use a specific encoding when saving a document to .epub.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

// Use a SaveOptions object to specify the encoding for a document that we will save.
HtmlSaveOptions saveOptions = new HtmlSaveOptions();
saveOptions.SaveFormat = SaveFormat.Epub;
saveOptions.Encoding = Encoding.UTF8;

// By default, an output .epub document will have all its contents in one HTML part.
// A split criterion allows us to segment the document into several HTML parts.
// We will set the criteria to split the document into heading paragraphs.
// This is useful for readers who cannot read HTML files more significant than a specific size.
saveOptions.DocumentSplitCriteria = DocumentSplitCriteria.HeadingParagraph;

// Specify that we want to export document properties.
saveOptions.ExportDocumentProperties = true;

doc.Save(ArtifactsDir + "HtmlSaveOptions.Doc2EpubSaveOptions.epub", saveOptions);
```

### See Also {#see-also}

* class [HtmlSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
