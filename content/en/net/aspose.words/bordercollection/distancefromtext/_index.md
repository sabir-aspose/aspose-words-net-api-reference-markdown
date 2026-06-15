---
title: "DistanceFromText"
second_title: "Aspose.Words for .NET"
description: "Discover the BorderCollection DistanceFromText property to easily customize border spacing from text in your designs. Optimize your layout effortlessly!"
type: docs
url: "/net/aspose.words/bordercollection/distancefromtext/"
source_url: "https://reference.aspose.com/words/net/aspose.words/bordercollection/distancefromtext/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:52+00:00"
---
## BorderCollection.DistanceFromText property {#bordercollectiondistancefromtext-property}

Gets or sets distance of the border from text in points.

```csharp
public double DistanceFromText { get; set; }
```

## Remarks {#remarks}

Gets the distance from text for the first border.

Sets the distance from text for all borders in the collection excluding diagonal borders.

Has no effect and will be automatically reset to zero for borders of table cells.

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
