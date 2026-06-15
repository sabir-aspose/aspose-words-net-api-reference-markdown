---
title: "SoftEdgeFormat"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Drawing.SoftEdgeFormat class to enhance your documents with stunning soft edge effects for a professional look."
type: docs
url: "/net/aspose.words.drawing/softedgeformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/softedgeformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:24:30+00:00"
---
## SoftEdgeFormat class {#softedgeformat-class}

Represents the soft edge formatting for an object.

```csharp
public class SoftEdgeFormat
```

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Radius](../../aspose.words.drawing/softedgeformat/radius/) { get; set; } | Gets or sets a double value that represents the length of the radius for a soft edge effect in points (pt). The default value is 0.0. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [Remove](../../aspose.words.drawing/softedgeformat/remove/)() | Removes `SoftEdgeFormat` from the parent object. |

## Remarks {#remarks}

Use the [`SoftEdge`](../shapebase/softedge/) property to access soft edge properties of an object. You do not create instances of the `SoftEdgeFormat` class directly.

## Examples {#examples}

Shows how to work with soft edge formatting.

```csharp
DocumentBuilder builder = new DocumentBuilder();
Shape shape = builder.InsertShape(ShapeType.Rectangle, 200, 200);

// Apply soft edge to the shape.
shape.SoftEdge.Radius = 30;

builder.Document.Save(ArtifactsDir + "Shape.SoftEdge.docx");

// Load document with rectangle shape with soft edge.
Document doc = new Document(ArtifactsDir + "Shape.SoftEdge.docx");
shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
SoftEdgeFormat softEdgeFormat = shape.SoftEdge;

// Check soft edge radius.
Assert.That(softEdgeFormat.Radius, Is.EqualTo(30));

// Remove soft edge from the shape.
softEdgeFormat.Remove();

// Check radius of the removed soft edge.
Assert.That(softEdgeFormat.Radius, Is.EqualTo(0));
```

### See Also {#see-also}

* namespace [Aspose.Words.Drawing](../../aspose.words.drawing/)
* assembly [Aspose.Words](../../)
