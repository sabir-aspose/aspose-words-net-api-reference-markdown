---
title: "Pattern"
second_title: "Aspose.Words for .NET"
description: "Discover the Fill Pattern property to easily access and customize PatternType for your designs. Enhance your projects with unique fill options!"
type: docs
url: "/net/aspose.words.drawing/fill/pattern/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/fill/pattern/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:21:01+00:00"
---
## Fill.Pattern property {#fillpattern-property}

Gets a [`PatternType`](../../patterntype/) for the fill.

```csharp
public PatternType Pattern { get; }
```

## Examples {#examples}

Shows how to set pattern for a shape.

```csharp
Document doc = new Document(MyDir + "Shape stroke pattern border.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
Fill fill = shape.Fill;

Console.WriteLine("Pattern value is: {0}", fill.Pattern);

// There are several ways specified fill to a pattern.
// 1 -  Apply pattern to the shape fill:
fill.Patterned(PatternType.DiagonalBrick);

// 2 -  Apply pattern with foreground and background colors to the shape fill:
fill.Patterned(PatternType.DiagonalBrick, Color.Aqua, Color.Bisque);

doc.Save(ArtifactsDir + "Shape.FillPattern.docx");
```

### See Also {#see-also}

* enum [PatternType](../../patterntype/)
* class [Fill](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
