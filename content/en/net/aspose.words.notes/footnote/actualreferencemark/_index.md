---
title: "ActualReferenceMark"
second_title: "Aspose.Words for .NET"
description: "Discover the Footnote ActualReferenceMark property to access the precise text of reference marks in your documents, enhancing clarity and organization."
type: docs
url: "/net/aspose.words.notes/footnote/actualreferencemark/"
source_url: "https://reference.aspose.com/words/net/aspose.words.notes/footnote/actualreferencemark/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:46:46+00:00"
---
## Footnote.ActualReferenceMark property {#footnoteactualreferencemark-property}

Gets the actual text of the reference mark displayed in the document for this footnote.

```csharp
public string ActualReferenceMark { get; }
```

## Remarks {#remarks}

To initially populate values of this property for all reference marks of the document, or to update the values after changes in the document that might affect the reference marks, you must execute the [`UpdateActualReferenceMarks`](../../../aspose.words/document/updateactualreferencemarks/) method. Updating fields ([`UpdateFields`](../../../aspose.words/document/updatefields/)) may also be necessary to get the correct result.

## Examples {#examples}

Shows how to get actual footnote reference mark.

```csharp
Document doc = new Document(MyDir + "Footnotes and endnotes.docx");

Footnote footnote = (Footnote)doc.GetChild(NodeType.Footnote, 1, true);
doc.UpdateFields();
doc.UpdateActualReferenceMarks();

Assert.That(footnote.ActualReferenceMark, Is.EqualTo("1"));
```

### See Also {#see-also}

* class [Footnote](../)
* namespace [Aspose.Words.Notes](../../../aspose.words.notes/)
* assembly [Aspose.Words](../../../)
