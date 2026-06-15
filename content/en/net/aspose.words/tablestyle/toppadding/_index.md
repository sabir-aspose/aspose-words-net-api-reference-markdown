---
title: "TopPadding"
second_title: "Aspose.Words for .NET"
description: "Discover the TableStyle TopPadding property to easily adjust spacing above table cell contents, enhancing your table's readability and design."
type: docs
url: "/net/aspose.words/tablestyle/toppadding/"
source_url: "https://reference.aspose.com/words/net/aspose.words/tablestyle/toppadding/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:32+00:00"
---
## TableStyle.TopPadding property {#tablestyletoppadding-property}

Gets or sets the amount of space (in points) to add above the contents of table cells.

```csharp
public double TopPadding { get; set; }
```

## Examples {#examples}

Shows how to create custom style settings for the table.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

Table table = builder.StartTable();
builder.InsertCell();
builder.Write("Name");
builder.InsertCell();
builder.Write("مرحبًا");
builder.EndRow();
builder.InsertCell();
builder.InsertCell();
builder.EndTable();

TableStyle tableStyle = (TableStyle)doc.Styles.Add(StyleType.Table, "MyTableStyle1");
tableStyle.AllowBreakAcrossPages = true;
tableStyle.CellSpacing = 5;
tableStyle.BottomPadding = 20;
tableStyle.LeftPadding = 5;
tableStyle.RightPadding = 10;
tableStyle.TopPadding = 20;
tableStyle.Shading.BackgroundPatternColor = Color.AntiqueWhite;
tableStyle.Borders.Color = Color.Blue;
tableStyle.Borders.LineStyle = LineStyle.DotDash;
tableStyle.VerticalAlignment = CellVerticalAlignment.Center;

table.Style = tableStyle;

table.Bidi = true;

// Setting the style properties of a table may affect the properties of the table itself.
Assert.That(table.Bidi, Is.True);
Assert.That(table.CellSpacing, Is.EqualTo(5.0d));
Assert.That(table.StyleName, Is.EqualTo("MyTableStyle1"));

doc.Save(ArtifactsDir + "Table.TableStyleCreation.docx");
```

### See Also {#see-also}

* class [TableStyle](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
