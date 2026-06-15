---
title: "GenerateFromFirstPage"
second_title: "Aspose.Words for .NET"
description: "Discover how the GenerateFromFirstPage option creates thumbnails from the document's first page or image, enhancing your visual content effortlessly."
type: docs
url: "/net/aspose.words.rendering/thumbnailgeneratingoptions/generatefromfirstpage/"
source_url: "https://reference.aspose.com/words/net/aspose.words.rendering/thumbnailgeneratingoptions/generatefromfirstpage/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:27+00:00"
---
## ThumbnailGeneratingOptions.GenerateFromFirstPage property {#thumbnailgeneratingoptionsgeneratefromfirstpage-property}

Specifies whether to generate thumbnail from first page of the document or first image.

```csharp
public bool GenerateFromFirstPage { get; set; }
```

## Remarks {#remarks}

Default is `true`, which means thumbnail will be generated from first page of the document. If value is `false` and there is no image in the document, thumbnail will be generated from first page of the document.

## Examples {#examples}

Shows how to update a document’s thumbnail.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Hello world!");
builder.InsertImage(ImageDir + "Logo.jpg");

// There are two ways of setting a thumbnail image when saving a document to .epub.
// 1 -  Use the document's first page:
doc.UpdateThumbnail();
doc.Save(ArtifactsDir + "Document.UpdateThumbnail.FirstPage.epub");

// 2 -  Use the first image found in the document:
ThumbnailGeneratingOptions options = new ThumbnailGeneratingOptions();
options.ThumbnailSize = new Size(400, 400);
options.GenerateFromFirstPage = false;

doc.UpdateThumbnail(options);
doc.Save(ArtifactsDir + "Document.UpdateThumbnail.FirstImage.epub");
```

### See Also {#see-also}

* class [ThumbnailGeneratingOptions](../)
* namespace [Aspose.Words.Rendering](../../../aspose.words.rendering/)
* assembly [Aspose.Words](../../../)
