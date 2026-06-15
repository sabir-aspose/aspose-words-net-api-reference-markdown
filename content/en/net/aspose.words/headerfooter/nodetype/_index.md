---
title: "NodeType"
second_title: "Aspose.Words for .NET"
description: "Discover the HeaderFooter NodeType property that efficiently retrieves header and footer details, enhancing your content structure and user experience."
type: docs
url: "/net/aspose.words/headerfooter/nodetype/"
source_url: "https://reference.aspose.com/words/net/aspose.words/headerfooter/nodetype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:09:07+00:00"
---
## HeaderFooter.NodeType property {#headerfooternodetype-property}

Returns HeaderFooter.

```csharp
public override NodeType NodeType { get; }
```

## Examples {#examples}

Shows how to iterate through the children of a composite node.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Section 1");
builder.MoveToHeaderFooter(HeaderFooterType.HeaderPrimary);
builder.Write("Primary header");
builder.MoveToHeaderFooter(HeaderFooterType.FooterPrimary);
builder.Write("Primary footer");

Section section = doc.FirstSection;

// A Section is a composite node and can contain child nodes,
// but only if those child nodes are of a "Body" or "HeaderFooter" node type.
foreach (Node node in section)
{
    switch (node.NodeType)
    {
        case NodeType.Body:
        {
            Body body = (Body)node;

            Console.WriteLine("Body:");
            Console.WriteLine($"\t\"{body.GetText().Trim()}\"");
            break;
        }
        case NodeType.HeaderFooter:
        {
            HeaderFooter headerFooter = (HeaderFooter)node;

            Console.WriteLine($"HeaderFooter type: {headerFooter.HeaderFooterType}:");
            Console.WriteLine($"\t\"{headerFooter.GetText().Trim()}\"");
            break;
        }
        default:
        {
            throw new Exception("Unexpected node type in a section.");
        }
    }
}
```

### See Also {#see-also}

* enum [NodeType](../../nodetype/)
* class [HeaderFooter](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
