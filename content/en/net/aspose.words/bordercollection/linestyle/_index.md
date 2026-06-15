---
title: "LineStyle"
second_title: "Aspose.Words for .NET"
description: "Discover the BorderCollection LineStyle property to customize your design with flexible border styles. Enhance your project\u2019s visual appeal effortlessly!"
type: docs
url: "/net/aspose.words/bordercollection/linestyle/"
source_url: "https://reference.aspose.com/words/net/aspose.words/bordercollection/linestyle/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:01:58+00:00"
---
## BorderCollection.LineStyle property {#bordercollectionlinestyle-property}

Gets or sets the border style.

```csharp
public LineStyle LineStyle { get; set; }
```

## Remarks {#remarks}

Returns the style of the first border in the collection.

Sets the style of all borders in the collection excluding diagonal borders.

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

* enum [LineStyle](../../linestyle/)
* class [BorderCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
