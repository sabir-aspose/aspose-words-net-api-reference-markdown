---
title: "TextWrapping"
second_title: "Aspose.Words for .NET"
description: "Discover the Table TextWrapping property to easily manage text flow in your tables. Enhance readability and design with flexible text options!"
type: docs
url: "/net/aspose.words.tables/table/textwrapping/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/table/textwrapping/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:59:41+00:00"
---
## Table.TextWrapping property {#tabletextwrapping-property}

Gets or sets `TextWrapping` for table.

```csharp
public TextWrapping TextWrapping { get; set; }
```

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

* enum [TextWrapping](../../textwrapping/)
* class [Table](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
