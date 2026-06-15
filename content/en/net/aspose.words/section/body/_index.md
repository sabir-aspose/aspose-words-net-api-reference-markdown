---
title: "Body"
second_title: "Aspose.Words for .NET"
description: "Discover the Section Body property that retrieves the Body child node, enhancing your web development with streamlined content management."
type: docs
url: "/net/aspose.words/section/body/"
source_url: "https://reference.aspose.com/words/net/aspose.words/section/body/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:14:04+00:00"
---
## Section.Body property {#sectionbody-property}

Returns the [`Body`](../../body/) child node of the section.

```csharp
public Body Body { get; }
```

## Remarks {#remarks}

[`Body`](../../body/) contains main text of the section.

Returns `null` if the section does not have a [`Body`](../../body/) node among its children.

## Examples {#examples}

Clears main text from all sections from the document leaving the sections themselves.

```csharp
Document doc = new Document();

// A blank document contains one section, one body and one paragraph.
// Call the "RemoveAllChildren" method to remove all those nodes,
// and end up with a document node with no children.
doc.RemoveAllChildren();

// This document now has no composite child nodes that we can add content to.
// If we wish to edit it, we will need to repopulate its node collection.
// First, create a new section, and then append it as a child to the root document node.
Section section = new Section(doc);
doc.AppendChild(section);

// A section needs a body, which will contain and display all its contents
// on the page between the section's header and footer.
Body body = new Body(doc);
section.AppendChild(body);

// This body has no children, so we cannot add runs to it yet.
Assert.That(doc.FirstSection.Body.GetChildNodes(NodeType.Any, true).Count, Is.EqualTo(0));

// Call the "EnsureMinimum" to make sure that this body contains at least one empty paragraph. 
body.EnsureMinimum();

// Now, we can add runs to the body, and get the document to display them.
body.FirstParagraph.AppendChild(new Run(doc, "Hello world!"));

Assert.That(doc.GetText().Trim(), Is.EqualTo("Hello world!"));
```

### See Also {#see-also}

* class [Body](../../body/)
* class [Section](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
