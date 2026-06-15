---
title: "LineWidth"
second_title: "Aspose.Words for .NET"
description: "Discover the BorderCollection LineWidth property to easily adjust border width in points, enhancing your design's precision and visual appeal."
type: docs
url: "/net/aspose.words/bordercollection/linewidth/"
source_url: "https://reference.aspose.com/words/net/aspose.words/bordercollection/linewidth/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:58+00:00"
---
## BorderCollection.LineWidth property {#bordercollectionlinewidth-property}

Gets or sets the border width in points.

```csharp
public double LineWidth { get; set; }
```

## Remarks {#remarks}

Returns the width of the first border in the collection.

Sets the width of all borders in the collection excluding diagonal borders.

## Examples {#examples}

Shows how to create green wavy page border with a shadow.

```csharp
Document doc = new Document();
PageSetup pageSetup = doc.Sections[0].PageSetup;

pageSetup.Borders.LineStyle = LineStyle.DoubleWave;
pageSetup.Borders.LineWidth = 2;
pageSetup.Borders.Color = Color.Green;
pageSetup.Borders.DistanceFromText = 24;
pageSetup.Borders.Shadow = true;

doc.Save(ArtifactsDir + "PageSetup.PageBorders.docx");
```

### See Also {#see-also}

* class [BorderCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
