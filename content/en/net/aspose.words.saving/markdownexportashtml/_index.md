---
title: "MarkdownExportAsHtml"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Saving.MarkdownExportAsHtml enum to effortlessly convert Markdown elements to raw HTML, enhancing your document export options."
type: docs
url: "/net/aspose.words.saving/markdownexportashtml/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/markdownexportashtml/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:08+00:00"
---
## MarkdownExportAsHtml enumeration {#markdownexportashtml-enumeration}

Allows to specify the elements to be exported to Markdown as raw HTML.

```csharp
[Flags]
public enum MarkdownExportAsHtml
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | Export all elements using Markdown syntax without any raw HTML. |
| Tables | `1` | Export tables as raw HTML. |
| NonCompatibleTables | `2` | Export tables that cannot be correctly represented in pure Markdown as raw HTML. |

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

Shows how to export tables that cannot be correctly represented in pure Markdown as raw HTML.

```csharp
string outputPath = ArtifactsDir + "MarkdownSaveOptions.NonCompatibleTables.md";

Document doc = new Document(MyDir + "Non compatible table.docx");

// With the "NonCompatibleTables" option, you can export tables that have a complex structure with merged cells
// or nested tables to raw HTML and leave simple tables in Markdown format.
MarkdownSaveOptions saveOptions = new MarkdownSaveOptions();
saveOptions.ExportAsHtml = MarkdownExportAsHtml.NonCompatibleTables;

doc.Save(outputPath, saveOptions);
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
