---
title: "DmlEffectsRenderingMode"
second_title: "Aspose.Words for .NET"
description: "Discover how the SaveOptions DmlEffectsRenderingMode property optimizes DrawingML effects rendering for enhanced document quality and performance."
type: docs
url: "/net/aspose.words.saving/saveoptions/dmleffectsrenderingmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/saveoptions/dmleffectsrenderingmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:23+00:00"
---
## SaveOptions.DmlEffectsRenderingMode property {#saveoptionsdmleffectsrenderingmode-property}

Gets or sets a value determining how DrawingML effects are rendered.

```csharp
public virtual DmlEffectsRenderingMode DmlEffectsRenderingMode { get; set; }
```

## Remarks {#remarks}

The default value is Simplified.

This property is used when the document is exported to fixed page formats.

## Examples {#examples}

Shows how to configure the rendering quality of DrawingML effects in a document as we save it to PDF.

```csharp
Document doc = new Document(MyDir + "DrawingML shape effects.docx");

// Create a "PdfSaveOptions" object that we can pass to the document's "Save" method
// to modify how that method converts the document to .PDF.
PdfSaveOptions options = new PdfSaveOptions();

// Set the "DmlEffectsRenderingMode" property to "DmlEffectsRenderingMode.None" to discard all DrawingML effects.
// Set the "DmlEffectsRenderingMode" property to "DmlEffectsRenderingMode.Simplified"
// to render a simplified version of DrawingML effects.
// Set the "DmlEffectsRenderingMode" property to "DmlEffectsRenderingMode.Fine" to
// render DrawingML effects with more accuracy and also with more processing cost.
options.DmlEffectsRenderingMode = effectsRenderingMode;

Assert.That(options.DmlRenderingMode, Is.EqualTo(DmlRenderingMode.DrawingML));

doc.Save(ArtifactsDir + "PdfSaveOptions.DrawingMLEffects.pdf", options);
```

### See Also {#see-also}

* enum [DmlEffectsRenderingMode](../../dmleffectsrenderingmode/)
* class [SaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
