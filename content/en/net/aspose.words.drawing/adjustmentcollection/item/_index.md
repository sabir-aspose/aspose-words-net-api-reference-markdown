---
title: "Item"
second_title: "Aspose.Words for .NET"
description: "Discover the AdjustmentCollection Item property, effortlessly retrieve adjustments by index for seamless data management and enhanced performance."
type: docs
url: "/net/aspose.words.drawing/adjustmentcollection/item/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/adjustmentcollection/item/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:44+00:00"
---
## AdjustmentCollection indexer {#adjustmentcollection-indexer}

Returns an adjustment at the specified index.

```csharp
public Adjustment this[int index] { get; }
```

| Parameter | Description |
| --- | --- |
| index | An index into the collection. |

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

* class [Adjustment](../../adjustment/)
* class [AdjustmentCollection](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
