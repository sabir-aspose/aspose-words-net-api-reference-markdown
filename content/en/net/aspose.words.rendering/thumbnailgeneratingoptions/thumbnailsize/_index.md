---
title: "ThumbnailSize"
second_title: "Aspose.Words for .NET"
description: "Discover customizable thumbnail options with our ThumbnailSize property. Generate perfect pixel-sized thumbnails, defaulting to 600x900 for optimal display!"
type: docs
url: "/net/aspose.words.rendering/thumbnailgeneratingoptions/thumbnailsize/"
source_url: "https://reference.aspose.com/words/net/aspose.words.rendering/thumbnailgeneratingoptions/thumbnailsize/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:28+00:00"
---
## ThumbnailGeneratingOptions.ThumbnailSize property {#thumbnailgeneratingoptionsthumbnailsize-property}

Size of generated thumbnail in pixels. Default is 600x900.

```csharp
public Size ThumbnailSize { get; set; }
```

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
