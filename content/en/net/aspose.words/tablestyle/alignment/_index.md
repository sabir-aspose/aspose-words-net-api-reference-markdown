---
title: "Alignment"
second_title: "Aspose.Words for .NET"
description: "Discover the TableStyle Alignment property to effortlessly customize your table's layout and enhance visual appeal for a professional look."
type: docs
url: "/net/aspose.words/tablestyle/alignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words/tablestyle/alignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:22+00:00"
---
## TableStyle.Alignment property {#tablestylealignment-property}

Specifies the alignment for the table style.

```csharp
public TableAlignment Alignment { get; set; }
```

## Remarks {#remarks}

The default value is Left.

## Examples {#examples}

Shows how to set the position of a table.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Below are two ways of aligning a table horizontally.
// 1 -  Use the "Alignment" property to align it to a location on the page, such as the center:
TableStyle tableStyle = (TableStyle)doc.Styles.Add(StyleType.Table, "MyTableStyle1");
tableStyle.Alignment = TableAlignment.Center;
tableStyle.Borders.Color = Color.Blue;
tableStyle.Borders.LineStyle = LineStyle.Single;

// Insert a table and apply the style we created to it.
Table table = builder.StartTable();
builder.InsertCell();
builder.Write("Aligned to the center of the page");
builder.EndTable();
table.PreferredWidth = PreferredWidth.FromPoints(300);

table.Style = tableStyle;

// 2 -  Use the "LeftIndent" to specify an indent from the left margin of the page:
tableStyle = (TableStyle)doc.Styles.Add(StyleType.Table, "MyTableStyle2");
tableStyle.LeftIndent = 55;
tableStyle.Borders.Color = Color.Green;
tableStyle.Borders.LineStyle = LineStyle.Single;

table = builder.StartTable();
builder.InsertCell();
builder.Write("Aligned according to left indent");
builder.EndTable();
table.PreferredWidth = PreferredWidth.FromPoints(300);

table.Style = tableStyle;

doc.Save(ArtifactsDir + "Table.SetTableAlignment.docx");
```

### See Also {#see-also}

* enum [TableAlignment](../../../aspose.words.tables/tablealignment/)
* class [TableStyle](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
