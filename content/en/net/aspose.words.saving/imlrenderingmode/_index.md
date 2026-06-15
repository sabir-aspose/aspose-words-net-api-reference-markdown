---
title: "ImlRenderingMode"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words ImlRenderingMode enum for optimal InkML rendering. Enhance your document output with precise ink object visualization!"
type: docs
url: "/net/aspose.words.saving/imlrenderingmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/imlrenderingmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:52:04+00:00"
---
## ImlRenderingMode enumeration {#imlrenderingmode-enumeration}

Specifies how ink (InkML) objects are rendered to fixed page formats.

```csharp
public enum ImlRenderingMode
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Fallback | `0` | If fall-back shape is available for ink (InkML) object, Aspose.Words renders fall-back shape instead of the InkML. |
| InkML | `1` | Aspose.Words ignores fall-back shape of ink (InkML) object and renders InkML itself. This is the default mode. |

## Examples {#examples}

Shows how to render Ink object.

```csharp
Document doc = new Document(MyDir + "Ink object.docx");

// Set 'ImlRenderingMode.InkML' ignores fall-back shape of ink (InkML) object and renders InkML itself.
// If the rendering result is unsatisfactory,
// please use 'ImlRenderingMode.Fallback' to get a result similar to previous versions.
ImageSaveOptions saveOptions = new ImageSaveOptions(SaveFormat.Jpeg)
{
    ImlRenderingMode = ImlRenderingMode.InkML
};

doc.Save(ArtifactsDir + "ImageSaveOptions.RenderInkObject.jpeg", saveOptions);
```

### See Also {#see-also}

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
