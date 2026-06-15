---
title: "SaveFormat"
second_title: "Aspose.Words for .NET"
description: "Discover the PclSaveOptions SaveFormat property to easily save documents in PCL format, ensuring compatibility and high-quality output for your projects."
type: docs
url: "/net/aspose.words.saving/pclsaveoptions/saveformat/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/pclsaveoptions/saveformat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:53:14+00:00"
---
## PclSaveOptions.SaveFormat property {#pclsaveoptionssaveformat-property}

Specifies the format in which the document will be saved if this save options object is used. Can only be Pcl.

```csharp
public override SaveFormat SaveFormat { get; set; }
```

## Examples {#examples}

Shows how to rasterize complex elements while saving a document to PCL.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

PclSaveOptions saveOptions = new PclSaveOptions
{
    SaveFormat = SaveFormat.Pcl,
    RasterizeTransformedElements = true
};

doc.Save(ArtifactsDir + "PclSaveOptions.RasterizeElements.pcl", saveOptions);
```

### See Also {#see-also}

* enum [SaveFormat](../../../aspose.words/saveformat/)
* class [PclSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
