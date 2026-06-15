---
title: "TableContentAlignment"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Saving.TableContentAlignment enum for precise table content alignment in Markdown exports. Enhance your document formatting effortlessly!"
type: docs
url: "/net/aspose.words.saving/tablecontentalignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/tablecontentalignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:49+00:00"
---
## TableContentAlignment enumeration {#tablecontentalignment-enumeration}

Allows to specify the alignment of the content of the table to be used when exporting into Markdown format.

```csharp
public enum TableContentAlignment
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Auto | `0` | The alignment will be taken from the first paragraph in corresponding table column. |
| Left | `1` | The content of tables will be aligned to the Left. |
| Center | `2` | The content of tables will be aligned to the Center. |
| Right | `3` | The content of tables will be aligned to the Right. |

## Examples {#examples}

Shows how to align contents in tables.

```csharp
DocumentBuilder builder = new DocumentBuilder();

builder.InsertCell();
builder.ParagraphFormat.Alignment = ParagraphAlignment.Right;
builder.Write("Cell1");
builder.InsertCell();
builder.ParagraphFormat.Alignment = ParagraphAlignment.Center;
builder.Write("Cell2");

MarkdownSaveOptions saveOptions = new MarkdownSaveOptions { TableContentAlignment = tableContentAlignment };

builder.Document.Save(ArtifactsDir + "MarkdownSaveOptions.MarkdownDocumentTableContentAlignment.md", saveOptions);

Document doc = new Document(ArtifactsDir + "MarkdownSaveOptions.MarkdownDocumentTableContentAlignment.md");
Table table = doc.FirstSection.Body.Tables[0];

switch (tableContentAlignment)
{
    case TableContentAlignment.Auto:
        Assert.That(table.FirstRow.Cells[0].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Right));
        Assert.That(table.FirstRow.Cells[1].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Center));
        break;
    case TableContentAlignment.Left:
        Assert.That(table.FirstRow.Cells[0].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Left));
        Assert.That(table.FirstRow.Cells[1].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Left));
        break;
    case TableContentAlignment.Center:
        Assert.That(table.FirstRow.Cells[0].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Center));
        Assert.That(table.FirstRow.Cells[1].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Center));
        break;
    case TableContentAlignment.Right:
        Assert.That(table.FirstRow.Cells[0].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Right));
        Assert.That(table.FirstRow.Cells[1].FirstParagraph.ParagraphFormat.Alignment, Is.EqualTo(ParagraphAlignment.Right));
        break;
}
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
