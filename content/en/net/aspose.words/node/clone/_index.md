---
title: "Clone"
second_title: "Aspose.Words for .NET"
description: "Effortlessly duplicate nodes with the Node Clone method. Enhance your development process and streamline project efficiency today!"
type: docs
url: "/net/aspose.words/node/clone/"
source_url: "https://reference.aspose.com/words/net/aspose.words/node/clone/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:10:33+00:00"
---
## Node.Clone method {#nodeclone-method}

Creates a duplicate of the node.

```csharp
public Node Clone(bool isCloneChildren)
```

| Parameter | Type | Description |
| --- | --- | --- |
| isCloneChildren | Boolean | True to recursively clone the subtree under the specified node; false to clone only the node itself. |

### Return Value {#return-value}

The cloned node.

## Remarks {#remarks}

This method serves as a copy constructor for nodes. The cloned node has no parent, but belongs to the same document as the original node.

This method always performs a deep copy of the node. The *isCloneChildren* parameter specifies whether to perform copy all child nodes as well.

## Examples {#examples}

Shows how to clone a composite node.

```csharp
Document doc = new Document();
Paragraph para = doc.FirstSection.Body.FirstParagraph;
para.AppendChild(new Run(doc, "Hello world!"));

// Below are two ways of cloning a composite node.
// 1 -  Create a clone of a node, and create a clone of each of its child nodes as well.
Node cloneWithChildren = para.Clone(true);

Assert.That(((CompositeNode)cloneWithChildren).HasChildNodes, Is.True);
Assert.That(cloneWithChildren.GetText().Trim(), Is.EqualTo("Hello world!"));

// 2 -  Create a clone of a node just by itself without any children.
Node cloneWithoutChildren = para.Clone(false);

Assert.That(((CompositeNode)cloneWithoutChildren).HasChildNodes, Is.False);
Assert.That(cloneWithoutChildren.GetText().Trim(), Is.EqualTo(string.Empty));
```

### See Also {#see-also}

* class [Node](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
