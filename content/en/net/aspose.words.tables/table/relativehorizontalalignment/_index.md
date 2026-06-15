---
title: "RelativeHorizontalAlignment"
second_title: "Aspose.Words for .NET"
description: "Discover the Table RelativeHorizontalAlignment property to easily adjust your table's horizontal alignment for enhanced layout control and visual appeal."
type: docs
url: "/net/aspose.words.tables/table/relativehorizontalalignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/table/relativehorizontalalignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:59:32+00:00"
---
## Table.RelativeHorizontalAlignment property {#tablerelativehorizontalalignment-property}

Gets or sets floating table relative horizontal alignment.

```csharp
public HorizontalAlignment RelativeHorizontalAlignment { get; set; }
```

## Examples {#examples}

Shows how set the location of floating tables.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Table table = builder.StartTable();
builder.InsertCell();
builder.Write("Table 1, cell 1");
builder.EndTable();
table.PreferredWidth = PreferredWidth.FromPoints(300);

// Set the table's location to a place on the page, such as, in this case, the bottom right corner.
table.RelativeVerticalAlignment = VerticalAlignment.Bottom;
table.RelativeHorizontalAlignment = HorizontalAlignment.Right;

table = builder.StartTable();
builder.InsertCell();
builder.Write("Table 2, cell 1");
builder.EndTable();
table.PreferredWidth = PreferredWidth.FromPoints(300);

// We can also set a horizontal and vertical offset in points from the paragraph's location where we inserted the table.
table.AbsoluteVerticalDistance = 50;
table.AbsoluteHorizontalDistance = 100;

doc.Save(ArtifactsDir + "Table.ChangeFloatingTableProperties.docx");
```

### See Also {#see-also}

* enum [HorizontalAlignment](../../../aspose.words.drawing/horizontalalignment/)
* class [Table](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
