---
title: "RemoveSelfOnly"
second_title: "Aspose.Words for .NET"
description: "Discover the IStructuredDocumentTag RemoveSelfOnly method to effortlessly remove an SDT node while preserving its content in your document tree."
type: docs
url: "/net/aspose.words.markup/istructureddocumenttag/removeselfonly/"
source_url: "https://reference.aspose.com/words/net/aspose.words.markup/istructureddocumenttag/removeselfonly/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:44:57+00:00"
---
## IStructuredDocumentTag.RemoveSelfOnly method {#istructureddocumenttagremoveselfonly-method}

Removes just this SDT node itself, but keeps the content of it inside the document tree.

```csharp
public void RemoveSelfOnly()
```

## Examples {#examples}

Shows how to remove structured document tag, but keeps content inside.

```csharp
Document doc = new Document(MyDir + "Structured document tags.docx");

// This collection provides a unified interface for accessing ranged and non-ranged structured tags. 
IEnumerable<IStructuredDocumentTag> sdts = doc.Range.StructuredDocumentTags.ToList();
Assert.That(sdts.Count(), Is.EqualTo(5));

// Here we can get child nodes from the common interface of ranged and non-ranged structured tags.
foreach (IStructuredDocumentTag sdt in sdts)
    if (sdt.GetChildNodes(NodeType.Any, false).Count > 0)
        sdt.RemoveSelfOnly();

sdts = doc.Range.StructuredDocumentTags.ToList();
Assert.That(sdts.Count(), Is.EqualTo(0));
```

### See Also {#see-also}

* interface [IStructuredDocumentTag](../)
* namespace [Aspose.Words.Markup](../../../aspose.words.markup/)
* assembly [Aspose.Words](../../../)
