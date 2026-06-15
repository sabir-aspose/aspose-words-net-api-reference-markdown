---
title: "Adjustments"
second_title: "Aspose.Words for .NET"
description: "Discover Shape Adjustments. Access raw values for precise shape modifications. Easily enhance designs with tailored adjustments for optimal results."
type: docs
url: "/net/aspose.words.drawing/shape/adjustments/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shape/adjustments/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:41+00:00"
---
## Shape.Adjustments property {#shapeadjustments-property}

Provides access to the adjustment raw values of a shape. For a shape that does not contain any adjustment raw values, it returns an empty collection.

```csharp
public AdjustmentCollection Adjustments { get; }
```

## Examples {#examples}

Shows how to work with adjustment raw values.

```csharp
Document doc = new Document(MyDir + "Rounded rectangle shape.docx");
Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);

AdjustmentCollection adjustments = shape.Adjustments;
Assert.That(adjustments.Count, Is.EqualTo(1));

Adjustment adjustment = adjustments[0];
Assert.That(adjustment.Name, Is.EqualTo("adj"));
Assert.That(adjustment.Value, Is.EqualTo(16667));

adjustment.Value = 30000;

doc.Save(ArtifactsDir + "Shape.Adjustments.docx");
```

### See Also {#see-also}

* class [AdjustmentCollection](../../adjustmentcollection/)
* class [Shape](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
