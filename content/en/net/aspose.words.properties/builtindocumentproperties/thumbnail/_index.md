---
title: "Thumbnail"
second_title: "Aspose.Words for .NET"
description: "Manage your document's visual appeal with BuiltInDocumentProperties. Easily get or set thumbnail images for enhanced presentation and organization."
type: docs
url: "/net/aspose.words.properties/builtindocumentproperties/thumbnail/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/builtindocumentproperties/thumbnail/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:31+00:00"
---
## BuiltInDocumentProperties.Thumbnail property {#builtindocumentpropertiesthumbnail-property}

Gets or sets the thumbnail of the document.

```csharp
public byte[] Thumbnail { get; set; }
```

### Exceptions {#exceptions}

| exception | condition |
| --- | --- |
| InvalidOperationException | Thrown if the image is invalid or its format is unsupported for specific format of document. |

## Remarks {#remarks}

For now this property is used only when a document is being exported to ePub, it’s not read from and written to other document formats.

Image of arbitrary format can be set to this property, but the format is checked during export.

Only gif, jpeg and png images can be used for ePub publication.

## Examples {#examples}

Shows how to add a thumbnail to a document that we save as an Epub.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

// If we save a document, whose "Thumbnail" property contains image data that we added, as an Epub,
// a reader that opens that document may display the image before the first page.
BuiltInDocumentProperties properties = doc.BuiltInDocumentProperties;

byte[] thumbnailBytes = File.ReadAllBytes(ImageDir + "Logo.jpg");
properties.Thumbnail = thumbnailBytes;

doc.Save(ArtifactsDir + "DocumentProperties.Thumbnail.epub");

// We can extract a document's thumbnail image and save it to the local file system.
DocumentProperty thumbnail = doc.BuiltInDocumentProperties["Thumbnail"];
File.WriteAllBytes(ArtifactsDir + "DocumentProperties.Thumbnail.gif", thumbnail.ToByteArray());
```

### See Also {#see-also}

* class [BuiltInDocumentProperties](../)
* namespace [Aspose.Words.Properties](../../../aspose.words.properties/)
* assembly [Aspose.Words](../../../)
