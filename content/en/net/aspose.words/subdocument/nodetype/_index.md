---
title: "NodeType"
second_title: "Aspose.Words for .NET"
description: "Discover the SubDocument NodeType property that efficiently returns SubDocument data, enhancing your document management and processing capabilities."
type: docs
url: "/net/aspose.words/subdocument/nodetype/"
source_url: "https://reference.aspose.com/words/net/aspose.words/subdocument/nodetype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:15:19+00:00"
---
## SubDocument.NodeType property {#subdocumentnodetype-property}

Returns SubDocument.

```csharp
public override NodeType NodeType { get; }
```

## Examples {#examples}

Shows how to access a master document’s subdocument.

```csharp
Document doc = new Document(MyDir + "Master document.docx");

NodeCollection subDocuments = doc.GetChildNodes(NodeType.SubDocument, true);
// This node serves as a reference to an external document, and its contents cannot be accessed.
SubDocument subDocument = (SubDocument)subDocuments[0];

Assert.That(subDocument.IsComposite, Is.False);
```

### See Also {#see-also}

* enum [NodeType](../../nodetype/)
* class [SubDocument](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
