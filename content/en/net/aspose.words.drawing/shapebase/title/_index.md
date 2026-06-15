---
title: "Title"
second_title: "Aspose.Words for .NET"
description: "Manage your ShapeBase title property effortlessly. Set or retrieve the title caption for any shape object to enhance your design's clarity and appeal."
type: docs
url: "/net/aspose.words.drawing/shapebase/title/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/title/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:58+00:00"
---
## ShapeBase.Title property {#shapebasetitle-property}

Gets or sets the title (caption) of the current shape object.

```csharp
public string Title { get; set; }
```

## Remarks {#remarks}

Default is empty string.

Cannot be `null`, but can be an empty string.

## Examples {#examples}

Shows how to set the title of a shape.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Create a shape, give it a title, and then add it to the document.
Shape shape = new Shape(doc, ShapeType.Cube);
shape.Width = 200;
shape.Height = 200;
shape.Title = "My cube";

builder.InsertNode(shape);

// When we save a document with a shape that has a title,
// Aspose.Words will store that title in the shape's Alt Text.
doc.Save(ArtifactsDir + "Shape.Title.docx");

doc = new Document(ArtifactsDir + "Shape.Title.docx");
shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);

Assert.That(shape.Title, Is.EqualTo(string.Empty));
Assert.That(shape.AlternativeText, Is.EqualTo("Title: My cube"));
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
