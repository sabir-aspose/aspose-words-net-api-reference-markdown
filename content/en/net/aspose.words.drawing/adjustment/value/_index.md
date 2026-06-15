---
title: "Value"
second_title: "Aspose.Words for .NET"
description: "Discover the Adjustment Value property, easily get or set raw adjustment values to enhance your data management and streamline your processes."
type: docs
url: "/net/aspose.words.drawing/adjustment/value/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/adjustment/value/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:20:42+00:00"
---
## Adjustment.Value property {#adjustmentvalue-property}

Gets or sets the raw value of the adjustment.

```csharp
public int Value { get; set; }
```

## Remarks {#remarks}

An adjust value is simply a guide that has a value based formula specified. That is, no calculation takes place for an adjust value guide. Instead, this guide specifies a parameter value that is used for calculations within the shape guides.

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
