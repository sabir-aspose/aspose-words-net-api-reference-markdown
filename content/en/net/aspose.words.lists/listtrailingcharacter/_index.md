---
title: "ListTrailingCharacter"
second_title: "Aspose.Words for .NET"
description: "Discover the Aspose.Words.Lists.ListTrailingCharacter enum to customize list labels and enhance paragraph formatting for a polished document presentation."
type: docs
url: "/net/aspose.words.lists/listtrailingcharacter/"
source_url: "https://reference.aspose.com/words/net/aspose.words.lists/listtrailingcharacter/"
generated_from: "online-reference"
fetched_at: "2026-06-15T10:40:36+00:00"
---
## ListTrailingCharacter enumeration {#listtrailingcharacter-enumeration}

Specifies the character that separates the list label from the text of the paragraph.

```csharp
public enum ListTrailingCharacter
```

### Values {#values}

| Name | Value | Description |
| --- | --- | --- |
| Tab | `0` | A tab character is placed between the list label and text of the paragraph. |
| Space | `1` | A space character is placed between the list label and text of the paragraph. |
| Nothing | `2` | There is no separator character between the list label and text of the paragraph. |

## Remarks {#remarks}

Used as a value for the [`TrailingCharacter`](../listlevel/trailingcharacter/) property.

## Examples {#examples}

Shows how to apply custom list formatting to paragraphs when using DocumentBuilder.

```csharp
Document doc = new Document();

// A list allows us to organize and decorate sets of paragraphs with prefix symbols and indents.
// We can create nested lists by increasing the indent level. 
// We can begin and end a list by using a document builder's "ListFormat" property. 
// Each paragraph that we add between a list's start and the end will become an item in the list.
// Create a list from a Microsoft Word template, and customize the first two of its list levels.
List docList = doc.Lists.Add(ListTemplate.NumberDefault);

ListLevel listLevel = docList.ListLevels[0];
listLevel.Font.Color = Color.Red;
listLevel.Font.Size = 24;
listLevel.NumberStyle = NumberStyle.OrdinalText;
listLevel.StartAt = 21;
listLevel.NumberFormat = "\x0000";

listLevel.NumberPosition = -36;
listLevel.TextPosition = 144;
listLevel.TabPosition = 144;

listLevel = docList.ListLevels[1];
listLevel.Alignment = ListLevelAlignment.Right;
listLevel.NumberStyle = NumberStyle.Bullet;
listLevel.Font.Name = "Wingdings";
listLevel.Font.Color = Color.Blue;
listLevel.Font.Size = 24;

// This NumberFormat value will create star-shaped bullet list symbols.
listLevel.NumberFormat = "\xf0af";
listLevel.TrailingCharacter = ListTrailingCharacter.Space;
listLevel.NumberPosition = 144;

// Create paragraphs and apply both list levels of our custom list formatting to them.
DocumentBuilder builder = new DocumentBuilder(doc);

builder.ListFormat.List = docList;
builder.Writeln("The quick brown fox...");
builder.Writeln("The quick brown fox...");

builder.ListFormat.ListIndent();
builder.Writeln("jumped over the lazy dog.");
builder.Writeln("jumped over the lazy dog.");

builder.ListFormat.ListOutdent();
builder.Writeln("The quick brown fox...");

builder.ListFormat.RemoveNumbers();

builder.Document.Save(ArtifactsDir + "Lists.CreateCustomList.docx");
```

### See Also {#see-also}

* namespace [Aspose.Words.Lists](../../aspose.words.lists/)
* assembly [Aspose.Words](../../)
