---
title: "RemoveChild"
second_title: "Aspose.Words for .NET"
description: "Effortlessly manage your CompositeNode with the RemoveChild method, designed to streamline node removal for enhanced performance and efficiency."
type: docs
url: "/net/aspose.words/compositenode/removechild/"
source_url: "https://reference.aspose.com/words/net/aspose.words/compositenode/removechild/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:03:00+00:00"
---
## CompositeNode.RemoveChild<T> method {#compositenoderemovechildlttgt-method}

Removes the specified child node.

```csharp
public T RemoveChild<T>(T oldChild)
    where T : Node
```

| Parameter | Type | Description |
| --- | --- | --- |
| oldChild | T | The node to remove. |

### Return Value {#return-value}

The removed node.

## Remarks {#remarks}

The parent of *oldChild* is set to `null` after the node is removed.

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
