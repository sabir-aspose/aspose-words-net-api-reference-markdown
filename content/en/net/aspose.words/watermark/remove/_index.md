---
title: "Remove"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove watermarks with our effective method. Restore your images to their original beauty and enhance your creative projects today!"
type: docs
url: "/net/aspose.words/watermark/remove/"
source_url: "https://reference.aspose.com/words/net/aspose.words/watermark/remove/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:16:33+00:00"
---
## Watermark.Remove method {#watermarkremove-method}

Removes the watermark.

```csharp
public void Remove()
```

## Examples {#examples}

Shows how to create a text watermark.

```csharp
Document doc = new Document();

// Add a plain text watermark.
doc.Watermark.SetText("Aspose Watermark");

// If we wish to edit the text formatting using it as a watermark,
// we can do so by passing a TextWatermarkOptions object when creating the watermark.
TextWatermarkOptions textWatermarkOptions = new TextWatermarkOptions();
textWatermarkOptions.FontFamily = "Arial";
textWatermarkOptions.FontSize = 36;
textWatermarkOptions.Color = Color.Black;
textWatermarkOptions.Layout = WatermarkLayout.Diagonal;
textWatermarkOptions.IsSemitrasparent = false;

doc.Watermark.SetText("Aspose Watermark", textWatermarkOptions);

doc.Save(ArtifactsDir + "Document.TextWatermark.docx");

// We can remove a watermark from a document like this.
if (doc.Watermark.Type == WatermarkType.Text)
    doc.Watermark.Remove();
```

### See Also {#see-also}

* class [Watermark](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
