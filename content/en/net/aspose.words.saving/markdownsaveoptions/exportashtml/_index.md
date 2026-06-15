---
title: "ExportAsHtml"
second_title: "Aspose.Words for .NET"
description: "Discover how the MarkdownSaveOptions ExportAsHtml property lets you customize HTML elements for seamless Markdown export. Maximize your content's versatility!"
type: docs
url: "/net/aspose.words.saving/markdownsaveoptions/exportashtml/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownsaveoptions/exportashtml/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:12+00:00"
---
## MarkdownSaveOptions.ExportAsHtml property {#markdownsaveoptionsexportashtml-property}

Allows to specify the elements to be exported to Markdown as raw HTML. Default value is None.

```csharp
public MarkdownExportAsHtml ExportAsHtml { get; set; }
```

## Examples {#examples}

Shows how to export a table to Markdown as raw HTML.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Sample table:");

// Create table.
builder.InsertCell();
builder.ParagraphFormat.Alignment = ParagraphAlignment.Right;
builder.Write("Cell1");
builder.InsertCell();
builder.ParagraphFormat.Alignment = ParagraphAlignment.Center;
builder.Write("Cell2");

MarkdownSaveOptions saveOptions = new MarkdownSaveOptions();
saveOptions.ExportAsHtml = MarkdownExportAsHtml.Tables;

doc.Save(ArtifactsDir + "MarkdownSaveOptions.ExportTableAsHtml.md", saveOptions);
```

### See Also {#see-also}

* enum [MarkdownExportAsHtml](../../markdownexportashtml/)
* class [MarkdownSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
