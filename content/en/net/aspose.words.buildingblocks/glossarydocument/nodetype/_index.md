---
title: "NodeType"
second_title: "Aspose.Words for .NET"
description: "Discover the GlossaryDocument NodeType property, which efficiently retrieves the GlossaryDocument value for enhanced content management."
type: docs
url: "/net/aspose.words.buildingblocks/glossarydocument/nodetype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.buildingblocks/glossarydocument/nodetype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:15:08+00:00"
---
## GlossaryDocument.NodeType property {#glossarydocumentnodetype-property}

Returns the GlossaryDocument value.

```csharp
public override NodeType NodeType { get; }
```

## Examples {#examples}

Shows how to traverse a composite node’s tree of child nodes.

```csharp
Document doc = new Document(MyDir + "Paragraphs.docx");

// Any node that can contain child nodes, such as the document itself, is composite.
Assert.That(doc.IsComposite, Is.True);

// Invoke the recursive function that will go through and print all the child nodes of a composite node.
TraverseAllNodes(doc, 0);
```

Shows how to traverse a composite node’s tree of child nodes (TraverseAllNodes).

```csharp
/// <summary>
/// Recursively traverses a node tree while printing the type of each node
/// with an indent depending on depth as well as the contents of all inline nodes.
/// </summary>
public void TraverseAllNodes(CompositeNode parentNode, int depth)
{
    for (Node childNode = parentNode.FirstChild; childNode != null; childNode = childNode.NextSibling)
    {
        Console.Write($"{new string('\t', depth)}{Node.NodeTypeToString(childNode.NodeType)}");

        // Recurse into the node if it is a composite node. Otherwise, print its contents if it is an inline node.
        if (childNode.IsComposite)
        {
            Console.WriteLine();
            TraverseAllNodes((CompositeNode)childNode, depth + 1);
        }
        else if (childNode is Inline)
        {
            Console.WriteLine($" - \"{childNode.GetText().Trim()}\"");
        }
        else
        {
            Console.WriteLine();
        }
    }
}
```

### See Also {#see-also}

* enum [NodeType](../../../aspose.words/nodetype/)
* class [GlossaryDocument](../)
* namespace [Aspose.Words.BuildingBlocks](../../../aspose.words.buildingblocks/)
* assembly [Aspose.Words](../../../)
