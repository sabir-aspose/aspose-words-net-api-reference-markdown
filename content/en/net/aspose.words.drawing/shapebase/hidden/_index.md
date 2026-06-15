---
title: "Hidden"
second_title: "Aspose.Words for .NET"
description: "Control shape visibility with ShapeBase's hidden property. Easily toggle between visible and hidden for enhanced design flexibility."
type: docs
url: "/net/aspose.words.drawing/shapebase/hidden/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/hidden/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:21+00:00"
---
## ShapeBase.Hidden property {#shapebasehidden-property}

Gets or sets a boolean value indicating whether the shape is visible.

```csharp
public bool Hidden { get; set; }
```

## Remarks {#remarks}

The default value is `false`.

## Examples {#examples}

Shows how to hide the shape.

```csharp
Document doc = new Document(MyDir + "Shadow color.docx");

Shape shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);
if (!shape.Hidden)
    shape.Hidden = true;

doc.Save(ArtifactsDir + "Shape.Hidden.docx");
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
