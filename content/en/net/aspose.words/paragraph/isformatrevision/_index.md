---
title: "IsFormatRevision"
second_title: "Aspose.Words for .NET"
description: "Discover how the IsFormatRevision property in Microsoft Word tracks formatting changes, ensuring accurate document edits and enhanced collaboration."
type: docs
url: "/net/aspose.words/paragraph/isformatrevision/"
source_url: "https://reference.aspose.com/words/net/aspose.words/paragraph/isformatrevision/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:12:12+00:00"
---
## Paragraph.IsFormatRevision property {#paragraphisformatrevision-property}

Returns true if formatting of the object was changed in Microsoft Word while change tracking was enabled.

```csharp
public bool IsFormatRevision { get; }
```

## Examples {#examples}

Shows how to check whether a paragraph is a format revision.

```csharp
Document doc = new Document(MyDir + "Format revision.docx");

// This paragraph is a "Format" revision, which occurs when we change the formatting of existing text
// while tracking revisions in Microsoft Word via "Review" -> "Track changes".
Assert.That(doc.FirstSection.Body.FirstParagraph.IsFormatRevision, Is.True);
```

### See Also {#see-also}

* class [Paragraph](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
