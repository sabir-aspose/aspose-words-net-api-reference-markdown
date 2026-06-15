---
title: "Item"
second_title: "Aspose.Words for .NET"
description: "Access the FootnoteSeparatorCollection Item property to easily retrieve customized FootnoteSeparators by type, enhancing your document formatting."
type: docs
url: "/net/aspose.words.notes/footnoteseparatorcollection/item/"
source_url: "https://reference.aspose.com/words/net/aspose.words.notes/footnoteseparatorcollection/item/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:04+00:00"
---
## FootnoteSeparatorCollection indexer {#footnoteseparatorcollection-indexer}

Retrieves a [`FootnoteSeparator`](../../footnoteseparator/) of the specified type.

```csharp
public FootnoteSeparator this[FootnoteSeparatorType separatorType] { get; }
```

## Remarks {#remarks}

Returns `null` if the footnote/endnote separator of the specified type is not found.

## Examples {#examples}

Shows how to manage footnote separator format.

```csharp
Document doc = new Document(MyDir + "Footnotes and endnotes.docx");

FootnoteSeparator footnoteSeparator = doc.FootnoteSeparators[FootnoteSeparatorType.FootnoteSeparator];
// Align footnote separator.
footnoteSeparator.FirstParagraph.ParagraphFormat.Alignment = ParagraphAlignment.Center;
```

### See Also {#see-also}

* class [FootnoteSeparator](../../footnoteseparator/)
* enum [FootnoteSeparatorType](../../footnoteseparatortype/)
* class [FootnoteSeparatorCollection](../)
* namespace [Aspose.Words.Notes](../../../aspose.words.notes/)
* assembly [Aspose.Words](../../../)
