---
title: "TextWrapping"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Tables.TextWrapping enum for efficient text wrapping around tables. Enhance your document formatting with ease!"
type: docs
url: "/net/aspose.words.tables/textwrapping/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/textwrapping/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:59:47+00:00"
---
## TextWrapping enumeration {#textwrapping-enumeration}

Specifies how text is wrapped around the table.

```csharp
public enum TextWrapping
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | Text and table is displayed in the order of their appearance in the document. |
| Around | `1` | Text is wrapped around the table occupying available side space. |
| Default | `0` | Default value. |

## Examples {#examples}

Shows how to work with table text wrapping.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Table table = builder.StartTable();
builder.InsertCell();
builder.Write("Cell 1");
builder.InsertCell();
builder.Write("Cell 2");
builder.EndTable();
table.PreferredWidth = PreferredWidth.FromPoints(300);

builder.Font.Size = 16;
builder.Writeln("Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.");

// Set the "TextWrapping" property to "TextWrapping.Around" to get the table to wrap text around it,
// and push it down into the paragraph below by setting the position.
table.TextWrapping = TextWrapping.Around;
table.AbsoluteHorizontalDistance = 100;
table.AbsoluteVerticalDistance = 20;

doc.Save(ArtifactsDir + "Table.WrapText.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words.Tables](../../aspose.words.tables/)
* assembly [Aspose.Words](../../)
