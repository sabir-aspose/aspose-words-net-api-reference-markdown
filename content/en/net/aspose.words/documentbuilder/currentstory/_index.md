---
title: "CurrentStory"
second_title: "Aspose.Words for .NET"
description: "Discover the DocumentBuilder CurrentStory property to access and manage the selected story efficiently, enhancing your document editing experience."
type: docs
url: "/net/aspose.words/documentbuilder/currentstory/"
source_url: "https://reference.aspose.com/words/net/aspose.words/documentbuilder/currentstory/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:05:35+00:00"
---
## DocumentBuilder.CurrentStory property {#documentbuildercurrentstory-property}

Gets the story that is currently selected in this [`DocumentBuilder`](../).

```csharp
public Story CurrentStory { get; }
```

## Examples {#examples}

Shows how to work with a document builder’s current story.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// A Story is a type of node that has child Paragraph nodes, such as a Body.
Assert.That(doc.FirstSection.Body, Is.EqualTo(builder.CurrentStory));
Assert.That(builder.CurrentParagraph.ParentNode, Is.EqualTo(builder.CurrentStory));
Assert.That(builder.CurrentStory.StoryType, Is.EqualTo(StoryType.MainText));

builder.CurrentStory.AppendParagraph("Text added to current Story.");

// A Story can also contain tables.
Table table = builder.StartTable();
builder.InsertCell();
builder.Write("Row 1, cell 1");
builder.InsertCell();
builder.Write("Row 1, cell 2");
builder.EndTable();

Assert.That(builder.CurrentStory.Tables.Contains(table), Is.True);
```

### See Also {#see-also}

* class [Story](../../story/)
* class [DocumentBuilder](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
