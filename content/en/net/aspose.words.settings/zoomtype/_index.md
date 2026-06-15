---
title: "ZoomType"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Settings.ZoomType enum to customize document display sizes in Microsoft Word for optimal viewing and productivity."
type: docs
url: "/net/aspose.words.settings/zoomtype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.settings/zoomtype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:57:42+00:00"
---
## ZoomType enumeration {#zoomtype-enumeration}

Possible values for how large or small the document appears on the screen in Microsoft Word.

```csharp
public enum ZoomType
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Custom | `0` | Zoom percentage is set explicitly. It is not recalculated automatically when control size changes. |
| None | `0` | Indicates to use the explicit zoom percentage. Same as Custom. |
| FullPage | `1` | Zoom percentage is automatically recalculated to fit one full page. |
| PageWidth | `2` | Zoom percentage is automatically recalculated to fit page width. |
| TextFit | `3` | Zoom percentage is automatically recalculated to fit text. |

## Examples {#examples}

Shows how to set a custom zoom factor, which older versions of Microsoft Word will apply to a document upon loading.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

doc.ViewOptions.ViewType = ViewType.PageLayout;
doc.ViewOptions.ZoomPercent = 50;

Assert.That(doc.ViewOptions.ZoomType, Is.EqualTo(ZoomType.Custom));
Assert.That(doc.ViewOptions.ZoomType, Is.EqualTo(ZoomType.None));

doc.Save(ArtifactsDir + "ViewOptions.SetZoomPercentage.doc");
```

### See Also {#see-also}

* class [ViewOptions](../viewoptions/)
* property [ZoomType](../viewoptions/zoomtype/)
* namespace [Aspose.Words.Settings](../../aspose.words.settings/)
* assembly [Aspose.Words](../../)
