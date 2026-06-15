---
title: "ConvertMetafilesToPng"
second_title: "Aspose.Words for .NET"
description: "Effortlessly convert WMF and EMF metafiles to PNG format with LoadOptions. Simplify your image management and enhance compatibility today!"
type: docs
url: "/net/aspose.words.loading/loadoptions/convertmetafilestopng/"
source_url: "https://reference.aspose.com/words/net/aspose.words.loading/loadoptions/convertmetafilestopng/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:58+00:00"
---
## LoadOptions.ConvertMetafilesToPng property {#loadoptionsconvertmetafilestopng-property}

Gets or sets whether to convert metafile(Wmf or Emf) images to Png image format.

```csharp
public bool ConvertMetafilesToPng { get; set; }
```

## Remarks {#remarks}

Metafiles (Wmf or Emf) is an uncompressed image format and sometimes requires to much RAM to hold and process document. This option allows to convert all metafile images to Png on document loading. Please note - conversion vector graphics to raster decreases quality of the images.

## Examples {#examples}

Shows how to convert WMF/EMF to PNG during loading document.

```csharp
Document doc = new Document();

Shape shape = new Shape(doc, ShapeType.Image);
shape.ImageData.SetImage(ImageDir + "Windows MetaFile.wmf");
shape.Width = 100;
shape.Height = 100;

doc.FirstSection.Body.FirstParagraph.AppendChild(shape);

doc.Save(ArtifactsDir + "Image.CreateImageDirectly.docx");

shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);

TestUtil.VerifyImageInShape(1600, 1600, ImageType.Wmf, shape);

LoadOptions loadOptions = new LoadOptions();
loadOptions.ConvertMetafilesToPng = true;

doc = new Document(ArtifactsDir + "Image.CreateImageDirectly.docx", loadOptions);
shape = (Shape)doc.GetChild(NodeType.Shape, 0, true);

TestUtil.VerifyImageInShape(1666, 1666, ImageType.Png, shape);
```

### See Also {#see-also}

* class [LoadOptions](../)
* namespace [Aspose.Words.Loading](../../../aspose.words.loading/)
* assembly [Aspose.Words](../../../)
