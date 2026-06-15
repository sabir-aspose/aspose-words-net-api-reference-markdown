---
title: "Alignment"
second_title: "Aspose.Words for .NET"
description: "Discover the Table Alignment property to effortlessly control inline table positioning in your documents for a polished, professional look."
type: docs
url: "/net/aspose.words.tables/table/alignment/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/table/alignment/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:59:14+00:00"
---
## Table.Alignment property {#tablealignment-property}

Specifies how an inline table is aligned in the document.

```csharp
public TableAlignment Alignment { get; set; }
```

## Remarks {#remarks}

The default value is Left.

## Examples {#examples}

Shows how to apply an outline border to a table.

```csharp
Document doc = new Document(MyDir + "Tables.docx");
Table table = doc.FirstSection.Body.Tables[0];

// Align the table to the center of the page.
table.Alignment = TableAlignment.Center;

// Clear any existing borders and shading from the table.
table.ClearBorders();
table.ClearShading();

// Add green borders to the outline of the table.
table.SetBorder(BorderType.Left, LineStyle.Single, 1.5, Color.Green, true);
table.SetBorder(BorderType.Right, LineStyle.Single, 1.5, Color.Green, true);
table.SetBorder(BorderType.Top, LineStyle.Single, 1.5, Color.Green, true);
table.SetBorder(BorderType.Bottom, LineStyle.Single, 1.5, Color.Green, true);

// Fill the cells with a light green solid color.
table.SetShading(TextureIndex.TextureSolid, Color.LightGreen, Color.Empty);

doc.Save(ArtifactsDir + "Table.SetOutlineBorders.docx");
```

### See Also {#see-also}

* enum [TableAlignment](../../tablealignment/)
* class [Table](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
