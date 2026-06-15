---
title: "Remove"
second_title: "Aspose.Words for .NET"
description: "Effortlessly remove nodes from your document with the NodeCollection Remove method, streamlining your data management and enhancing performance."
type: docs
url: "/net/aspose.words/nodecollection/remove/"
source_url: "https://reference.aspose.com/words/net/aspose.words/nodecollection/remove/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:11:00+00:00"
---
## NodeCollection.Remove method {#nodecollectionremove-method}

Removes the node from the collection and from the document.

```csharp
public void Remove(Node node)
```

| Parameter | Type | Description |
| --- | --- | --- |
| node | Node | The node to remove. |

## Examples {#examples}

Shows how to work with a NodeCollection.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Add text to the document by inserting Runs using a DocumentBuilder.
builder.Write("Run 1. ");
builder.Write("Run 2. ");

// Every invocation of the "Write" method creates a new Run,
// which then appears in the parent Paragraph's RunCollection.
RunCollection runs = doc.FirstSection.Body.FirstParagraph.Runs;

Assert.That(runs.Count, Is.EqualTo(2));

// We can also insert a node into the RunCollection manually.
Run newRun = new Run(doc, "Run 3. ");
runs.Insert(3, newRun);

Assert.That(runs.Contains(newRun), Is.True);
Assert.That(doc.GetText().Trim(), Is.EqualTo("Run 1. Run 2. Run 3."));

// Access individual runs and remove them to remove their text from the document.
Run run = runs[1];
runs.Remove(run);

Assert.That(doc.GetText().Trim(), Is.EqualTo("Run 1. Run 3."));
Assert.That(run, Is.Not.Null);
Assert.That(runs.Contains(run), Is.False);
```

### See Also {#see-also}

* class [Node](../../node/)
* class [NodeCollection](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
