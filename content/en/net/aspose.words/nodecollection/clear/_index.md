---
title: "Clear"
second_title: "Aspose.Words for .NET"
description: "Effortlessly clear your NodeCollection with our Clear method, removing all nodes from both the collection and the document for optimal performance."
type: docs
url: "/net/aspose.words/nodecollection/clear/"
source_url: "https://reference.aspose.com/words/net/aspose.words/nodecollection/clear/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:10:53+00:00"
---
## NodeCollection.Clear method {#nodecollectionclear-method}

Removes all nodes from this collection and from the document.

```csharp
public void Clear()
```

## Examples {#examples}

Shows how to remove all sections from a document.

```csharp
Document doc = new Document(MyDir + "Document.docx");

// This document has one section with a few child nodes containing and displaying all the document's contents.
Assert.That(doc.Sections.Count, Is.EqualTo(1));
Assert.That(doc.Sections[0].GetChildNodes(NodeType.Any, true).Count, Is.EqualTo(17));
Assert.That(doc.GetText().Trim(), Is.EqualTo("Hello World!\r\rHello Word!\r\r\rHello World!"));

// Clear the collection of sections, which will remove all of the document's children.
doc.Sections.Clear();

Assert.That(doc.GetChildNodes(NodeType.Any, true).Count, Is.EqualTo(0));
Assert.That(doc.GetText().Trim(), Is.EqualTo(string.Empty));
```

### See Also {#see-also}

* class [NodeCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
