---
title: "ContentType"
second_title: "Aspose.Words for .NET"
description: "Discover the SaveOutputParameters ContentType property, which provides the Internet Media Type for your saved documents, ensuring accurate file identification."
type: docs
url: "/net/aspose.words.saving/saveoutputparameters/contenttype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.saving/saveoutputparameters/contenttype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:54:37+00:00"
---
## SaveOutputParameters.ContentType property {#saveoutputparameterscontenttype-property}

Returns the Content-Type string (Internet Media Type) that identifies the type of the saved document.

```csharp
public string ContentType { get; }
```

## Examples {#examples}

Shows how to access output parameters of a document’s save operation.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Hello world!");

// After we save a document, we can access the Internet Media Type (MIME type) of the newly created output document.
SaveOutputParameters parameters = doc.Save(ArtifactsDir + "Document.SaveOutputParameters.doc");

Assert.That(parameters.ContentType, Is.EqualTo("application/msword"));

// This property changes depending on the save format.
parameters = doc.Save(ArtifactsDir + "Document.SaveOutputParameters.pdf");

Assert.That(parameters.ContentType, Is.EqualTo("application/pdf"));
```

### See Also {#see-also}

* class [SaveOutputParameters](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
