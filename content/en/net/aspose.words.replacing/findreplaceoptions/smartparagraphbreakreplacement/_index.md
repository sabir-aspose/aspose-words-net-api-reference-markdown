---
title: "SmartParagraphBreakReplacement"
second_title: "Aspose.Words for .NET"
description: "Discover the SmartParagraphBreakReplacement property in FindReplaceOptions. Control paragraph breaks effortlessly for seamless text formatting."
type: docs
url: "/net/aspose.words.replacing/findreplaceoptions/smartparagraphbreakreplacement/"
source_url: "https://reference.aspose.com/words/net/aspose.words.replacing/findreplaceoptions/smartparagraphbreakreplacement/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:48:44+00:00"
---
## FindReplaceOptions.SmartParagraphBreakReplacement property {#findreplaceoptionssmartparagraphbreakreplacement-property}

Gets or sets a boolean value indicating either it is allowed to replace paragraph break when there is no next sibling paragraph.

The default value is `false`.

```csharp
public bool SmartParagraphBreakReplacement { get; set; }
```

## Remarks {#remarks}

This option allows to replace paragraph break when there is no next sibling paragraph to which all child nodes can be moved, by finding any (not necessarily sibling) next paragraph after the paragraph being replaced.

## Examples {#examples}

Shows how to remove paragraph from a table cell with a nested table.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);

// Create table with paragraph and inner table in first cell.
builder.StartTable();
builder.InsertCell();
builder.Write("TEXT1");
builder.StartTable();
builder.InsertCell();
builder.EndTable();
builder.EndTable();
builder.Writeln();

FindReplaceOptions options = new FindReplaceOptions();
// When the following option is set to 'true', Aspose.Words will remove paragraph's text
// completely with its paragraph mark. Otherwise, Aspose.Words will mimic Word and remove
// only paragraph's text and leaves the paragraph mark intact (when a table follows the text).
options.SmartParagraphBreakReplacement = isSmartParagraphBreakReplacement;
doc.Range.Replace(new Regex(@"TEXT1&p"), "", options);

doc.Save(ArtifactsDir + "Table.RemoveParagraphTextAndMark.docx");
```

### See Also {#see-also}

* class [FindReplaceOptions](../)
* namespace [Aspose.Words.Replacing](../../../aspose.words.replacing/)
* assembly [Aspose.Words](../../../)
