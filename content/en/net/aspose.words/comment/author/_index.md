---
title: "Author"
second_title: "Aspose.Words for .NET"
description: "Manage comment authors effortlessly with the Comment Author property. Easily return or set author names to enhance user engagement and content clarity."
type: docs
url: "/net/aspose.words/comment/author/"
source_url: "https://reference.aspose.com/words/net/aspose.words/comment/author/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:21+00:00"
---
## Comment.Author property {#commentauthor-property}

Returns or sets the author name for a comment.

```csharp
public string Author { get; set; }
```

## Remarks {#remarks}

Cannot be `null`.

Default is empty string.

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

* class [Comment](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
