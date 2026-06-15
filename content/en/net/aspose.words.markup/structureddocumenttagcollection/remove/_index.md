---
title: "Remove"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove specific structured document tags using the StructuredDocumentTagCollection Remove method for streamlined document management."
type: docs
url: "/net/aspose.words.markup/structureddocumenttagcollection/remove/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/structureddocumenttagcollection/remove/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:45:56+00:00"
---
## StructuredDocumentTagCollection.Remove method {#structureddocumenttagcollectionremove-method}

Removes the structured document tag with the specified identifier.

```csharp
public void Remove(int id)
```

| Parameter | Type | Description |
| --- | --- | --- |
| id | Int32 | The structured document tag identifier. |

## Examples {#examples}

Shows how to remove structured document tag.

```csharp
Document doc = new Document(MyDir + "Structured document tags.docx");

StructuredDocumentTagCollection structuredDocumentTags = doc.Range.StructuredDocumentTags;
IStructuredDocumentTag sdt;
for (int i = 0; i < structuredDocumentTags.Count; i++)
{
    sdt = structuredDocumentTags[i];
    Console.WriteLine(sdt.Title);
}

sdt = structuredDocumentTags.GetById(1691867797);
Assert.That(sdt.Id, Is.EqualTo(1691867797));

Assert.That(structuredDocumentTags.Count, Is.EqualTo(5));
// Remove the structured document tag by Id.
structuredDocumentTags.Remove(1691867797);
// Remove the structured document tag at position 0.
structuredDocumentTags.RemoveAt(0);
Assert.That(structuredDocumentTags.Count, Is.EqualTo(3));
```

### See Also {#see-also}

* class [StructuredDocumentTagCollection](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
