---
title: "AspectRatioLocked"
second_title: "Aspose.Words for .NET"
description: "Discover the ShapeBase AspectRatioLocked property to effortlessly maintain your shapes' aspect ratio for perfect designs. Enhance your projects today!"
type: docs
url: "/net/aspose.words.drawing/shapebase/aspectratiolocked/"
source_url: "https://reference.aspose.com/words/net/aspose.words.drawing/shapebase/aspectratiolocked/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:23:05+00:00"
---
## ShapeBase.AspectRatioLocked property {#shapebaseaspectratiolocked-property}

Specifies whether the shape’s aspect ratio is locked.

```csharp
public bool AspectRatioLocked { get; set; }
```

## Remarks {#remarks}

The default value depends on the [`ShapeType`](../../shapetype/), for the Image it is `true` but for the other shape types it is `false`.

Has effect for top level shapes only.

## Examples {#examples}

Shows how to lock/unlock a shape’s aspect ratio.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Insert a shape. If we open this document in Microsoft Word, we can left click the shape to reveal
// eight sizing handles around its perimeter, which we can click and drag to change its size.
Shape shape = builder.InsertImage(ImageDir + "Logo.jpg");

// Set the "AspectRatioLocked" property to "true" to preserve the shape's aspect ratio
// when using any of the four diagonal sizing handles, which change both the image's height and width.
// Using any orthogonal sizing handles that either change the height or width will still change the aspect ratio.
// Set the "AspectRatioLocked" property to "false" to allow us to
// freely change the image's aspect ratio with all sizing handles.
shape.AspectRatioLocked = lockAspectRatio;

doc.Save(ArtifactsDir + "Shape.AspectRatio.docx");
```

### See Also {#see-also}

* class [ShapeBase](../)
* namespace [Aspose.Words.Drawing](../../../aspose.words.drawing/)
* assembly [Aspose.Words](../../../)
