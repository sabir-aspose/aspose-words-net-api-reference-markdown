---
title: "TopPadding"
second_title: "Aspose.Words for .NET"
description: "Discover the Table TopPadding property, easily adjust space in points above cell contents for enhanced layout control and improved readability."
type: docs
url: "/net/aspose.words.tables/table/toppadding/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/table/toppadding/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:59:43+00:00"
---
## Table.TopPadding property {#tabletoppadding-property}

Gets or sets the amount of space (in points) to add above the contents of cells.

```csharp
public double TopPadding { get; set; }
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
