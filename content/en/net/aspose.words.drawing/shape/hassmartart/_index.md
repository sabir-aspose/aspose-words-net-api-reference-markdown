---
title: "HasSmartArt"
second_title: "Aspose.Words for .NET"
description: "Discover if your Shape features a SmartArt object with the HasSmartArt property. Unlock creative design possibilities for your projects!"
type: docs
url: "/net/aspose.words.drawing/shape/hassmartart/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shape/hassmartart/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:22:48+00:00"
---
## Shape.HasSmartArt property {#shapehassmartart-property}

Returns `true` if this [`Shape`](../) has a SmartArt object.

```csharp
public bool HasSmartArt { get; }
```

## Examples {#examples}

Shows how to count the number of shapes in a document with SmartArt objects.

```csharp
Document doc = new Document(MyDir + "SmartArt.docx");

int numberOfSmartArtShapes = doc.GetChildNodes(NodeType.Shape, true).Cast<Shape>().Count(shape => shape.HasSmartArt);

Assert.That(numberOfSmartArtShapes, Is.EqualTo(2));
```

### See Also {#see-also}

* class [Shape](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
