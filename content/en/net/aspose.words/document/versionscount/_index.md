---
title: "VersionsCount"
second_title: "Aspose.Words for .NET"
description: "Discover the Document VersionsCount property to easily track the number of stored document versions in your DOC files for better management and organization."
type: docs
url: "/net/aspose.words/document/versionscount/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/versionscount/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:16+00:00"
---
## Document.VersionsCount property {#documentversionscount-property}

Gets the number of document versions that was stored in the DOC document.

```csharp
public int VersionsCount { get; }
```

## Remarks {#remarks}

Versions in Microsoft Word are accessed via the File/Versions menu. Microsoft Word supports versions only for DOC files.

This property allows to detect if there were document versions stored in this document before it was opened in Aspose.Words. Aspose.Words provides no other support for document versions. If you save this document using Aspose.Words, the document will be saved without versions.

## Examples {#examples}

Shows how to work with the versions count feature of older Microsoft Word documents.

```csharp
Document doc = new Document(MyDir + "Versions.doc");

// We can read this property of a document, but we cannot preserve it while saving.
Assert.That(doc.VersionsCount, Is.EqualTo(4));

doc.Save(ArtifactsDir + "Document.VersionsCount.doc");
doc = new Document(ArtifactsDir + "Document.VersionsCount.doc");

Assert.That(doc.VersionsCount, Is.EqualTo(0));
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
