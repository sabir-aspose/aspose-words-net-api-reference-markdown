---
title: "AcceptAll"
second_title: "Aspose.Words for .NET"
description: "Discover the RevisionCollection AcceptAll method to seamlessly integrate all revisions, enhancing your workflow efficiency and collaboration."
type: docs
url: "/net/aspose.words/revisioncollection/acceptall/"
source_url: "https://reference.aspose.com/words/net/aspose.words/revisioncollection/acceptall/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:13:38+00:00"
---
## RevisionCollection.AcceptAll method {#revisioncollectionacceptall-method}

Accepts all revisions in this collection.

```csharp
public void AcceptAll()
```

## Examples {#examples}

Shows how to compare documents.

```csharp
Document docOriginal = new Document();
DocumentBuilder builder = new DocumentBuilder(docOriginal);
builder.Writeln("This is the original document.");

Document docEdited = new Document();
builder = new DocumentBuilder(docEdited);
builder.Writeln("This is the edited document.");

// Comparing documents with revisions will throw an exception.
if (docOriginal.Revisions.Count == 0 && docEdited.Revisions.Count == 0)
    docOriginal.Compare(docEdited, "authorName", DateTime.Now);

// After the comparison, the original document will gain a new revision
// for every element that is different in the edited document.
foreach (Revision r in docOriginal.Revisions)
{
    Console.WriteLine($"Revision type: {r.RevisionType}, on a node of type \"{r.ParentNode.NodeType}\"");
    Console.WriteLine($"\tChanged text: \"{r.ParentNode.GetText()}\"");
}

// Accepting these revisions will transform the original document into the edited document.
docOriginal.Revisions.AcceptAll();

Assert.That(docEdited.GetText(), Is.EqualTo(docOriginal.GetText()));
```

### See Also {#see-also}

* class [RevisionCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
