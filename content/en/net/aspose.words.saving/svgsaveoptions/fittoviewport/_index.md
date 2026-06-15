---
title: "FitToViewPort"
second_title: "Aspose.Words for .NET"
description: "Discover how the SvgSaveOptions FitToViewPort property optimizes your SVG output to perfectly fill any browser window or container for stunning visuals."
type: docs
url: "/net/aspose.words.saving/svgsaveoptions/fittoviewport/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/svgsaveoptions/fittoviewport/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:39+00:00"
---
## SvgSaveOptions.FitToViewPort property {#svgsaveoptionsfittoviewport-property}

Specifies if the output SVG should fill the available viewport area (browser window or container). When set to `true` width and height of output SVG are set to 100%.

The default value is `false`.

```csharp
public bool FitToViewPort { get; set; }
```

## Examples {#examples}

Shows how to mimic the properties of images when converting a .docx document to .svg.

```csharp
Document doc = new Document(MyDir + "Document.docx");

// Configure the SvgSaveOptions object to save with no page borders or selectable text.
SvgSaveOptions options = new SvgSaveOptions
{
    FitToViewPort = true,
    ShowPageBorder = false,
    TextOutputMode = SvgTextOutputMode.UsePlacedGlyphs
};

doc.Save(ArtifactsDir + "SvgSaveOptions.SaveLikeImage.svg", options);
```

### See Also {#see-also}

* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
