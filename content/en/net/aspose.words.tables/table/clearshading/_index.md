---
title: "ClearShading"
second_title: "Aspose.Words for .NET"
description: "Discover the Table ClearShading method to effortlessly eliminate table shading, enhancing clarity and presentation for your projects."
type: docs
url: "/net/aspose.words.tables/table/clearshading/"
source_url: "https://reference.aspose.com/words/net/aspose.words.tables/table/clearshading/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:59:20+00:00"
---
## Table.ClearShading method {#tableclearshading-method}

Removes all shading on the table.

```csharp
public void ClearShading()
```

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

* class [Table](../)
* namespace [Aspose.Words.Tables](../../../aspose.words.tables/)
* assembly [Aspose.Words](../../../)
