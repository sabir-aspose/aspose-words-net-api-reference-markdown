---
title: "Color"
second_title: "Aspose.Words for .NET"
description: "Discover the Fill Color property to easily customize your design's foreground color with a Color object, enhancing your project's visual appeal."
type: docs
url: "/net/aspose.words.drawing/fill/color/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fill/color/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:52+00:00"
---
## Fill.Color property {#fillcolor-property}

Gets or sets a Color object that represents the foreground color for the fill.

```csharp
public Color Color { get; set; }
```

## Remarks {#remarks}

This property preserves the alpha component of the Color, unlike the [`ForeColor`](../forecolor/) property, which resets it to fully opaque color.

## Examples {#examples}

Shows how to convert any of the fills back to solid fill.

```csharp
Document doc = new Document(MyDir + "Two color gradient.docx");

// Get Fill object for Font of the first Run.
Fill fill = doc.FirstSection.Body.Paragraphs[0].Runs[0].Font.Fill;

// Check Fill properties of the Font.
Console.WriteLine("The type of the fill is: {0}", fill.FillType);
Console.WriteLine("The foreground color of the fill is: {0}", fill.ForeColor);
Console.WriteLine("The fill is transparent at {0}%", fill.Transparency * 100);

// Change type of the fill to Solid with uniform green color.
fill.Solid();
Console.WriteLine("\nThe fill is changed:");
Console.WriteLine("The type of the fill is: {0}", fill.FillType);
Console.WriteLine("The foreground color of the fill is: {0}", fill.ForeColor);
Console.WriteLine("The fill transparency is {0}%", fill.Transparency * 100);

doc.Save(ArtifactsDir + "Drawing.FillSolid.docx");
```

### See Also {#see-also}

* class [Fill](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
