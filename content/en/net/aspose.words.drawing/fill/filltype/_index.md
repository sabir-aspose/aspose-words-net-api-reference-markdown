---
title: "FillType"
second_title: "Aspose.Words for .NET"
description: "Discover how to effectively set the FillType property and enhance your design with customizable fill options for better visual impact."
type: docs
url: "/net/aspose.words.drawing/fill/filltype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fill/filltype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:52+00:00"
---
## Fill.FillType property {#fillfilltype-property}

Gets a fill type.

```csharp
public FillType FillType { get; }
```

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

* enum [FillType](../../filltype/)
* class [Fill](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
