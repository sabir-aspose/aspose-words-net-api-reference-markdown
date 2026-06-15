---
title: "ToByteArray"
second_title: "Aspose.Words for .NET"
description: "Convert DocumentProperty to a byte array effortlessly with the ToByteArray method. Streamline data handling and enhance your coding efficiency!"
type: docs
url: "/net/aspose.words.properties/documentproperty/tobytearray/"
source_url: "https://reference.aspose.com/words/net/aspose.words.properties/documentproperty/tobytearray/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:42+00:00"
---
## DocumentProperty.ToByteArray method {#documentpropertytobytearray-method}

Returns the property value as byte array.

```csharp
public byte[] ToByteArray()
```

## Remarks {#remarks}

Throws an exception if the property type is not ByteArray.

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

* class [DocumentProperty](../)
* namespace [Aspose.Words.Properties](../../../aspose.words.properties/)
* assembly [Aspose.Words](../../../)
