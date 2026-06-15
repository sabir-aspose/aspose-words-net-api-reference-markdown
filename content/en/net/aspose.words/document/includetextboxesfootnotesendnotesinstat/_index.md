---
title: "IncludeTextboxesFootnotesEndnotesInStat"
second_title: "Aspose.Words for .NET"
description: "Optimize your document's word count with the IncludeTextboxesFootnotesEndnotesInStat property. Control textboxes, footnotes, and endnotes effortlessly!"
type: docs
url: "/net/aspose.words/document/includetextboxesfootnotesendnotesinstat/"
source_url: "https://reference.aspose.com/words/net/aspose.words/document/includetextboxesfootnotesendnotesinstat/"
generated_from: "online-reference"
fetched_at: "2026-06-15T11:04:35+00:00"
---
## Document.IncludeTextboxesFootnotesEndnotesInStat property {#documentincludetextboxesfootnotesendnotesinstat-property}

Specifies whether to include textboxes, footnotes and endnotes in word count statistics.

```csharp
public bool IncludeTextboxesFootnotesEndnotesInStat { get; set; }
```

## Examples {#examples}

Shows how to include or exclude textboxes, footnotes and endnotes from word count statistics.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Lorem ipsum");
builder.InsertFootnote(FootnoteType.Footnote, "sit amet");

// By default option is set to 'false'.
doc.UpdateWordCount();
// Words count without textboxes, footnotes and endnotes.
Assert.That(doc.BuiltInDocumentProperties.Words, Is.EqualTo(2));

doc.IncludeTextboxesFootnotesEndnotesInStat = true;
doc.UpdateWordCount();
// Words count with textboxes, footnotes and endnotes.
Assert.That(doc.BuiltInDocumentProperties.Words, Is.EqualTo(4));
```

### See Also {#see-also}

* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
