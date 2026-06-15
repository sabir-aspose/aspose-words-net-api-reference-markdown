---
title: "Title"
second_title: "Aspose.Words for .NET"
description: "Discover the IStructuredDocumentTag Title property\u2014define a user-friendly name for your SDT and enhance document clarity. Learn more now!"
type: docs
url: "/net/aspose.words.markup/istructureddocumenttag/title/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/istructureddocumenttag/title/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:59+00:00"
---
## IStructuredDocumentTag.Title property {#istructureddocumenttagtitle-property}

Specifies the friendly name associated with this **SDT**. Can not be null.

```csharp
public string Title { get; set; }
```

## Examples {#examples}

Shows how to get structured document tag.

```csharp
Document doc = new Document(MyDir + "Structured document tags by id.docx");

// Get the structured document tag by Id.
IStructuredDocumentTag sdt = doc.Range.StructuredDocumentTags.GetById(1160505028);
Console.WriteLine(sdt.IsMultiSection);
Console.WriteLine(sdt.Title);

// Get the structured document tag or ranged tag by Title.
sdt = doc.Range.StructuredDocumentTags.GetByTitle("Alias4");
Console.WriteLine(sdt.Id);
```

### See Also {#see-also}

* interface [IStructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
