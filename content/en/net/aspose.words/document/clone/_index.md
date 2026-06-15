---
title: "Clone"
second_title: "Aspose.Words for .NET"
description: "Effortlessly duplicate your documents with our Document Clone method. Achieve precise deep copies for seamless editing and efficient workflow."
type: docs
url: "/net/aspose.words/document/clone/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/clone/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:12+00:00"
---
## Document.Clone method {#documentclone-method}

Performs a deep copy of the [`Document`](../).

```csharp
public Document Clone()
```

### Return Value {#return-value}

The cloned document.

## Examples {#examples}

Shows how to deep clone a document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Hello world!");

// Cloning will produce a new document with the same contents as the original,
// but with a unique copy of each of the original document's nodes.
Document clone = doc.Clone();

Assert.That(clone.FirstSection.Body.FirstParagraph.Runs[0].Text, Is.EqualTo(doc.FirstSection.Body.FirstParagraph.Runs[0].GetText()));
Assert.That(clone.FirstSection.Body.FirstParagraph.Runs[0].GetHashCode(), Is.Not.EqualTo(doc.FirstSection.Body.FirstParagraph.Runs[0].GetHashCode()));
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
