---
title: "GetEnumerator"
second_title: "Aspose.Words for .NET"
description: "Explore the CompositeNode GetEnumerator method for seamless iteration over child nodes. Enhance your coding efficiency with this powerful feature!"
type: docs
url: "/net/aspose.words/compositenode/getenumerator/"
source_url: "https://reference.aspose.com/words/net/aspose.words/compositenode/getenumerator/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:51+00:00"
---
## CompositeNode.GetEnumerator method {#compositenodegetenumerator-method}

Provides support for the for each style iteration over the child nodes of this node.

```csharp
public IEnumerator<Node> GetEnumerator()
```

## Examples {#examples}

Shows how to print all of a document’s comments and their replies.

```csharp
Document doc = new Document(MyDir + "Comments.docx");

NodeCollection comments = doc.GetChildNodes(NodeType.Comment, true);
// If a comment has no ancestor, it is a "top-level" comment as opposed to a reply-type comment.
// Print all top-level comments along with any replies they may have.
foreach (Comment comment in comments.OfType<Comment>().Where(c => c.Ancestor == null).ToList())
{
    Console.WriteLine("Top-level comment:");
    Console.WriteLine($"\t\"{comment.GetText().Trim()}\", by {comment.Author}");
    Console.WriteLine($"Has {comment.Replies.Count} replies");
    foreach (Comment commentReply in comment.Replies)
    {
        Console.WriteLine($"\t\"{commentReply.GetText().Trim()}\", by {commentReply.Author}");
    }
    Console.WriteLine();
}
```

### See Also {#see-also}

* class [Node](../../node/)
* class [CompositeNode](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
