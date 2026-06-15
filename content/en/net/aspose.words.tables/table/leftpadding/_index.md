---
title: "LeftPadding"
second_title: "Aspose.Words for .NET"
description: "Discover the Table LeftPadding property, easily adjust cell content spacing in points for enhanced layout control and improved design flexibility."
type: docs
url: "/net/aspose.words.tables/table/leftpadding/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/table/leftpadding/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:59:30+00:00"
---
## Table.LeftPadding property {#tableleftpadding-property}

Gets or sets the amount of space (in points) to add to the left of the contents of cells.

```csharp
public double LeftPadding { get; set; }
```

## Examples {#examples}

Shows how to configure content padding in a table.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Table table = builder.StartTable();
builder.InsertCell();
builder.Write("Row 1, cell 1.");
builder.InsertCell();
builder.Write("Row 1, cell 2.");
builder.EndTable();

// For every cell in the table, set the distance between its contents and each of its borders.
// This table will maintain the minimum padding distance by wrapping text.
table.LeftPadding = 30;
table.RightPadding = 60;
table.TopPadding = 10;
table.BottomPadding = 90;
table.PreferredWidth = PreferredWidth.FromPoints(250);

doc.Save(ArtifactsDir + "DocumentBuilder.SetRowFormatting.docx");
```

### See Also {#see-also}

* class [Table](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
