---
title: "Shadow"
second_title: "Aspose.Words for .NET"
description: "Discover the BorderCollection Shadow property to enhance your designs. Easily control border shadows for a modern, stylish look in your projects!"
type: docs
url: "/net/aspose.words/bordercollection/shadow/"
source_url: "https://reference.aspose.com/words/net/aspose.words/bordercollection/shadow/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:00+00:00"
---
## BorderCollection.Shadow property {#bordercollectionshadow-property}

Gets or sets a value indicating whether the border has a shadow.

```csharp
public bool Shadow { get; set; }
```

## Remarks {#remarks}

Gets the value from the first border in the collection.

Sets the value for all borders in the collection excluding diagonal borders.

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
