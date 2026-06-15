---
title: "FillType"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Drawing.FillType enum to enhance your fillable objects with versatile fill types for improved document design."
type: docs
url: "/net/aspose.words.drawing/filltype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/filltype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:10+00:00"
---
## FillType enumeration {#filltype-enumeration}

Specifies fill type for a fillable object.

```csharp
public enum FillType
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Solid | `1` | Solid fill. |
| Patterned | `2` | Patterned fill. |
| Gradient | `3` | Gradient fill. |
| Textured | `4` | Textured fill. |
| Background | `5` | Fill is the same as the background. |
| Picture | `6` | Picture fill. |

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

* namespace [Aspose.Words.Drawing](../../aspose.words.drawing/)
* assembly [Aspose.Words](../../)
