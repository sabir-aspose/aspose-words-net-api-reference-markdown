---
title: "IndexOf"
second_title: "Aspose.Words for .NET"
description: "Discover how the CompositeNode IndexOf method efficiently locates the index of a specified child node in the array, enhancing your coding experience."
type: docs
url: "/net/aspose.words/compositenode/indexof/"
source_url: "https://reference.aspose.com/words/net/aspose.words/compositenode/indexof/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:54+00:00"
---
## CompositeNode.IndexOf method {#compositenodeindexof-method}

Returns the index of the specified child node in the child node array.

```csharp
public int IndexOf(Node child)
```

## Remarks {#remarks}

Returns -1 if the node is not found in the child nodes.

## Examples {#examples}

Shows how to get the index of a given child node from its parent.

```csharp
Document doc = new Document(MyDir + "Rendering.docx");

Body body = doc.FirstSection.Body;

// Retrieve the index of the last paragraph in the body of the first section.
Assert.That(body.GetChildNodes(NodeType.Any, false).IndexOf(body.LastParagraph), Is.EqualTo(24));
```

### See Also {#see-also}

* class [Node](../../node/)
* class [CompositeNode](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
