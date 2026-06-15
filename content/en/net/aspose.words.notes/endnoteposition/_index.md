---
title: "EndnotePosition"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words EndnotePosition enum for precise control over endnote placement in documents, enhancing your text formatting capabilities."
type: docs
url: "/net/aspose.words.notes/endnoteposition/"
source_url: "https://reference.aspose.com/words/net/aspose.words.notes/endnoteposition/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:46:40+00:00"
---
## EndnotePosition enumeration {#endnoteposition-enumeration}

Defines the endnote position.

```csharp
public enum EndnotePosition
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| EndOfSection | `0` | Endnotes are output at the end of the section. |
| EndOfDocument | `3` | Endnotes are output at the end of the document. |

## Examples {#examples}

Shows how to select a different place where the document collects and displays its endnotes.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// An endnote is a way to attach a reference or a side comment to text
// that does not interfere with the main body text's flow. 
// Inserting an endnote adds a small superscript reference symbol
// at the main body text where we insert the endnote.
// Each endnote also creates an entry at the end of the document, consisting of a symbol
// that matches the reference symbol in the main body text.
// The reference text that we pass to the document builder's "InsertEndnote" method.
builder.Write("Hello world!");
builder.InsertFootnote(FootnoteType.Endnote, "Endnote contents.");
builder.InsertBreak(BreakType.SectionBreakNewPage);
builder.Write("This is the second section.");

// We can use the "Position" property to determine where the document will place all its endnotes.
// If we set the value of the "Position" property to "EndnotePosition.EndOfDocument",
// every footnote will show up in a collection at the end of the document. This is the default value.
// If we set the value of the "Position" property to "EndnotePosition.EndOfSection",
// every footnote will show up in a collection at the end of the section whose text contains the endnote's reference mark.
doc.EndnoteOptions.Position = endnotePosition;

doc.Save(ArtifactsDir + "InlineStory.PositionEndnote.docx");
```

### See Also {#see-also}

* class [EndnoteOptions](../endnoteoptions/)
* namespace [Aspose.Words.Notes](../../aspose.words.notes/)
* assembly [Aspose.Words](../../)
