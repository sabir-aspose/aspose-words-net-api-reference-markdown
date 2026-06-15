---
title: "Color"
second_title: "Aspose.Words for .NET"
description: "Discover the BorderCollection Color property to easily customize and manage border colors for your designs. Enhance your UI with vibrant options!"
type: docs
url: "/net/aspose.words/bordercollection/color/"
source_url: "https://reference.aspose.com/words/net/aspose.words/bordercollection/color/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:51+00:00"
---
## BorderCollection.Color property {#bordercollectioncolor-property}

Gets or sets the border color.

```csharp
public Color Color { get; set; }
```

## Remarks {#remarks}

Returns the color of the first border in the collection.

Sets the color of all borders in the collection excluding diagonal borders.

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
