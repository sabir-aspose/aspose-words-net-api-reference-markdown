---
title: "FootnoteSeparatorCollection"
second_title: "Aspose.Words for .NET"
description: "Discover Aspose.Words.Notes.FootnoteSeparatorCollection for easy access to footnote separators in your documents. Enhance your document formatting today!"
type: docs
url: "/net/aspose.words.notes/footnoteseparatorcollection/"
source_url: "https://reference.aspose.com/words/net/aspose.words.notes/footnoteseparatorcollection/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:01+00:00"
---
## FootnoteSeparatorCollection class {#footnoteseparatorcollection-class}

Provides typed access to [`FootnoteSeparator`](../footnoteseparator/) nodes of a document.

```csharp
public class FootnoteSeparatorCollection : IEnumerable<FootnoteSeparator>
```

## Constructors {#constructors}

| Name | Description |
| --- | --- |
| [FootnoteSeparatorCollection](footnoteseparatorcollection/)() | The default constructor. |

## Properties {#properties}

| Name | Description |
| --- | --- |
| [Item](../../aspose.words.notes/footnoteseparatorcollection/item/) { get; } | Retrieves a [`FootnoteSeparator`](../footnoteseparator/) of the specified type. |

## Methods {#methods}

| Name | Description |
| --- | --- |
| [GetEnumerator](../../aspose.words.notes/footnoteseparatorcollection/getenumerator/)() |  |

## Examples {#examples}

Shows how to manage footnote separator format.

```csharp
Document doc = new Document(MyDir + "Footnotes and endnotes.docx");

FootnoteSeparator footnoteSeparator = doc.FootnoteSeparators[FootnoteSeparatorType.FootnoteSeparator];
// Align footnote separator.
footnoteSeparator.FirstParagraph.ParagraphFormat.Alignment = ParagraphAlignment.Center;
```

### See Also {#see-also}

* class [FootnoteSeparator](../footnoteseparator/)
* namespace [Aspose.Words.Notes](../../aspose.words.notes/)
* assembly [Aspose.Words](../../)
