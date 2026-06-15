---
title: "GetMathRenderer"
second_title: "Aspose.Words for .NET"
description: "Discover OfficeMath's GetMathRenderer method to effortlessly convert equations into images, enhancing your documents with clear, professional visuals."
type: docs
url: "/net/aspose.words.math/officemath/getmathrenderer/"
source_url: "https://reference.aspose.com/words/net/aspose.words.math/officemath/getmathrenderer/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:46:32+00:00"
---
## OfficeMath.GetMathRenderer method {#officemathgetmathrenderer-method}

Creates and returns an object that can be used to render this equation into an image.

```csharp
public OfficeMathRenderer GetMathRenderer()
```

### Return Value {#return-value}

The renderer object for this equation.

## Remarks {#remarks}

This method just invokes the [`OfficeMathRenderer`](../../../aspose.words.rendering/officemathrenderer/) constructor and passes this object as a parameter.

## Examples {#examples}

Shows how to render an Office Math object into an image file in the local file system.

```csharp
Document doc = new Document(MyDir + "Office math.docx");

OfficeMath math = (OfficeMath)doc.GetChild(NodeType.OfficeMath, 0, true);

// Create an "ImageSaveOptions" object to pass to the node renderer's "Save" method to modify
// how it renders the OfficeMath node into an image.
ImageSaveOptions saveOptions = new ImageSaveOptions(SaveFormat.Png);

// Set the "Scale" property to 5 to render the object to five times its original size.
saveOptions.Scale = 5;

math.GetMathRenderer().Save(ArtifactsDir + "Shape.RenderOfficeMath.png", saveOptions);
```

### See Also {#see-also}

* class [OfficeMathRenderer](../../../aspose.words.rendering/officemathrenderer/)
* class [OfficeMath](../)
* namespace [Aspose.Words.Math](../../../aspose.words.math/)
* assembly [Aspose.Words](../../../)
