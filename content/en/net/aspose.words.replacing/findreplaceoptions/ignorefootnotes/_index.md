---
title: "IgnoreFootnotes"
second_title: "Aspose.Words for .NET"
description: "Discover the FindReplaceOptions IgnoreFootnotes property to easily manage footnotes in your documents. Enhance editing efficiency with this simple toggle!"
type: docs
url: "/net/aspose.words.replacing/findreplaceoptions/ignorefootnotes/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/findreplaceoptions/ignorefootnotes/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:37+00:00"
---
## FindReplaceOptions.IgnoreFootnotes property {#findreplaceoptionsignorefootnotes-property}

Gets or sets a boolean value indicating either to ignore footnotes. The default value is `false`.

```csharp
public bool IgnoreFootnotes { get; set; }
```

## Examples {#examples}

Shows how to ignore footnotes during a find-and-replace operation.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

builder.Write("Lorem ipsum dolor sit amet, consectetur adipiscing elit.");
builder.InsertFootnote(FootnoteType.Footnote, "Lorem ipsum dolor sit amet, consectetur adipiscing elit.");

builder.InsertParagraph();

builder.Write("Lorem ipsum dolor sit amet, consectetur adipiscing elit.");
builder.InsertFootnote(FootnoteType.Endnote, "Lorem ipsum dolor sit amet, consectetur adipiscing elit.");

// Set the "IgnoreFootnotes" flag to "true" to get the find-and-replace
// operation to ignore text inside footnotes.
// Set the "IgnoreFootnotes" flag to "false" to get the find-and-replace
// operation to also search for text inside footnotes.
FindReplaceOptions options = new FindReplaceOptions { IgnoreFootnotes = isIgnoreFootnotes };
doc.Range.Replace("Lorem ipsum", "Replaced Lorem ipsum", options);
```

### See Also {#see-also}

* class [FindReplaceOptions](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
