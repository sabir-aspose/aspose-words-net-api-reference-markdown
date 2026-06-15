---
title: "FootnoteSeparatorType"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.FootnoteSeparatorType enum to customize footnote and endnote separators, enhancing document formatting and readability."
type: docs
url: "/net/aspose.words.notes/footnoteseparatortype/"
source_url: "https://reference.aspose.com/words/net/aspose.words.notes/footnoteseparatortype/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:47:05+00:00"
---
## FootnoteSeparatorType enumeration {#footnoteseparatortype-enumeration}

Specifies the type of the footnote/endnote separator.

```csharp
public enum FootnoteSeparatorType
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| FootnoteSeparator | `0` | Separator between main text and footnote text. |
| FootnoteContinuationSeparator | `1` | Printed above footnote text on a page when the text must be continued from a previous page. |
| FootnoteContinuationNotice | `2` | Printed below footnote text on a page when footnote text must be continued on a succeeding page. |
| EndnoteSeparator | `3` | Separator between main text and endnote text. |
| EndnoteContinuationSeparator | `4` | Printed above endnote text on a page when the text must be continued from a previous page. |
| EndnoteContinuationNotice | `5` | Printed below endnote text on a page when endnote text must be continued on a succeeding page. |

## Examples {#examples}

Shows how to remove endnote separator.

```csharp
Document doc = new Document(MyDir + "Footnotes and endnotes.docx");

FootnoteSeparator endnoteSeparator = doc.FootnoteSeparators[FootnoteSeparatorType.EndnoteSeparator];
// Remove endnote separator.
endnoteSeparator.FirstParagraph.FirstChild.Remove();
```

Shows how to manage footnote separator format.

```csharp
Document doc = new Document(MyDir + "Footnotes and endnotes.docx");

FootnoteSeparator footnoteSeparator = doc.FootnoteSeparators[FootnoteSeparatorType.FootnoteSeparator];
// Align footnote separator.
footnoteSeparator.FirstParagraph.ParagraphFormat.Alignment = ParagraphAlignment.Center;
```

### See Also {#see-also}

* namespace [Aspose.Words.Notes](../../aspose.words.notes/)
* assembly [Aspose.Words](../../)
