---
title: "ImageWatermarkOptions"
second_title: "Aspose.Words for .NET"
description: "Discover customizable text watermark options with WatermarkerContext to enhance your images and protect your brand's identity effectively."
type: docs
url: "/net/aspose.words.lowcode/watermarkercontext/imagewatermarkoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lowcode/watermarkercontext/imagewatermarkoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:42:54+00:00"
---
## WatermarkerContext.ImageWatermarkOptions property {#watermarkercontextimagewatermarkoptions-property}

Options for the text watermark.

```csharp
public ImageWatermarkOptions ImageWatermarkOptions { get; }
```

## Examples {#examples}

Shows how to insert watermark image to the document using context.

```csharp
string doc = MyDir + "Document.docx";
string watermarkImage = ImageDir + "Logo.jpg";

WatermarkerContext watermarkerContext = new WatermarkerContext();
watermarkerContext.ImageWatermark = File.ReadAllBytes(watermarkImage);

watermarkerContext.ImageWatermarkOptions.Scale = 50;

Watermarker.Create(watermarkerContext)
    .From(doc)
    .To(ArtifactsDir + "LowCode.WatermarkContextImage.docx")
    .Execute();
```

Shows how to insert watermark image to the document from a stream using context.

```csharp
string watermarkImage = ImageDir + "Logo.jpg";

using (FileStream streamIn = new FileStream(MyDir + "Document.docx", FileMode.Open, FileAccess.Read))
{
    WatermarkerContext watermarkerContext = new WatermarkerContext();
    watermarkerContext.ImageWatermark = File.ReadAllBytes(watermarkImage);

    watermarkerContext.ImageWatermarkOptions.Scale = 50;

    using (FileStream streamOut = new FileStream(ArtifactsDir + "LowCode.WatermarkContextImageStream.docx", FileMode.Create, FileAccess.ReadWrite))
        Watermarker.Create(watermarkerContext)
            .From(streamIn)
            .To(streamOut, SaveFormat.Docx)
            .Execute();
}
```

### See Also {#see-also}

* class [ImageWatermarkOptions](../../../aspose.words/imagewatermarkoptions/)
* class [WatermarkerContext](../)
* namespace [Aspose.Words.LowCode](../../../aspose.words.lowcode/)
* assembly [Aspose.Words](../../../)
