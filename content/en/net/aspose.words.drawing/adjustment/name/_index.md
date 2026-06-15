---
title: "Name"
second_title: "Aspose.Words for .NET"
description: "Discover the Adjustment Name property to easily access and manage your adjustments for improved efficiency and streamlined workflows."
type: docs
url: "/net/aspose.words.drawing/adjustment/name/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/adjustment/name/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:41+00:00"
---
## Adjustment.Name property {#adjustmentname-property}

Gets the name of the adjustment.

```csharp
public string Name { get; }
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

* class [Adjustment](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
