---
title: "ThumbnailGeneratingOptions"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Rendering.ThumbnailGeneratingOptions class to enhance your document thumbnail generation with customizable features and improved quality."
type: docs
url: "/net/aspose.words.rendering/thumbnailgeneratingoptions/"
source_url: "https://reference.aspose.com/words/net/aspose.words.rendering/thumbnailgeneratingoptions/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:26+00:00"
---
## ThumbnailGeneratingOptions class {#thumbnailgeneratingoptions-class}

Can be used to specify additional options when generating thumbnail for a document.

```csharp
public class ThumbnailGeneratingOptions
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [ThumbnailGeneratingOptions](thumbnailgeneratingoptions/)() | The default constructor. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [GenerateFromFirstPage](../../aspose.words.rendering/thumbnailgeneratingoptions/generatefromfirstpage/) { get; set; } | Specifies whether to generate thumbnail from first page of the document or first image. |
| [ThumbnailSize](../../aspose.words.rendering/thumbnailgeneratingoptions/thumbnailsize/) { get; set; } | Size of generated thumbnail in pixels. Default is 600x900. |

## Remarks {#remarks}

User can call method [`UpdateThumbnail`](../../aspose.words/document/updatethumbnail/) to generate [`Thumbnail`](../../aspose.words.properties/builtindocumentproperties/thumbnail/) for a document.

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

* namespace [Aspose.Words.Rendering](../../aspose.words.rendering/)
* assembly [Aspose.Words](../../)
