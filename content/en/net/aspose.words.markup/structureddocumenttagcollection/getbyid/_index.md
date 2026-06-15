---
title: "GetById"
second_title: "Aspose.Words for .NET"
description: "Retrieve structured document tags effortlessly with the GetById method. Access your data quickly and enhance document management efficiency."
type: docs
url: "/net/aspose.words.markup/structureddocumenttagcollection/getbyid/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttagcollection/getbyid/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:52+00:00"
---
## StructuredDocumentTagCollection.GetById method {#structureddocumenttagcollectiongetbyid-method}

Returns the structured document tag by identifier.

```csharp
public IStructuredDocumentTag GetById(int id)
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | Int32 | The structured document tag identifier. |

## Remarks {#remarks}

Returns null if the structured document tag with the specified identifier cannot be found.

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

* interface [IStructuredDocumentTag](../../istructureddocumenttag/)
* class [StructuredDocumentTagCollection](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
