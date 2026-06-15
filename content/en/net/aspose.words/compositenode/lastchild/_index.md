---
title: "LastChild"
second_title: "Aspose.Words for .NET"
description: "Discover the CompositeNode LastChild property to easily access and manipulate the last child node, enhancing your data structure management."
type: docs
url: "/net/aspose.words/compositenode/lastchild/"
source_url: "https://reference.aspose.com/words/net/aspose.words/compositenode/lastchild/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:02:57+00:00"
---
## CompositeNode.LastChild property {#compositenodelastchild-property}

Gets the last child of the node.

```csharp
public Node LastChild { get; }
```

## Remarks {#remarks}

If there is no last child node, a `null` is returned.

## Examples {#examples}

Shows how to use of methods of Node and CompositeNode to remove a section before the last section in the document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Writeln("Section 1 text.");
builder.InsertBreak(BreakType.SectionBreakContinuous);
builder.Writeln("Section 2 text.");

// Both sections are siblings of each other.
Section lastSection = (Section)doc.LastChild;
Section firstSection = (Section)lastSection.PreviousSibling;

// Remove a section based on its sibling relationship with another section.
if (lastSection.PreviousSibling != null)
    doc.RemoveChild(firstSection);

// The section we removed was the first one, leaving the document with only the second.
Assert.That(doc.GetText().Trim(), Is.EqualTo("Section 2 text."));
```

### See Also {#see-also}

* class [Node](../../node/)
* class [CompositeNode](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
