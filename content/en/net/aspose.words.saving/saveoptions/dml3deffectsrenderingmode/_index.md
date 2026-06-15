---
title: "Dml3DEffectsRenderingMode"
second_title: "Aspose.Words for .NET"
description: "Discover the SaveOptions Dml3DEffectsRenderingMode property to easily control 3D effect rendering for enhanced visual quality in your applications."
type: docs
url: "/net/aspose.words.saving/saveoptions/dml3deffectsrenderingmode/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/saveoptions/dml3deffectsrenderingmode/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:22+00:00"
---
## SaveOptions.Dml3DEffectsRenderingMode property {#saveoptionsdml3deffectsrenderingmode-property}

Gets or sets a value determining how 3D effects are rendered.

```csharp
public Dml3DEffectsRenderingMode Dml3DEffectsRenderingMode { get; set; }
```

## Remarks {#remarks}

The default value is Basic.

## Examples {#examples}

Shows how 3D effects are rendered.

```csharp
Document doc = new Document(MyDir + "DrawingML shape 3D effects.docx");

RenderCallback warningCallback = new RenderCallback();
doc.WarningCallback = warningCallback;

PdfSaveOptions saveOptions = new PdfSaveOptions();
saveOptions.Dml3DEffectsRenderingMode = Dml3DEffectsRenderingMode.Advanced;

doc.Save(ArtifactsDir + "PdfSaveOptions.Dml3DEffectsRenderingModeTest.pdf", saveOptions);
```

### See Also {#see-also}

* enum [Dml3DEffectsRenderingMode](../../dml3deffectsrenderingmode/)
* class [SaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
